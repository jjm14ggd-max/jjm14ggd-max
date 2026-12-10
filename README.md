### minidata

**Database reliability & performance engineering** — Oracle · PostgreSQL · MySQL · AWS · Kubernetes

I make database incidents shorter. Most of the work is the unglamorous part: measure the
failure instead of quoting someone else's number, keep the raw evidence, and write the
runbook before the alert ever fires.

---

## What I build

| Project | What it is | Verified on real systems | CI |
|---|---|---|---|
| **[db-doctor](https://github.com/jjm14ggd-max/db-doctor)** | Read-only diagnostic CLI for PostgreSQL and MySQL: lock chains, long transactions, index hygiene, bloat, cache hit ratio, sequential-scan hotspots. Six checks, plain `SELECT`s, zero runtime dependencies, terminal / Markdown / JSON / self-contained HTML output, exit codes made for CI gates. | PostgreSQL **16.2** and MySQL **8.0.43**; 144 tests (122 unit + 12 + 10 integration), every exported statement executed against the live server. The MySQL run found four documented-8.0 behaviours that 8.0.43 does not have — all fixed in v0.1.1. | [![ci](https://github.com/jjm14ggd-max/db-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/jjm14ggd-max/db-doctor/actions/workflows/ci.yml) |
| **[ha-failover-lab](https://github.com/jjm14ggd-max/ha-failover-lab)** | A failover harness, not a diagram: two-node PostgreSQL streaming replication under load, primary killed with `SIGQUIT` mid-transaction, standby promoted, then the time to the first acknowledged commit and the exact set of lost commits are computed from each worker's ack ledger. Plus RDS Multi-AZ Terraform for the managed comparison. | **23 runs** across five scenarios. RTO p50 **150–245 ms** (promote is 80% of it), async lost **171 of 287,759** acknowledged commits (0.06%), sync lost **0 of 66,547** — at 1/6 to 1/9 of the throughput on a 20 ms link. One run exposed a **5.1 s promote tail** on `wal_retrieve_retry_interval`, kept as raw evidence. | — |
| **[k8s-db-monitoring-lab](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab)** | CloudNativePG 3-node HA declared as code (required anti-affinity, split WAL volume, standby backups), 10 DBA alerts with a runbook each, a 27-panel Grafana dashboard, and a validator that fails CI when the alert rules and the dashboard stop agreeing on a metric name. | Manifest, alert and dashboard contract checked on every push: 10 alerts (3 critical), 27 panels. Cluster bring-up is documented but was **not** executed in the sandbox — the README says so. | [![validate](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab/actions/workflows/validate.yml/badge.svg)](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab/actions/workflows/validate.yml) |

## Writing

**[미니데이터 — DB & AI Engineering Notes](https://jjm14ggd-max.github.io/)** · 12 posts on the failures behind the tools above:

- [db-doctor: a read-only health check you can run during an incident](https://jjm14ggd-max.github.io/posts/2026-12-11-db-doctor-cli/)
- [PostgreSQL failover RTO, measured 23 times](https://jjm14ggd-max.github.io/posts/2026-12-11-pg-failover-rto/)
- [CloudNativePG on Kubernetes: what to declare and what to watch](https://jjm14ggd-max.github.io/posts/2026-12-11-k8s-cnpg-monitoring/)
- [InnoDB gap locks and the deadlock that only happens at 3 a.m.](https://jjm14ggd-max.github.io/posts/2026-12-11-innodb-gap-lock-deadlock/)

## How I work

1. **Measure, then quote.** A number I did not produce on a system I can point at is a
   rumour. Every figure in the repositories above has a run directory, a CSV and a log
   behind it — and where something was not executed (the kind cluster, the Terraform
   `apply`), the README says that too.
2. **Leave the evidence.** Raw logs, per-run folders, the script that turns them into the
   summary, and the chart generated from that CSV. If a claim cannot be re-derived from
   the repository, it is not a result yet.
3. **An alert without a runbook is decoration.** Every alert ships with what to look at
   first, what to change, and the condition that closes the page — otherwise it is noise
   that teaches people to ignore the next one.

## Stack

`PostgreSQL` `Oracle` `MySQL` `InnoDB` `WAL & replication` `RTO/RPO measurement`
`AWS (RDS · Aurora · DMS)` `Kubernetes` `CloudNativePG` `Prometheus` `Grafana` `Alertmanager`
`Terraform` `Python` `Bash` `SQL tuning` `AWR` `pgvector`

---

<sub>Repositories here are personal engineering work under the pen name **minidata**.</sub>
