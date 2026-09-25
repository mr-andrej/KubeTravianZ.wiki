## Diagram 4 — GitOps flow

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
flowchart LR
    subgraph REPOS["GitHub"]
        APPREPO["KubeTravianZ (this repo)<br/>game code + Dockerfile"]
        DEPLOYREPO["kubetravianz-deploy<br/>K8s manifests (Helm charts)<br/>+ sealed secrets"]
    end
    subgraph CI["GitHub Actions"]
        BUILD["build & test<br/>php -l, tests/, docker build"]
        PUSH["push image → GHCR<br/>tag: sha + latest"]
        BUMP["update image tag<br/>in deploy repo"]
    end
    subgraph CLUSTER["K8s cluster"]
        ARGO["ArgoCD<br/>watches deploy repo"]
        SEAL["Sealed Secrets controller"]
        NS["namespace: travianz<br/>web / cron / mariadb / ingress"]
        INITJOB["Job: travianz-db-init<br/>(idempotent, Helm hook)"]
    end
    APPREPO -->|"push to main"| BUILD
    BUILD --> PUSH --> BUMP
    DEPLOYREPO -->|"diff / sync"| ARGO
    BUMP --> DEPLOYREPO
    ARGO -->|"kubectl apply"| NS
    SEAL -->|"unseals"| NS
    INITJOB -->|"runs before web on first install"| NS
```

## Repo split

- **This repo** stays the application: code, Dockerfile, tests, and (new)
  `deploy/` Helm chart for the game itself.
- **Deploy repo** (`kubetravianz-deploy`, can start as a `deploy/` dir promoted
  later): rendered values, environment overlays, sealed secrets. ArgoCD watches
  it. App-of-apps pattern: one root Application → platform charts + travianz.

## The install wizard problem — solved declaratively

Recap of the enemy: the wizard writes `GameEngine/config.php`, renames
`install/` away, touches `var/installed`, and generates a random table prefix
in a PHP session. None of that belongs in a cluster. Solution, three parts:

### a) config.php as rendered ConfigMap

`install/data/constant_format.tpl` is already a `%TOKEN%` template. A small
render step (Helm `tpl` or envsubst in an init container) produces
`config.php` from Helm values (server name, speeds, world size, feature flags
like the new tribes, DB creds from the sealed secret) plus the fixed answers
the wizard would have asked. Mounted read-only at `GameEngine/config.php`.
Admin-panel config editing is sacrificed on the GitOps altar — edits happen in
git. Documented as a deliberate trade-off.

### b) DB init Job (idempotent)

Port of `scripts/install_headless.py` (proven locally: config → structure →
world data → croppers → accounts in ~6 s on a 100×100 world) into a CLI PHP
script that runs in-cluster:

1. If `<prefix>users` table exists → exit 0 (idempotent).
2. Else call the same `Admin/database.php` functions the wizard does:
   `createDbStructure()`, `populateWorldData()`, `populateCroppers()`.
3. Seed Multihunter/Support/Nature/Taskmaster + admin account (credentials
   from sealed secret).
4. `touch var/installed` equivalent: a row/ConfigMap marker.

Runs as a Helm pre-install/pre-upgrade hook or ArgoCD sync wave before web.
The random table prefix becomes a Helm value (`s1_` default) — randomness was
only security-through-obscurity anyway.

### c) install/ directory ships but is dead

The Dockerfile does not serve `/install` in the K8s image (or ingress blocks
it). Wizard remains available for local docker-compose dev, where it belongs.

## Secrets

- **Sealed Secrets** (kubeseal): DB password, cron HTTP key, dex/Keycloak
  client secrets, Datadog API key. Encrypted blobs live in the deploy repo;
  only the cluster controller can decrypt.
- No secrets in Helm values plaintext; CI has a `grep` guard for that.

## Rollout defense mechanism

Per the roadmap: ArgoCD `syncPolicy` with `selfHeal: true` (drift = reverted),
web Deployment with `strategy: RollingUpdate maxUnavailable: 0`, plus
`preStop` drain. A failed rollout leaves the old ReplicaSet serving; ArgoCD
marks Degraded and the demo keeps running. Rollback = `git revert` + sync.
