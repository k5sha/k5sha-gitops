<div align="center">

# ⚓ GitOps Infrastructure: ArgoCD & K3s

![K3s](https://img.shields.io/badge/K3s-%23FFC629.svg?style=for-the-badge&logo=k3s&logoColor=black)
![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-ef7b4d?style=for-the-badge&logo=argo&logoColor=white)
![HashiCorp Vault](https://img.shields.io/badge/vault-533591?style=for-the-badge&logo=vault&logoColor=white)
![Tailscale](https://img.shields.io/badge/tailscale-533591?style=for-the-badge&logo=tailscale&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)

[![PR Validation](https://github.com/k5sha/k5sha-gitops/actions/workflows/pr-validation.yaml/badge.svg)](https://github.com/k5sha/k5sha-gitops/actions/workflows/pr-validation.yaml)
[![Image Security Scan](https://github.com/k5sha/k5sha-gitops/actions/workflows/image-security-scan.yaml/badge.svg)](https://github.com/k5sha/k5sha-gitops/actions/workflows/image-security-scan.yaml)

</div>



## 🏗 Architecture Overview

This repository serves as the **Single Source of Truth (SSOT)** for a self-hosted, single-node **K3s** cluster running on Debian. Infrastructure components, workloads, observability stacks, and security policies are managed declaratively via **ArgoCD** using the **App-of-Apps** pattern, ensuring continuous reconciliation between Git and live cluster state.

<img width="4450" height="auto" alt="K5sha-gitops Architecture" src="https://github.com/user-attachments/assets/a9fab2a6-f9ec-4cbb-a36c-d02dd7f45940" />

[🔗 View Interactive Architecture Diagram in Lucidchart](https://lucid.app/lucidchart/6d25d56c-a659-48dd-a1b4-fc5e88a9af88/edit?viewport_loc=-158%2C-647%2C3037%2C1812%2C0_0&invitationId=inv_54d01f55-9acd-4caf-bc1a-574ca8b8f68d)

### Core Design Principles
* **Declarative GitOps:** All cluster changes flow through Pull Requests with automated static analysis and policy checks before synchronization.
* **Zero-Trust Control Plane:** The Kubernetes API (`6443`) and internal dashboards are completely isolated from the public internet and accessible exclusively over a private **Tailscale** mesh.
* **Zero Plain-Text Secrets:** Sensitive credentials never enter Git; secrets are centrally managed in **HashiCorp Vault** and synced dynamically via **External Secrets Operator (ESO)**.
* **Resource-Efficient Observability:** Built around a lightweight footprint tailored for single-node VPS constraints using **Prometheus**, **Grafana**, and **Grafana Loki**.

## 📂 Repository Structure

```text
.
├── apps/                       # ArgoCD Application definitions
│   ├── alerting.yaml           # PrometheusRules, ServiceMonitors & ESO wiring
│   ├── argocd-ui.yaml          # ArgoCD UI ingress for the self-managed install
│   ├── calculator.yaml         # Information & coding theory calculator
│   ├── external-secrets.yaml   # External Secrets Operator (Helm)
│   ├── logs.yaml               # Grafana Loki & Promtail stack (Helm)
│   ├── monitoring.yaml         # kube-prometheus-stack (Helm)
│   ├── portfolio.yaml          # Personal portfolio web application
│   ├── tailscale-operator.yaml # Tailscale Operator (Helm)
│   ├── tailscale.yaml          # Tailscale ESO wiring & kubectl access
│   ├── tg-bot.yaml             # Asynchronous Telegram media bot
│   ├── tikceto.yaml            # Tikceto microservices stack
│   └── vault.yaml              # HashiCorp Vault (Helm)
├── bootstrap/                  # Cluster initialization entry point
│   └── root.yaml               # Root ArgoCD Application (App-of-Apps)
├── docs/
│   └── runbooks/               # Docs-as-Code alert response procedures
│       ├── _template.md        # Standardized runbook template
│       └── VaultSealed.md      # Vault unseal & ESO recovery guide
├── manifests/                  # Kubernetes manifests (plain YAML)
│   ├── argocd/                 # ArgoCD UI ingress (install itself is out-of-band)
│   ├── calculator/
│   ├── monitoring/             # Alert rules, Vault scrape target, Telegram secret
│   ├── portfolio/
│   ├── tailscale/
│   ├── tg-bot/
│   └── tikceto/
├── .trivyignore                # Trivy misconfiguration suppressions (see file for details)
└── README.md
```



## ⚙️ Cluster Bootstrapping

To provision the entire stack onto a fresh K3s cluster with ArgoCD installed:

1. **Deploy the Root Application:**
   ```bash
   kubectl apply -f bootstrap/root.yaml
   ```
2. **Automated Reconciliation:**
   ArgoCD recursively discovers all `Application` manifests inside `apps/`, provisioning namespaces, PersistentVolumeClaims (`local-path`), workloads, and their Ingress routes (`traefik` for public workloads, `tailscale` for internal dashboards).



## 🔐 Security & Zero-Trust Networking

### 🌐 Tailscale Mesh & Subnet Routing
* **Control Plane Isolation:** Public access to port `6443` and administrative UIs (ArgoCD, Grafana, Vault) is blocked at the network edge.
* **Subnet Router:** A dedicated Tailscale pod advertises internal pod and service CIDRs (`10.42.0.0/16`, `10.43.0.0/16`) to authorized nodes, enabling direct `kubectl` and `k9s` access without SSH port forwarding.
* **Tailscale Kubernetes Operator:** Exposes internal services cleanly to the private Tailnet with automated TLS certificates.

### 🗝️ Secrets Management (Vault + ESO)
* **HashiCorp Vault:** Acts as the centralized KV secrets engine deployed as a `StatefulSet` backed by persistent storage.
* **External Secrets Operator (ESO):** Authenticates against Vault and reconciles `ExternalSecret` resources into native Kubernetes `Secret` objects automatically.



## 📊 Observability & Operational Runbooks

* **Metrics & Alerting:** `kube-prometheus-stack` collects node, K3s, and workload metrics. **Alertmanager** routes firing alerts to Telegram and strips `runbook_url` into every notification.
* **Log Aggregation:** **Grafana Loki** (monolithic) paired with **Promtail** for ingestion provides low-memory log storage and LogQL querying without the overhead of JVM-based stacks.
* **Docs-as-Code Runbooks:** Incident response procedures live alongside infrastructure manifests under `docs/runbooks/` (following the `kubernetes-mixin` format) so every critical alert maps directly to a reproducible recovery guide.

### 📟 Alerting to Telegram

Alertmanager ships with `kube-prometheus-stack` and speaks Telegram natively (`telegram_configs`), so no webhook bridge is required.

* **Rules** — `manifests/monitoring/prometheus-rule-vault.yaml` (`VaultSealed`, `VaultDown`, `VaultMetricsAbsent`).
* **Scrape target** — `manifests/monitoring/servicemonitor-vault.yaml` reads `/v1/sys/metrics?format=prometheus` from Vault (telemetry is already enabled in `apps/vault.yaml`).
* **Routing** — only `warning`/`critical` reach Telegram; `info`/`none` (and `Watchdog`) go to an empty `null` receiver.
* **UIs** — every dashboard is exposed through a Tailscale L7 `Ingress` with a valid TLS certificate on port 443:
  * Alertmanager (status, silences) — `https://monitoring-alerts.<tailnet>.ts.net`
  * Grafana — `https://grafana.<tailnet>.ts.net`
  * Prometheus (rules, targets, PromQL) — `https://monitoring-prometheus.<tailnet>.ts.net`
  * ArgoCD — `https://argocd.<tailnet>.ts.net`

> ArgoCD is bootstrapped outside this repository (see *Cluster Bootstrapping*). For the Tailscale ingress to reach it over plain HTTP, its `argocd-cmd-params-cm` must contain `server.insecure: "true"`.
* **Bot token** — never in Git: ESO syncs `secret/alertmanager` from Vault into the `alertmanager-telegram` Secret, which is mounted via `alertmanagerSpec.secrets` and referenced with `bot_token_file`.

One-time Vault bootstrap:

```bash
vault policy write alertmanager-eso - <<'EOF'
path "secret/data/alertmanager" {
  capabilities = ["read"]
}
EOF

vault write auth/kubernetes/role/alertmanager-eso-role \
  bound_service_account_names=alertmanager-eso-sa \
  bound_service_account_namespaces=monitoring \
  audience=vault \
  policies=alertmanager-eso \
  ttl=1h

vault kv put secret/alertmanager telegram_bot_token='<token from @BotFather>'
```

Then put the group `chat_id` into `apps/monitoring.yaml` and verify:

```bash
kubectl get externalsecret -n monitoring alertmanager-telegram
POD=$(kubectl -n monitoring get pod -l app.kubernetes.io/name=alertmanager -o jsonpath='{.items[0].metadata.name}')
kubectl -n monitoring exec "$POD" -c alertmanager -- \
  amtool check-config /etc/alertmanager/config/alertmanager.yaml
```

> On a fresh cluster the Alertmanager pod stays `Pending` until ESO creates the token Secret. Since Kubernetes `Secret` objects survive reboots, alerts keep flowing even while Vault is sealed.



## 🚀 CI/CD & Security Gatekeepers

Every change in this repository is validated via **GitHub Actions** before reaching the cluster:

<img width="4450" height="auto" alt="GitHub Actions CI/CD Pipelines" src="https://github.com/user-attachments/assets/65a3e593-c213-4ee5-891a-4e23d5a37dd3" />

### 📋 PR Validation (`pr-validation.yaml`)
Triggered on every Pull Request targeting `main`:
* **Kube-Linter:** Enforces workload hardening (`SecurityContext`, non-root execution, read-only root filesystems, CPU/memory limits).
* **Trivy IaC Scan:** Detects misconfigurations and insecure defaults across Kubernetes YAML manifests.
* **Schema & Sanity Validation:** Verifies YAML syntax with `yq` and validates required ArgoCD `Application` fields to prevent broken sync states.

### 🛡️ Image Security Scan (`image-security-scan.yaml`)
* **Dynamic Matrix Generation:** Automatically parses container image references across `manifests/` and builds a parallel scan matrix.
* **Vulnerability Auditing:** Scans every image with **Trivy** for `HIGH` and `CRITICAL` CVEs on schedule and on manifest updates.



## 🗺️ Roadmap

- [x] Configure **Tailscale Subnet Router** & Operator for zero-trust `kubectl`/`k9s` access.
- [x] Deploy **HashiCorp Vault** and **External Secrets Operator** for centralized secret delivery.
- [x] Implement lightweight log aggregation with **Grafana Loki**.
- [x] Establish **Docs-as-Code** operational runbooks in `docs/runbooks/`.
- [x] Route Prometheus alerts to **Telegram** via Alertmanager with `runbook_url` deeplinks.
- [ ] Configure automated off-site backups (S3/R2) for stateful PVCs and K3s SQLite snapshots.
- [ ] Evaluate Vault Transit auto-unseal to eliminate manual intervention after node reboots.



<div align="center">

Made with ❤️ by **Yurii Yevtushenko**

</div>