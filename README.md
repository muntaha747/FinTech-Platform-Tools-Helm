<div align="center">

# 🧰 FinTech Platform Tools — Helm Charts

### The complete Kubernetes platform — GitOps, secrets, observability, mesh, policy and autoscaling — deployed by a single Argo CD ApplicationSet.

![Kubernetes](https://img.shields.io/badge/Kubernetes-platform-326CE5?style=for-the-badge&logo=kubernetes) ![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?style=for-the-badge&logo=argo) ![Vault](https://img.shields.io/badge/Vault-secrets-FFEC6E?style=for-the-badge&logo=vault) ![Prometheus](https://img.shields.io/badge/Prometheus-observability-E6522C?style=for-the-badge&logo=prometheus)

</div>

---

## 📖 Overview

Every platform capability the FinTech microservices depend on, packaged as Helm charts and deployed by one Argo CD ApplicationSet into the `platform-tools` namespace. GitOps delivery, secrets management, metrics, logs, service mesh, policy enforcement, runtime security and autoscaling — the full enterprise platform, reproducible from Git.

## 🏗️ Architecture

![Architecture](docs/diagrams/platform-tools-architecture.svg)

## 🔄 How It Works

1. Argo CD (installed from its own Helm chart) watches this repo.
2. A single ApplicationSet generates one Application per platform tool.
3. All tools sync into the `platform-tools` namespace with prune + selfHeal.
4. Microservice charts consume the platform: Vault secrets, Prometheus scraping, Rollouts delivery, HPA metrics.
5. Deleting the ApplicationSet cleanly removes everything it created (`preserveResourcesOnDeletion: false` + resources finalizer).

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| GitOps | Argo CD, Argo Rollouts |
| Secrets | HashiCorp Vault + Vault Secrets Operator |
| Observability | kube-prometheus-stack, Loki, Fluent Bit, Alloy |
| Mesh | Istio (istio-base, istiod) |
| Security | Kyverno policies, Falco + Falcosidekick |
| Scaling | KEDA, Karpenter, metrics-server |
| Storage | cluster-vault-storage (gp3) |

## 📁 Repository Structure

```text
argo-cd/  argo-rollouts/  vault/  vault-secrets-operator/
kube-prometheus-stack/  loki/  fluent-bit-aggregator/  alloy-operator/
istio-base/  istiod/  kyverno/  falco/  falcosidekick/
keda/  karpenter/  metrics-server/  cluster-vault-storage/
```

## ⚙️ Environments & Configuration

| Item | Value | Notes |
|---|---|---|
| `Namespace` | platform-tools | Every tool, one namespace |
| `Destination` | kubernetes.default.svc | In-cluster Argo CD |
| `Sync` | prune + selfHeal | Git is source of truth |
| `Cleanup` | finalizer | Delete removes all resources |

## 🚀 CI/CD & GitOps Flow

![Flow](docs/diagrams/platform-gitops-flow.svg)

Platform changes are Git changes: edit chart values, push, Argo CD syncs. Live `kubectl edit` changes are reverted by selfHeal — exactly as GitOps should behave.

## 🔐 Security

Vault with Kubernetes auth and per-service roles/policies, Kyverno admission policies, Falco runtime threat detection, network policies per workload namespace.

## 📊 Observability

Prometheus + Grafana + Alertmanager for metrics, Loki for logs, ServiceMonitors per microservice, Argo Rollouts dashboard and Argo CD extensions.

## 🏁 Getting Started

```bash
kubectl apply -f platform-tools-applicationset.yaml
kubectl get applications -n platform-tools
```

## 🏆 Project Highlights

- ⭐ Entire platform from one ApplicationSet
- ⭐ GitOps-managed: drift is auto-corrected
- ⭐ Production-grade observability and security stack
- ⭐ Clean teardown with finalizer-based cleanup

---

<div align="center">

**Part of the FinTech Enterprise Platform** — microservices, GitOps delivery, and a full Kubernetes platform, built end to end.

</div>
