# Autonomous AI Agent Golden Pattern for BYOP Catalog Services
## Case Study: Bob Agent with a self-hosted Bob server

> **Audience:** Developers and platform engineers packaging an AI agent workload as a catalog service for Sovereign Core BYOP using Helm charts.  
> **Goal:** Show how to evaluate what an autonomous agent needs from the platform (identity, cluster access, inference, storage) and map those needs to Sovereign Core and BYOP capabilities, using Bob Agent as a worked example. It also shows how the agent uses the **Bob self-hosted server** and how the two catalog services fit together.

---

> **Working examples:** Two ready-to-import catalog service packages back this guide.
>
> - Bob Agent: [`bob-agent/`](../../bob-agent) (`catalog/` + `chart/`)
> - Bob self-hosted server: [`bob-selfhosted/`](../../bob-selfhosted) (`catalog/` + `chart/` + `mirror/` + `import/`)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Platform Capabilities Used](#2-platform-capabilities-used)
3. [What We Are Building](#3-what-we-are-building)
4. [Architecture and System Interactions](#4-architecture-and-system-interactions)
5. [Step 1 — Evaluate the Agent's Requirements](#5-step-1--evaluate-the-agents-requirements)
6. [Step 2 — Design Access Control and Cluster Permissions](#6-step-2--design-access-control-and-cluster-permissions)
7. [Step 3 — Choose the Inference Backend (Bob Self-Hosted)](#7-step-3--choose-the-inference-backend-bob-self-hosted)
8. [Step 4 — Deploy the Bob Self-Hosted Server](#8-step-4--deploy-the-bob-self-hosted-server)
9. [Step 5 — Package the Bob Agent Chart for Provisioning](#9-step-5--package-the-bob-agent-chart-for-provisioning)
10. [Final Configuration Reference](#10-final-configuration-reference)
11. [Checklist Summary](#11-checklist-summary)
12. [References](#12-references)

---

## 1. Overview

Sovereign Core BYOP (Bring Your Own Product) lets ISVs and teams deploy catalog services on IBM Sovereign Core clusters. Each service is a Helm chart, described by a `catalog/` folder (`catalog.yaml`, `metadata.yaml`, `schema.json`) and registered through the broker.

This guide packages **Bob Agent**, an autonomous AI agent, as a BYOP catalog service. Bob Agent runs **IBM Bob Shell** headlessly on a schedule against its own cluster, and has a web UI for running tasks, reading reports, managing skills and chatting with the cluster.

It is a realistic "agentic" service: it acts on the cluster with its own Kubernetes identity, needs an in-boundary inference backend, handles secrets, and can register other products through BYOP.

> **Scope note.** Bob Agent does **not** integrate with Account IAM role definitions, role bindings or token enrichment. It protects its UI with a built-in login or an OpenShift token login wall. For the Account IAM integration, follow the [Grafana golden pattern](https://github.com/IBM/sovereign-core-catalog/blob/main/docs/golden-pattern/grafana/grafana_case.md). [Section 6.5](#65-what-an-account-iam-integration-would-add) shows how it would apply to an agent.

---

## 2. Platform Capabilities Used

| Capability | Provided by | Mechanism |
| --- | --- | --- |
| Catalog tile and parameter form | BYOP broker | `catalog.yaml`, `schema.json` |
| Chart delivery to a spoke | BYOP + ArgoCD / ACM | `metadata.yaml` (`helm-git`), `clusterTarget` |
| Image mirroring into the boundary | Quay + `skopeo` | `mirror-images.sh`, `import-local.sh` |
| Agent identity on the cluster | Kubernetes RBAC | ServiceAccount + ClusterRole (`serviceAccount.rbacProfile`) |
| Persistent reports and skills | StorageClass / PVC | `persistence.*` |
| Key delivery without Secrets | Vault Agent Injector | `vault.*` |
| In-boundary LLM | Bob self-hosted server | `bobGateway.*` |
| Upstream models | AIaaS | `aiiaasUrl`, `aiiaasToken` |

A deployment is requested with a `BYOPRequest` that names the `productId` and a `clusterTarget`, and supplies chart values under `spec.overrides`. The product id comes from `catalog/metadata.yaml`:

```yaml
name: bobagent
sourceType: helm-git
sourceRepo: https://github.ibm.com/<repo>
sourceBranch: main
sourcePath: bob-agent/chart
targetType: helm-registry
```

**Dotted keys.** The catalog form sends `auth.apiKey` or `vault.enabled` as flat dotted keys, and Helm does not nest them under `.Values.auth`. A BYOP chart must accept both forms. Bob Agent does this in [`_helpers.tpl`](../../bob-agent/chart/templates/_helpers.tpl), and the dotted value wins:

```yaml
{{- define "bob-agent.gatewayUrl" -}}
{{- index .Values "bobGateway.url" | default .Values.bobGateway.url | default "" -}}
{{- end }}
```

**Hub registration.** With `byop.enabled=true`, the UI pod gets `import-local.sh` so the agent can package a chart, push it to Quay, mirror images with `skopeo` and create the `BYOPTemplate` on the hub.

---

## 3. What We Are Building

- A **CronJob** runs `bob run` on a schedule and writes the result to a PVC.
- A **web UI** lets authorized users run tasks, read reports, browse files, manage skills and chat.
- The agent reasons with a **self-hosted Bob server** inside the sovereign boundary, selected by one parameter (`bobGateway.url`).
- The agent's cluster identity is **least-privilege by default**.
- Secrets can come from **Vault** and never appear in the request.

| Component | Role |
| --- | --- |
| **Bob Agent** (`bob-agent`) | CronJob, Job or Deployment (`mode`) that runs `bob run --accept-license --trust "<task>"` |
| **Bob Agent UI** (`bob-agent-ui`) | Flask app on port 8080 behind a TLS edge Route. Runs its own `bob run` for Run Agent, Chat and Suggest |
| **Bob Shell** | The reasoning engine in both images. Uses `oc`/`kubectl`, MCP servers and skills as tools |
| **ConfigMap** `bob-agent-config` | Delivers `mcp.json`, `settings.json` and skills |
| **PVCs** | Reports, saved task and schedule, user skills |
| **Bob self-hosted server** (`bobselfhosted`) | In-cluster IBM Bob (Keycloak, Postgres, Redis, OpenSearch, model gateway) that provides inference |
| **AIaaS** | In-boundary model endpoint that the Bob gateway forwards to |

> - **`productId`**: the tile name. `bobagent` for the agent, `bobselfhosted` for the server.
> - **`clusterTarget`**: the ArgoCD / ACM managed cluster that receives the chart. Required by the agent chart, optional for the server on the hub.
> - **`namespace`**: `bob-agent` for the agent, `ibm-bob` for the server instance, `ibm-bob-operators` for its operators.

**Prerequisites.**

- A Sovereign Core hub with BYOP and ArgoCD / ACM, an app cluster, and platform-owner access with its API key.
- A cluster Quay, and a build host with `podman` and `yq`.
- An IBM entitlement key for `cp.icr.io`, to mirror the self-hosted Bob images.
- One RWX StorageClass (or an NFS server) for Bob, and an RWO StorageClass.
- A model endpoint the gateway can reach (for example AIaaS) and its token.
- Optional: Vault with the Agent Injector.

**Quickstart.** Deploy the server first, because the agent has no inference path until the gateway exists.

| # | Do this | Where |
| --- | --- | --- |
| 1 | Evaluate needs and choose RBAC and secret delivery | [Sections 5](#5-step-1--evaluate-the-agents-requirements) and [6](#6-step-2--design-access-control-and-cluster-permissions) |
| 2 | Mirror images, prepare RWX storage, deploy `bobselfhosted` | [Section 8](#8-step-4--deploy-the-bob-self-hosted-server) |
| 3 | Create the Inference key and copy the gateway CA | [Section 8.6](#86-values-to-hand-to-bob-agent) |
| 4 | Build and push `bob-shell` and `bob-agent-ui` | [Section 9.3](#93-build-and-push-the-images) |
| 5 | Import `bobagent` into the catalog | [Section 9.4](#94-import-into-the-catalog) |
| 6 | Create the `bobagent` request, then verify | [Section 10](#10-final-configuration-reference) |

---

## 4. Architecture and System Interactions

### 4.1 Architecture Diagram

<img width="1014" height="507" alt="image" src="https://github.com/user-attachments/assets/96b74613-489f-4a50-a871-54394ea9b79a" />


### 4.2 Provisioning Flow

<img width="683" height="523" alt="image" src="https://github.com/user-attachments/assets/7b911dda-e6ad-4742-a36c-6c336ab90ebd" />


### 4.3 Run Flow (scheduled and interactive)

<img width="645" height="427" alt="image" src="https://github.com/user-attachments/assets/bde40e21-3fce-4c5f-a26f-a93d1675684b" />


### 4.4 Credential Model

| Secret | Keys | Purpose |
| --- | --- | --- |
| `bob-agent-credentials` | `BOBSHELL_API_KEY` | Inference-scope key created in the **self-hosted** Bob portal |
| `bob-agent-ui-secrets` | `AIIAAS_TOKEN`, `OCP_AUTH_SECRET`, `BOB_UI_USERNAME`, `BOB_UI_PASSWORD` | Model back end and UI login |
| `instana-credentials` | `INSTANA_API_TOKEN` | Instana MCP server (optional) |
| `bob-agent-byop` | `import.env`, `import-local.sh` | Hub registration, only with `byop.enabled=true` |

With `vault.enabled=true`, the keys come from `/vault/secrets/*.env` instead and the chart creates no key Secrets. No password has a default in the chart ([Section 6.4](#64-passwords-are-supplied-by-the-tenant-never-defaulted)).

---

## 5. Step 1 — Evaluate the Agent's Requirements

Audit the agent against these dimensions before writing a chart.

### 5.1 Identity and access to the agent's UI

| Option | Bob Agent | Configuration |
| --- | --- | --- |
| Open access | Throw-away environments only | Leave auth empty |
| Built-in username / password | Supported, checked first | `ui.auth.username`, `ui.auth.password` |
| OpenShift token login wall | Supported | `ui.auth.ocpApiUrl`, `ui.auth.secret` |
| Account IAM / OIDC with roles | **Not used** | [Section 6.5](#65-what-an-account-iam-integration-would-add) |

Ask: is the UI exposed outside the cluster (then never leave it open), and do users need different permissions, such as view versus remediate (then built-in login is not enough)?

### 5.2 Cluster permissions the agent needs

List every Kubernetes verb the skills use, then grant exactly those. Bob Agent bundles eight skills, delivered from `chart/skills/<name>/SKILL.md` or inline under `skills:` in `values.yaml`. A file wins over an inline skill of the same name.

| Skill | What it does | Needs |
| --- | --- | --- |
| `k8s-health` | Triage unhealthy pods, nodes, events | Read pods, nodes, events, logs, metrics |
| `k8s-ops` | Restart, scale, drain, cordon, roll back, delete stuck pods | Patch workloads and nodes, delete pods, eviction |
| `postgres-db` | Query and analyze PostgreSQL (needs the postgres MCP server) | `pods/exec` |
| `compliance-report` (named `k8s-security-scan`) | Read-only security scan mapped to NIST SP 800-53 / OSCAL, written to `/workspace` | `get`, `list`, `describe`, `auth can-i`. Never prints Secret values. `Forbidden` is recorded as `not-assessed` |
| `concert-k8s-discovery` | Register the cluster and namespaces in IBM Concert | Read the Concert route and API key Secret, plus the cluster URL and token |
| `byop-import-existing-chart`, `helm-chart-create`, `byop-create-chart-import` | Scaffold, package and register Helm charts through BYOP | Create namespaces, workloads, Routes, `byop.cloud.ibm.com` resources |

### 5.3 Inference, storage and registry

| Dimension | Bob Agent |
| --- | --- |
| Inference | The Bob gateway forwards to one upstream endpoint, for example in-boundary AIaaS. Prompts and cluster data stay inside the boundary. Non-Bob models are not offered while a gateway is set |
| Persistence | Two RWO PVCs of 1Gi by default (`persistence.*`) |
| Images | `bob-shell` and `bob-agent-ui` must be in the cluster Quay **before** deploy (`registry.host`, `registry.org`) |
| Egress | None needed for inference. The agent talks only to the in-boundary gateway |
| Scheduling | `nodeSelector`, `tolerations`, `affinity` apply to the agent and the UI |

---

## 6. Step 2 — Design Access Control and Cluster Permissions

### 6.1 RBAC profile and guardrails

`serviceAccount.rbacProfile` selects the identity:

| Profile | Result | Use |
| --- | --- | --- |
| `scoped` (default) | A dedicated `ClusterRole` for what the skills need, plus a namespaced `Role` for the UI | Production and shared clusters |
| `cluster-admin` | Binds `cluster-admin` | Debugging only |

The scoped [`ClusterRole`](../../bob-agent/chart/templates/serviceaccount.yaml) does not grant writes to `clusterroles` or `clusterrolebindings`, `escalate`, `bind`, `impersonate`, webhooks, SCCs, node deletion or etcd/oauth/config. Add extras with `serviceAccount.extraRules`, or use `serviceAccount.clusterRoles: [view]` for a read-only monitor.

Unattended runs add a second layer. `settings.json` sets `"autoApprove": false` and pre-approves a fixed allow list, so the CronJob never blocks on a prompt and arbitrary shell is not approved:

| List | Contents |
| --- | --- |
| `tools.allowed` | `read_file`, `write_file`, `list_files`, and shell `oc`, `kubectl`, `helm`, `skopeo`, `yq`, `ls`, `cat`, `echo`, `mkdir`, `cp`, `chmod`, `cd`, `command -v`, `bash /opt/byop/import-local.sh` |
| `tools.exclude` | `oc debug`, `oc rsh`, `oc port-forward`, `oc proxy`, `oc adm policy`, creating clusterroles, clusterrolebindings or rolebindings, and the `kubectl` equivalents |

The allow list limits what the agent may try, and RBAC limits what the cluster allows. Tune the list in `bobConfig.settingsJson` without rebuilding the image. In the UI, the Chat tab runs shell blocks only after an explicit **Approve & Run** click.

### 6.2 External cluster access

To point the agent at another cluster, create a kubeconfig Secret and set:

```yaml
clusterAccess:
  useServiceAccount: false
  kubeconfigSecret: remote-kubeconfig   # oc create secret generic remote-kubeconfig --from-file=kubeconfig=...
```

### 6.3 Keeping keys out of the request (Vault)

Anything in the request overrides is stored in the `BYOPRequest` and the ArgoCD Application spec. Use Vault so keys and passwords never appear there.

| Parameter | Purpose |
| --- | --- |
| `vault.enabled` | Read keys from Vault, create no key Secrets (default `false`) |
| `vault.role` | Vault Kubernetes auth role bound to the `bob-agent` ServiceAccount |
| `vault.bobApiKeyPath`, `vault.aiiaasApiKeyPath` | KV v2 paths, property `apikey` |
| `vault.hubCredsPath`, `vault.quayCredsPath`, `vault.uiCredsPath` | KV v2 paths, properties `username` and `password` |

```bash
vault kv put secret/bob-agent/bob-apikey apikey=<BOB_API_KEY>
vault kv put secret/bob-agent/ui-creds   username=<ui-user> password=<ui-password>
vault policy write bob-agent-read - <<EOF
path "secret/data/bob-agent/*" { capabilities = ["read"] }
EOF
vault write auth/kubernetes/role/bob-agent bound_service_account_names=bob-agent \
  bound_service_account_namespaces=<namespace> policies=bob-agent-read ttl=1h
```

Do the same for `aiiaas-apikey`, `hub-creds` and `quay-creds` as needed. CronJob and Job pods use an init container only, so they can terminate. Hub and Quay logins go to the UI pod only. The Vault Agent Injector must be installed on the target cluster.

### 6.4 Passwords are supplied by the tenant, never defaulted

Every password is supplied when the instance is created, read from Vault, or absent (the feature stays off).

| Password | Parameter | Vault alternative |
| --- | --- | --- |
| Bob Agent UI login | `ui.auth.username`, `ui.auth.password` | `vault.uiCredsPath` |
| Quay login | `byop.quayUsername`, `byop.quayPassword` | `vault.quayCredsPath` |
| Hub login | `byop.hubUsername`, `byop.hubPassword` | `vault.hubCredsPath` |
| Bob API key | `bobApiKey` / `auth.apiKey` | `vault.bobApiKeyPath` |
| Bob admin (Keycloak) | `bobAdmin.password` | `bobAdmin.vault.*` |
| Registry pull secret (Bob) | `global.registryUsername`, `global.registryPassword` | Create the pull secret out of band |

- With no UI username, password or OCP login wall, the UI is open. Set one for any shared environment.
- `import-local.sh` has no credential fallback. It uses the caller environment, then `/vault/secrets/quay.env`, then `import.env`, and stops with an error if none is set.
- With `bobAdmin.vault.enabled=true`, no admin Secret is created. The Vault role must bind the password Job's ServiceAccount in the instance namespace.

### 6.5 What an Account IAM integration would add

For per-user permissions, follow the [Grafana golden pattern](https://github.com/IBM/sovereign-core-catalog/blob/main/docs/golden-pattern/grafana/grafana_case.md) on top of this one:

- OIDC client registration so users sign in with the platform identity.
- Product roles such as `BOBAGENT_VIEWER`, `BOBAGENT_OPERATOR` and `BOBAGENT_ADMIN`, bound at service-instance level.
- An `iam-proxy` sidecar or JWT decoding so the UI reads the roles.

This is **not implemented** in the current chart.

---

## 7. Step 3 — Choose the Inference Backend (Bob Self-Hosted)

Bob Agent reasons through the **Bob self-hosted server**, so prompts, cluster data and reports stay inside the boundary and the platform team controls the model (for example `gpt-oss` on AIaaS).

### 7.1 What changes in the agent

Setting `bobGateway.url` is the only switch ([`ui.yaml`](../../bob-agent/chart/templates/ui.yaml), [`gateway-ca.yaml`](../../bob-agent/chart/templates/gateway-ca.yaml)):

| Effect | Detail |
| --- | --- |
| Environment | `BOB_GATEWAY_URL` is set on the agent pod and the UI |
| Trust | With a CA, `NODE_EXTRA_CA_CERTS` and `SSL_CERT_FILE` point to `/etc/bob-ca/ca.crt`. Supply it as `bobGateway.caConfigMap` (key `ca.crt`) or `bobGateway.caPem` |
| API key | `auth.apiKey`, `auth.existingSecret` or Vault. It must be an Inference-scope key from the **self-hosted** portal |
| Model selector | One entry: "Self-hosted Bob gateway (`<family> <version>`)". A per-run model choice has no effect, because the gateway's router picks the model |
| Schedule changes | `/api/schedule` patches only `spec.schedule`, so `BOB_GATEWAY_URL` on the CronJob is untouched |

### 7.2 Gateway upstream

The **upstream** is the real model server the gateway forwards to. Bob Shell asks for a reserved alias, and the gateway rewrites the call to the configured provider.

```mermaid
graph LR
    A["bob run<br/>(Bob Agent pod)"] -->|"BOB_GATEWAY_URL<br/>alias 'premium-ide'"| B["Bob gateway<br/>bob-inference"]
    B -->|"model + base_url + INFERENCE_API_KEY"| C["Upstream<br/>OpenAI-compatible endpoint"]
    C --> D["vLLM / OpenShift AI / AIaaS"]
```

Two keys, two directions: the **Bob API key** authenticates the agent to the gateway, and the **inference key** (`INFERENCE_API_KEY`) authenticates the gateway to the upstream. Configure one core model at a time. The configuration is in [Section 8.4](#84-gateway-configuration).

### 7.3 Model label in the UI

The UI calls `GET <BOB_GATEWAY_URL>/v1/model/info` with the install's Bob key, takes the `premium-ide` entry and shows `model_info.family` + `model_info.version` (for example `gpt-oss 20b`). The result is cached for 60 seconds, times out after 3 seconds, and falls back to the plain label. Keep `model_info` in step with `openai_compatible.model`. When AIaaS is the upstream, list valid model ids with:

```bash
curl -s -H "Authorization: Bearer $AIIAAS_TOKEN" "$AIIAAS_URL/v1/models" | jq -r '.data[].id'
```

---

## 8. Step 4 — Deploy the Bob Self-Hosted Server

The `bobselfhosted` service installs IBM Bob **2.0.0-3** (chart `2.0.0`) as two sub-charts: `ibm-bob-cluster-scoped` (CRDs, cluster RBAC, namespaces) and `ibm-bob` (operators and the `Bob` custom resource).

### 8.1 What the chart installs

| Layer | Components |
| --- | --- |
| Cluster-scoped | CRDs for `Bob` and `BobIDP`, namespaces, cluster RBAC |
| Operators | `ibm-usage-metering`, `ibm-pg-operator`, `ibm-redis-cp`, `rhbk-operator` (Keycloak), `opencontent-opensearch` |
| Instance | `Bob` CR `bob-cr` in `ibm-bob`, `bob-inference-config` ConfigMap, optional `bob-inference-secret` |
| Prerequisites (`prereqs.*`) | cert-manager Operator and an NFS provisioner for the RWX StorageClass |
| Post-sync | A Job that sets the Keycloak user `bob-admin@bob.ibm.com` password from `bobAdmin.password` or Vault. With neither, the Job is not created |

There is no default admin password. Supply one at creation, or keep it in Vault.

### 8.2 Prerequisites

| Prerequisite | How |
| --- | --- |
| Images in the cluster Quay | `bob-selfhosted/mirror/mirror-images.sh <quay-host>` (47 images, by digest, safe to re-run). Needs the entitlement key |
| Quay robot account | Read access to `sovcloud/ibm-bob-mirror`, passed as `global.registryUsername` / `global.registryPassword` |
| RWX storage | `nfs-setup.sh` on the bastion, then `prereqs.nfs.server` / `prereqs.nfs.path` |
| RWO storage | An existing block StorageClass, for example `ocs-external-storagecluster-ceph-rbd` |
| License | `global.licenseAccept: true` |
| Hub only | `prereqs.certManager.enabled=false` and `prereqs.nfs.enabled=false` if the cluster already provides them |

### 8.3 Request parameters

Required (from [`schema.json`](../../bob-selfhosted/catalog/schema.json)): `namespace` and `global` with `licenseAccept`, `fileStorageClass`, `blockStorageClass`. A full example is [`request-2.0.8.json`](../../bob-selfhosted/import/request-2.0.8.json).

```yaml
spec:
  productId: bobselfhosted
  instanceId: ibm-bob
  clusterTarget: <managed-cluster-name>
  version: "<chart-version>"
  overrides:
    namespace: ibm-bob
    global:
      licenseAccept: true
      fileStorageClass: nfs-rwx
      blockStorageClass: ocs-external-storagecluster-ceph-rbd
      imagePullPrefix: <quay-host>/sovcloud/ibm-bob-mirror
      instanceNamespace: ibm-bob
      operatorNamespace: ibm-bob-operators
      registryUsername: <robot-account>
      registryPassword: <robot-token>   # read-only robot, never a personal credential
    bobAdmin:
      password: <bob-admin-password>    # or bobAdmin.vault.*
    prereqs:
      nfs: {server: <bastion-ip>, path: /srv/nfs/ocp-rwx}
    ibm-bob:
      bob:
        modelGateway:
          manageSecret: false
          modelConfig: |
            # see 8.4
```

### 8.4 Gateway configuration

`config.yaml` is rendered into the `bob-inference-config` ConfigMap. It maps the three Bob model names, `premium-ide`, `security` and `background`, to one OpenAI-compatible upstream, here AIaaS:

```yaml
x-providers:
  aiiaas: &aiiaas
    openai_compatible:
      model: <upstream-model-id>          # e.g. gpt-oss-20b, must exist in /v1/models
      base_url: https://<aiiaas-host>
      api_key: env.INFERENCE_API_KEY      # never a literal key here
    model_info: {exposed: true, provider: openai, family: gpt-oss, version: "20b",
                 max_input_tokens: 131072, max_output_tokens: 16384, mode: chat}

models:
  - &chat_llm
    <<: *aiiaas
    model_name: premium-ide
  - <<: *chat_llm
    model_name: security
  - <<: *chat_llm
    model_name: background

routers:
  - name: router
    strategy: static
    static: {default_model: premium-ide}
```

With `manageSecret: false`, create `bob-inference-secret` (holding `INFERENCE_API_KEY`) directly on the cluster, so the upstream key never enters the ArgoCD spec.

### 8.5 Switching the model later

Patch the **`BYOPRequest`**, not the ArgoCD Application, because `selfHeal` reverts direct edits. [`set-model.sh`](../../bob-selfhosted/set-model.sh) does this:

```bash
./set-model.sh gpt-oss-20b 20b
```

It patches `spec.overrides.ibm-bob.bob.modelGateway.modelConfig`, waits for `Synced/Healthy`, restarts `bob-inference` and prints the rendered settings. `HUB_KUBECONFIG`, `BYOP_REQUEST`, `CLUSTER_NAME` and `BASE_URL` override defaults that match one lab cluster.

### 8.6 Values to hand to Bob Agent

Once the Bob CR is `Ready`:

| Agent parameter | Where to get it |
| --- | --- |
| `bobGateway.url` | `https://api.bob.<instanceNamespace>.apps.<cluster-domain>` |
| `bobGateway.caConfigMap` or `caPem` | The `ca.crt` key of Secret `bob-bundle-tls` in the Bob namespace |
| `auth.apiKey` (or Vault) | Sign in to the Bob portal (Keycloak realm `bob`) and create an **Inference-scope** key |

```bash
oc get secret bob-bundle-tls -n ibm-bob -o jsonpath='{.data.ca\.crt}' | base64 -d > bob-ca.crt
oc create configmap bob-ca --from-file=ca.crt=bob-ca.crt -n bob-agent
```

---

## 9. Step 5 — Package the Bob Agent Chart for Provisioning

### 9.1 Chart structure

```text
bob-agent/
├── catalog/                # catalog.yaml, metadata.yaml (name: bobagent), schema.json
└── chart/
    ├── Chart.yaml, values.yaml, import-local.sh, build-and-push.sh
    ├── skills/             # <name>/SKILL.md, mounted into Bob
    ├── ui/                 # Flask app + templates
    ├── Dockerfile          # bob-shell image
    ├── Dockerfile.ui       # bob-agent-ui image
    └── templates/          # workload, ui, route, serviceaccount, configmap,
                            # secrets, gateway-ca, pvc, _helpers.tpl
```

### 9.2 Run modes and parameters

| `mode` | Resource | Behaviour |
| --- | --- | --- |
| `cronjob` (default) | `CronJob` | Cron `schedule`, `concurrencyPolicy: Forbid`, keeps 3 successful and 3 failed jobs |
| `job` | `Job` | Runs once |
| `deployment` | `Deployment` | Long-lived, for interactive or debug use |

The UI Deployment exists whenever `ui.enabled=true`. Both pods carry their own Bob Shell and PVC. The catalog form ([`schema.json`](../../bob-agent/catalog/schema.json)) requires `clusterTarget`, `namespace`, `byop.sovereignCoreApiKey`, `byop.hubApiUrl` and `byop.hubUsername`. Other groups are placement (`registryHost`, `schedule`, `image.tag`, `persistence.storageClass`), Bob key or `vault.*`, `bobGateway.*`, UI login, `aiiaas*`, `byop.*` and `extraHostAliases`. Other chart values can still be passed as overrides.

### 9.3 Build and push the images

The chart does not build images, and `import-local.sh` checks that they exist in Quay.

```bash
cd bob-agent/chart
export QUAY_USER=<quay-user> QUAY_PASSWORD=<quay-password>
./build-and-push.sh --registry-host <quay-host> <tag>   # needs yq and podman, builds linux/amd64
```

| Image | Contents |
| --- | --- |
| `bob-shell` (`Dockerfile`) | UBI9 Node.js 22, Bob Shell, `oc`/`kubectl`, `helm`, `yq`, `skopeo`, Python 3.11 + `mcp`. Runs `bob run --accept-license --trust` as UID 1001 (group 0) |
| `bob-agent-ui` (`Dockerfile.ui`) | UBI9 Python 3.11, Flask + gunicorn on 8080, the same tools and both MCP servers |

The build downloads from public hosts: `registry.redhat.io`, `raw.githubusercontent.com`, GitHub releases (`yq`), `mirror.openshift.com` (`OC_VERSION`, default `4.20`) and the Bob Shell installer at `bob.ibm.com`. If the build host cannot reach them, build elsewhere and push to the cluster Quay. Pin `image.tag` beyond a lab, because the default is `latest` with `pullPolicy: Always`.

### 9.4 Import into the catalog

```bash
# From the repo root, with import.env configured (Quay and platform-owner credentials)
./bob-agent/chart/import-local.sh ./bob-agent
```

It packages and pushes the chart to Quay, verifies that every image in `metadata.yaml` exists (it does not copy them), then applies the `BYOPTemplate` and the platform-owner secret on the hub.

### 9.5 Add your own skills and MCP servers

**Skills.** A skill is a `SKILL.md` with front matter. Ship it as `chart/skills/<name>/SKILL.md` (no `values.yaml` change), or inline under `skills:`. Each is mounted read-only at `/opt/app-root/src/.bob/skills/<name>/SKILL.md`. Users can also add skills in the UI, stored on the UI PVC.

```markdown
---
name: my-skill
description: >
  What it does and when to use it. Trigger phrases: "check x", "report on y".
---
# My Skill
Step-by-step instructions and the exact commands to run.
```

- Keep the folder name and the front matter `name` identical. The bundled `compliance-report` folder is named `k8s-security-scan`, which is easy to trip over.
- Use only commands in `tools.allowed`. There is no `grep`, `jq` or `python`, so filter with `-o jsonpath` or `-o custom-columns`.
- Add any new permissions with `serviceAccount.extraRules` and record them in the table in [Section 5.2](#52-cluster-permissions-the-agent-needs).

**MCP servers.** `bobConfig.mcpJson` lists the servers Bob starts. Two are bundled: `instana` (`INSTANA_BASE_URL` in `mcpJson`, token from `instana-credentials`) and `postgres` (used by `postgres-db`). Tools in `alwaysAllow` run without a prompt, so list only those you accept unattended. To add a server, add its entry, copy its script into both Dockerfiles, install its dependencies in `bob-shell` and rebuild. Set `"disabled": true` on servers you do not use, and replace the example Instana URL.

---

## 10. Final Configuration Reference

### 10.1 Bob Agent request

Field names follow `byop-broker/config/samples/byop_v1alpha1_byoprequest_helm_git.yaml`. Check the CRD on your hub for further required fields (for example `serviceId`, `planId`, `tenantId`).

```yaml
apiVersion: byop.cloud.ibm.com/v1alpha1
kind: BYOPRequest
metadata:
  name: bobagent-instance
  namespace: byop-service-broker
spec:
  productId: bobagent
  instanceId: bobagent-instance
  clusterTarget: <managed-cluster-name>
  version: "<chart-version>"
  overrides:
    registryHost: registry-quay-quay-enterprise.apps.<cluster-domain>
    namespace: bob-agent
    bobGateway.url: https://api.bob.ibm-bob.apps.<cluster-domain>
    bobGateway.caConfigMap: bob-ca          # ConfigMap with key ca.crt
    vault.enabled: true                     # preferred, or bobApiKey: <inference-key>
    ui.auth.username: <ui-user>
    ui.auth.password: <ui-password>         # or vault.uiCredsPath
    byop.enabled: true
    byop.sovereignCoreApiKey: <platform-owner-api-key>
    byop.quayUsername: <quay-user>
    byop.quayPassword: <quay-password>      # or vault.quayCredsPath
    byop.hubApiUrl: https://api.<hub-domain>:6443
    byop.hubUsername: <hub-user>
    byop.hubPassword: <hub-password>        # or vault.hubCredsPath
```

The dotted keys are the form the catalog sends. Traffic stays inside the boundary, so no egress configuration is needed.

### 10.2 Verify the first run

1. `oc get cronjob,deploy,pvc,route -n bob-agent` shows the expected objects, and the UI Route rejects unauthenticated access when auth is set.
2. Start a run from **Run Agent**, or with `oc create job --from=cronjob/bob-agent bob-agent-manual -n bob-agent` and `oc logs -n bob-agent -l job-name=bob-agent-manual -f`.
3. `oc logs deploy/bob-inference -n ibm-bob` shows the request, and the UI selector shows "Self-hosted Bob gateway".

The default `task:` in `values.yaml` reports CrashLoopBackOff, Pending and Error pods to the log and writes no files. Change `task:` for your own first job. Example prompts are in [`BOB-AGENT-SAMPLE-PROMPTS.md`](../../bob-agent/chart/BOB-AGENT-SAMPLE-PROMPTS.md).

### 10.3 Troubleshooting

| Symptom | Likely cause and check |
| --- | --- |
| `ImagePullBackOff` | Image not in Quay at `registry.host` / `registry.org` and the tag. Rerun `build-and-push.sh` |
| TLS error to the gateway | CA not trusted. Check `bobGateway.caConfigMap` or `caPem` and `NODE_EXTRA_CA_CERTS` |
| Auth error from the gateway | Key is not an Inference-scope key from the self-hosted portal |
| Model error from the gateway | `openai_compatible.model` not in the upstream `/v1/models`, or `bob-inference-secret` is wrong |
| `Forbidden` in a skill | Missing permission. Compare with [Section 5.2](#52-cluster-permissions-the-agent-needs) and add `extraRules` |
| Command refused | Not in `tools.allowed`, or in `tools.exclude` (`bobConfig.settingsJson`) |
| No `/vault/secrets/*` | Vault Agent Injector missing, or the role is not bound to the ServiceAccount |
| PVC `Pending` | `persistence.storageClass` does not exist. Set an RWO StorageClass |
| Bob CR not Ready | Check mirrored images, the RWX StorageClass and the pull secret ([Section 8.2](#82-prerequisites)) |

### 10.4 Upgrade, rotate and remove

| Task | How |
| --- | --- |
| Upgrade the agent | Push a new image tag, update `version` and `image.tag` on the request. With `latest`, run `oc rollout restart deployment/bob-agent-ui -n bob-agent` |
| Change the model | `set-model.sh` ([Section 8.5](#85-switching-the-model-later)). Never edit the ArgoCD Application |
| Rotate keys or passwords | Create a new key in the Bob portal and update Vault or the request overrides, then restart the pods |
| Remove | Delete the `bobagent` request first, then `bobselfhosted`. Check for leftover PVCs and namespaces |

---

## 11. Checklist Summary

### Evaluation Phase

- [ ] Decide who may use the UI and whether per-user roles are needed.
- [ ] List every Kubernetes verb the agent's skills need.
- [ ] Decide the upstream model endpoint for the Bob gateway.
- [ ] Confirm RWO (agent) and RWX (Bob) storage classes, and that the build host can reach the build-time sites.

### Design Phase

- [ ] Keep `serviceAccount.rbacProfile: scoped`, and add `extraRules` only for proven needs.
- [ ] Choose secret delivery: Vault (preferred), existing Secret, or chart-created Secret for dev only.
- [ ] Ship no default passwords. UI, Quay, hub and Bob admin passwords are tenant-supplied or come from Vault.
- [ ] Accept dotted BYOP keys in every helper that reads a form value.

### Implementation Phase

- [ ] Build and push `bob-shell` and `bob-agent-ui` to the cluster Quay.
- [ ] Run `mirror-images.sh` and `nfs-setup.sh`, deploy `bobselfhosted`, and wait for the Bob CR to be Ready.
- [ ] Create the Inference key in the self-hosted portal and copy the CA from `bob-bundle-tls`.
- [ ] Review `bobConfig.settingsJson` and `bobConfig.mcpJson`, and add your skills with their permissions.
- [ ] Fill in `catalog/schema.json`, then run `import-local.sh` for each catalog service.

### Validation Phase

- [ ] Objects exist, the UI rejects unauthenticated access, and a manual run produces output.
- [ ] `BOB_GATEWAY_URL` is on both pods and `bob-inference` logs the request.
- [ ] `oc auth can-i create clusterrolebindings --as=system:serviceaccount:bob-agent:bob-agent` returns `no`.
- [ ] With Vault: no `bob-agent-credentials` Secret exists, and `/vault/secrets/*.env` is present in the pod.
- [ ] With `bobAdmin.vault.enabled=true`: no `bob-admin-default-password` Secret, and the `bob-admin-set-password` Job log says the password was set.

---

## 12. References

- [Grafana golden pattern (IAM integration)](https://github.com/IBM/sovereign-core-catalog/blob/main/docs/golden-pattern/grafana/grafana_case.md)
- [Explore IBM Sovereign Core](https://www.ibm.com/products/sovereign-core)
- [Explore IBM Bob](https://bob.ibm.com/)
- [Custom services catalog (IBM Sovereign Core 1.3.0 documentation)](https://www.ibm.com/docs/en/sovereign-core/1.3.0?topic=catalog-custom-services)
- [Accessing IBM Bob self-hosted (IBM Bob documentation)](https://bob.ibm.com/docs/ide/enterprise/on-premises/accessing)
