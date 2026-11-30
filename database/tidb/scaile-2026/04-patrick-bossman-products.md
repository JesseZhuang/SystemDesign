# Patrick Bossman: deployment options and the agentic data platform

Speaker: Patrick Bossman, PingCAP (product launch keynote). Stream time 93:26–116:52. Part of [SCaiLE 2026](README.md).

## Why load is rising everywhere

- **Mobile raised the bar once:** 24/7 availability and more activity per user.
- **Agents raise it again:** one request ("plan a vacation in France vs Spain") can hit 100 databases.
- **The claim:** load on existing systems will rise too, and a single-node database for a legacy app is a growing risk.

## Ways to run TiDB

One engine and one SQL dialect, deployed six ways:

| Option | What it is |
|---|---|
| Self-managed | On-prem or your own cloud; currently 8.5, with a TiDB X upgrade path in 2027 |
| Starter | Serverless; copy-on-write branches, so forks cost storage only for changed data; backs agent memory |
| Essential | Multi-tenant managed; under 10 TB and 100,000 resource units; public preview |
| Premium | Single-tenant managed, higher limits, more configurable; GA at the end of November 2026 |
| BYOC | Data plane in your own cloud account, managed by PingCAP |
| Postgres-compatible Starter | Announced at the event; free, size-limited evaluation instances, not production-ready |

## TiCDC new architecture (self-managed)

- **The old ceiling:** classic TiCDC topped out around 800 MB/s.
- **Throughput:** in the new architecture it scales with the number of TiCDC nodes.
- **Large tables:** one large table can be split across nodes, so several nodes catch up to a MySQL target in parallel.
- **DDL:** can run in parallel.

## BYOC in practice

- **Accounts:** you create a separate cloud account, give PingCAP network access (private link) and permissions to create and destroy instances, and keep those permissions in place so it can scale.
- **What PingCAP runs:** backups and restores, scale-up, scale-out, scale-in, upgrades and patching.
- **What stays with you:** data, SQL traffic, logs and metrics stay in your account.
- **After setup:** it behaves like a fully managed service through the UI or API.

## Agentic data platform

- **Cloud file system:**
  - Creating a workspace loads metadata first and fills in files lazily, so a sandbox starts before a full git clone would finish.
  - A read-only base plus writable copy-on-write layers lets 10 sandboxes share one base at about a tenth of the storage.
  - Scoped tokens control who can read, write or see each directory.
  - Checkpoints let an agent restart from a known point instead of from scratch.
- **Agent memory** on Starter keeps long workflows from forgetting key facts, which wastes tokens and compute and gives wrong answers.
- **Workspace reuse:** detach a workspace, destroy the agent, attach a new sandbox later, and scale to zero in between.
- **Fork and pick:** run 10 or 100 concurrent trials on a shared base, keep the winner, and destroy the rest.
- **Load shape:** agent workloads spike hard, then sit idle for days or months, so scaling to zero matters more than peak sizing.

## What it means for a large self-managed fleet

- **TiCDC is the near-term win:** the new architecture's large-table splitting and node-scaled throughput target the exact limits behind slow initial catch-up and lag on hot tables.
- **BYOC is the managed option that keeps data in your own account:** relevant if running clusters stops being worth it but data residency rules out a shared service.
- **Agent features are cloud-only:** the file system, memory and Postgres-compatible instances live on TiDB Cloud and aren't part of self-managed TiDB.
