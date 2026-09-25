Cluster: Kubespray-deployed Kubernetes (v1.30.x line), containerd, calico,
on the 3 EC2 from doc 02. This doc covers the shared platform layer — the
things that exist before TravianZ is deployed.

## Diagram 2 — Platform layer

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#ffffff',
    'primaryColor': '#f8fafc',
    'primaryTextColor': '#1e293b',
    'primaryBorderColor': '#64748b',
    'lineColor': '#475569',
    'secondaryColor': '#e2e8f0',
    'tertiaryColor': '#f1f5f9',
    'mainBkg': '#ffffff',
    'nodeBorder': '#64748b',
    'clusterBkg': '#f8fafc',
    'clusterBorder': '#94a3b8',
    'titleColor': '#0f172a',
    'edgeLabelBackground': '#ffffff'
  }
}}%%
flowchart TB
    subgraph CLUSTER["Kubernetes cluster (Kubespray)"]
        subgraph CPNS["control plane (cp-1, tainted)"]
            API["kube-apiserver"]
            ETCD["etcd"]
            SCHED["scheduler + controllers"]
        end
        subgraph INGNS["namespace: ingress-nginx"]
            ING["ingress-nginx controller<br/>DaemonSet on workers<br/>hostPort 80/443 (no AWS LB)<br/>sticky-session annotations for the game"]
        end
        subgraph CERTNS["namespace: cert-manager"]
            CM["cert-manager<br/>ClusterIssuer: letsencrypt-prod (HTTP-01)"]
        end
        subgraph ARGONS["namespace: argocd"]
            ARGO["ArgoCD<br/>GitOps engine — cluster truth = git repo"]
        end
        subgraph SECNS["namespace: kube-system / sealed-secrets"]
            SS["Sealed Secrets controller<br/>(Bitnami kubeseal)"]
        end
        subgraph AUTHNS["namespace: auth"]
            DEX["dex — OIDC hub"]
            KC["Keycloak — user store / IdP"]
        end
        subgraph OBSNS["namespace: observability"]
            DD["Datadog Agent DaemonSet<br/>(metrics, logs, APM-lite)"]
            HL["Headlamp — cluster UI"]
        end
        subgraph STONS["namespace: storage"]
            EFSCTRL["efs-csi driver<br/>→ EFS (RWX)"]
        end
    end
    GIT["GitHub repo<br/>kubetravianz-deploy (desired state)"]:::ext
    USER["Admin / teacher (browser)"]:::ext
    GIT -->|"poll / webhook sync"| ARGO
    ARGO -->|"applies manifests, decrypts via"| SS
    USER -->|"HTTPS via ingress hostPort"| ING
    ING --> ARGO
    ING --> HL
    ING --> DEX
    DEX -->|"upstream IdP"| KC
    ARGO -.->|"OIDC login"| DEX
    HL -.->|"OIDC login"| DEX
    classDef ext fill:#e0e7ff,stroke:#3730a3,color:#1e293b
```

## Why hostPort instead of a LoadBalancer

AWS charges ~$18/mo per ELB — 9% of the whole budget for something two free
open ports can do. ingress-nginx runs as a **DaemonSet pinned to the two
workers** with `hostPort: 80/443`. Player traffic hits the workers' public IPs
directly. Trade-off, accepted deliberately:

- No LB health checking — if a worker dies, its IP stops answering. Both worker
  IPs are published (see DNS below); browsers retry the other.
- hostPort bypasses the Service proxy for ingress only; everything behind the
  controller is normal ClusterIP.

## DNS & TLS with ephemeral IPs — sslip.io

No domain purchased. `sslip.io` (magic DNS: `54.170.1.2.sslip.io` → `54.170.1.2`)
gives free hostnames that encode whatever public IP the workers currently have.

- Hostnames: `travianz.<worker-ip>.sslip.io`, `argocd.<ip>.sslip.io`, etc.
- cert-manager issues per-hostname certs via **HTTP-01** (port 80 hostPort is
  reachable — that's the whole trick).
- **Elastic IPs are pinned on both workers** (decided: reliability-first
  build, doc 02). Public IPs never change, so sslip.io hostnames and
  Let's Encrypt certs are immortal across stop/start/replace. The ephemeral-IP
  boot re-render script remains in the repo as the fallback path, but is not
  used in the default build.

## Namespaces

| Namespace | Contents |
|---|---|
| `ingress-nginx` | controller DaemonSet |
| `cert-manager` | cert-manager + ClusterIssuers |
| `argocd` | ArgoCD |
| `auth` | dex, Keycloak (+ its postgres or embedded H2→postgres) |
| `observability` | Datadog agent, Headlamp |
| `storage` | efs-csi driver pieces |
| `travianz` | the game (doc 04) |
| `travianz-system` | DB init Job, backup CronJob, sealed secrets for the app |

## Resource guardrails

4 GB per node is real money's worth of tight. Every workload ships with
`requests`/`limits`; the platform layer is budgeted ~1.2 GB per worker, leaving
~2.5 GB for Travianz + HPA headroom. Keycloak is the fattest platform pod
(~700 MB request) — if pressure shows, Keycloak moves to the control plane
node (it has headroom after etcd).
