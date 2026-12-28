# Hybrid Cloud 2-Node k3s Homelab & DevOps Stack

Production self-hosted hybrid infrastructure spanning **Oracle Cloud (ARM64)** and an on-premise **Raspberry Pi**, connected privately over an encrypted **Tailscale** mesh VPN.

## Architecture

```mermaid
flowchart TB
    GH["GitHub (Single Source of Truth + Actions CI)"] -->|GitOps Auto-Sync| ARGO["ArgoCD (k3s)"]
    USER["HTTPS Traffic (443)"] --> CADDY["Caddy Reverse Proxy (Auto TLS)"]

    subgraph CLOUD["Oracle Cloud ARM64 Node (k3s Control Plane + Docker)"]
        CADDY
        ARGO
        PROM["Prometheus (:9090) + node-exporter (:9100)"] --> GRAF["Grafana (:3000)"]
        VAULT["HashiCorp Vault (:8200, Shamir 2/3, Raft)"]
        LONG1["Longhorn Distributed Storage"]
    end

    CLOUD <-->|Encrypted Tailscale Mesh VPN| RPI

    subgraph RPI["On-Premise Raspberry Pi (k3s Worker Node)"]
        PODS["HA Replicated Workloads"]
        LONG2["Longhorn Replicas"]
    end
```

## Tech Stack

| Layer | Tools | Purpose |
| :--- | :--- | :--- |
| **OS & Networking** | Ubuntu 24.04 LTS, SSH (`ed25519`), Tailscale, Caddy | Hardened Linux servers, encrypted mesh VPN, automatic HTTPS/TLS reverse proxy |
| **Containers & Orchestration** | Docker, Docker Compose, k3s (2-node HA) | Containerized workloads & multi-node Kubernetes orchestration |
| **Persistent Storage** | Longhorn (`StorageClass`, `PVC` `RWO`) | Dynamic distributed block storage across nodes |
| **CI/CD & GitOps** | GitHub Actions, ArgoCD | Automated YAML validation on push + declarative GitOps sync (`prune`, `selfHeal`) |
| **Observability** | Prometheus, `node-exporter`, Grafana | 15s metric scraping, PromQL health checks (`up`), dashboards & alerting |
| **Security & Secrets** | HashiCorp Vault (`Shamir 2-of-3`, `Raft`), `.gitignore` | Zero secrets in Git, sealed-by-default encrypted secret storage |

## Repository Layout

- `k8s/` — Declarative Kubernetes `Deployment`, `Service` (`ClusterIP`), and Longhorn `PersistentVolumeClaim` manifests.
- `argocd/` — GitOps `Application` manifest configured with automated sync, pruning, and self-healing.
- `monitoring/` — Prometheus scrape configuration (`15s` interval targeting Prometheus & `node-exporter`).
- `.github/workflows/` — CI pipeline that automatically validates every YAML manifest on push and pull requests.

## Daily Operations & Troubleshooting

```bash
kubectl get nodes -o wide
kubectl get deploy,pod,svc -n <namespace> -o wide
kubectl get sc && kubectl get pvc -n <namespace>
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get applications -n argocd
docker exec prometheus wget -qO- 'http://localhost:9090/api/v1/query?query=up'
docker exec -e VAULT_ADDR=http://127.0.0.1:8200 vault vault status
```
