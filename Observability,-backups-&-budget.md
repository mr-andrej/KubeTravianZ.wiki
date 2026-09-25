Operating stance: **MY OWN credits, run 24/7, no shutdown schedule.** I have to make the 200 $ last till the keynote.

## Diagram 6 — Ops plane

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
    subgraph CLUSTER["K8s cluster"]
        DDAGENT["Datadog Agent DaemonSet<br/>host metrics, container metrics,<br/>MariaDB + Apache integrations"]
        BACKUP["CronJob: travianz-backup (nightly 03:17)<br/>mysqldump → gzip"]
        HPA["HPA: travianz-web<br/>CPU 70% → 2..4 replicas"]
        K6["scripts/load/k6 run<br/>(load-scaling demo)"]
    end
    DD["Datadog (free tier, 5 hosts)<br/>dashboards + alerts"]:::ext
    EFS["EFS: backup staging dir"]:::aws
    S3["S3: kubetravianz-backups<br/>lifecycle: 30 d → delete"]:::aws
    DLM["AWS DLM lifecycle policy<br/>nightly EBS snapshots, keep 7"]:::aws
    DDAGENT -->|"metrics/logs"| DD
    BACKUP --> EFS -->|"aws s3 cp (instance profile)"| S3
    DLM -.->|"snapshots etcd + mariadb volumes"| CLUSTER
    K6 -->|"hammers login/dorf pages"| HPA
    classDef ext fill:#e0e7ff,stroke:#3730a3,color:#1e293b
    classDef aws fill:#fef3c7,stroke:#92400e,color:#1e293b
```

## Monitoring (teacher checkbox: dashboard)

- **Datadog free tier** (5 infrastructure hosts, 1-day metric retention):
  agent DaemonSet + Cluster Agent. Dashboards: node CPU/mem/disk, pod restarts,
  MariaDB QPS/slow queries, Apache RPS. Alert: cron marker stale > 3 min
  (game heartbeat dead) and cert expiry.
- **Headlamp** behind dex (doc 06) for the live "show the teacher the cluster"
  moment.
- No Prometheus/Grafana stack: on 4 GB nodes the RAM cost is real, Datadog is
  free, and the checkbox says "a monitoring dashboard", not "self-hosted".

## Backups (bonus checkbox)

1. **CronJob nightly**: `mysqldump --single-transaction` → EFS staging →
   `aws s3 cp` (node instance profile, no keys in the pod). 30-day lifecycle.
2. **EBS snapshots** via AWS Data Lifecycle Manager: etcd volume + MariaDB
   PVC volume, nightly, keep 7.
3. Restore drill is part of the demo script: snapshot → new volume →
   fresh cluster → init Job skipped (DB present) → game back.

## Load-scaling scripts (teacher checkbox)

- `scripts/load/run-k6.sh` — k6 scenario: register → login → village overview
  loop, ramp 0→100 VUs. Numbers captured for the report.
- HPA on `travianz-web` (CPU 70%, 2–4 replicas) reacts live; sticky sessions
  keep players consistent while scaling.
- `infra/kubespray/scale-worker.yml` — add a 3rd worker to inventory + run
  Kubespray `scale.yml`; documented as the horizontal-node answer (Cluster
  Autoscaler/Karpenter noted as the "real world" upgrade, not built: ASG
  machinery vs. demo value).

## Budget — reliability-first, $200 credits, t4g (ARM64)

On-demand reference: t4g.medium = $0.0384/h ≈ **$28.05/mo**. No spot anywhere
— availability is the point of this build.

| Item | Monthly |
|---|---|
| 3× t4g.medium on-demand (24/7) | $84.15 |
| 2 Elastic IPs (workers) | $7.20 |
| EBS gp3 ~90 GB (incl. etcd + 2× MariaDB PVCs) | ~$7.20 |
| EFS + S3 backups | ~$1.00 |
| Data transfer | ~$5.00 |
| **Total** | **~$105/mo → ~1.9 mo runway on $200** |

**Runway lever: pause when idle.** Stopped instances bill only EBS + EIPs
(~$13/mo). Because EIPs are pinned, resume is start-instances + one sanity
playbook with **zero DNS/cert churn** — that is exactly what the EIPs buy.

| Duty cycle | Monthly | Runway |
|---|---|---|
| 24/7 all semester | ~$105 | ~1.9 mo |
| Paused 50% (dead weeks, nights before nobody looks) | ~$60 | ~3.3 mo |
| Paused 70% (demo-days only) | ~$38 | ~5.2 mo |

The course calendar decides the duty cycle; the Ansible teardown/rebuild
rehearsal (doc 02) guarantees pausing never costs setup time.

Optimizations kept (cheap, not fragile): ARM64 t4g pricing, no AWS LB
(ingress hostPort, doc 03), Datadog free tier, Let's Encrypt, sslip.io.

Check the credit **expiry date** in the console — runway math means nothing if
credits die before the course ends.

## Risks accepted (stated for the report)

- **Single control plane** — etcd quorum is impossible on the teacher's
  3-instance spine. cp-1 loss = API down, game keeps running on last-known
  state; restore from etcd snapshot. Documented ceiling (doc 02).
- **Manual DB failover** — no quorum for safe auto-promotion on 3 nodes;
  runbook targets < 5 min, rehearsed before demo day.
- Replica lag: async replication means an AZ-loss failover can lose seconds
  of game state — acceptable for a course game, mitigated by 24-h S3 dumps.
