# Atlassian: TiDB as a trusted data platform

Speaker: Vinod Kumar, Atlassian. Stream time 54:10–71:26. Part of [SCaiLE 2026](README.md).

## Why Atlassian moved

- **Postgres limits:** writes were bounded by a single write replica, and tens of thousands of tenant databases were packed on one cluster, which was expensive to run and gave a large blast radius. They also needed HTAP.
- **No storage standard:** microservice teams picked their own storage and rebuilt backups, encryption and data residency each time ("wild west").
- **The fix was an internal platform,** the Trusted Data Platform (TDP). Product teams own schemas, queries and SLOs; the platform owns operations: GitOps, observability, backups, PITR, encryption and data residency.

## Selection criteria TiDB met

- Self-hosted on standard Kubernetes in both AWS and GCP.
- Horizontal scaling on Raft-based storage, with no manual sharding.
- More than 10,000 schemas on one shared cluster.
- Zero-downtime online DDL.
- HTAP through TiFlash.

## Tenancy models

- **Shared tables** keyed by tenant ID.
- **Database per tenant** for Forge SQL: tens of thousands of databases per cluster with separate credentials.
- **Service-owned schemas** without tenant IDs.
- **Dedicated clusters** for the largest tenants, with customer-managed keys.
- **Guardrails on every shared tier:** per-tenant resource group quotas, runaway query limits, and a central control plane that manages placement and lifecycle.

## Three workloads

- **Forge SQL:** every third-party app installation gets its own TiDB database in its region. One app upgrade runs schema migrations on thousands of databases at once, with per-app quotas and resource groups against noisy neighbors.
- **Assets (CMDB):**
  - Postgres hit its limit at about 10 million objects per tenant.
  - On TiDB, 30 million objects and 300 million relationships were tested, then validated up to 100 million objects and 1 billion relationships, about 3x current peak demand.
  - The move needed tenant scoping on every query, optimizer tuning with PingCAP, and a zero-downtime migration with verified rollback.
  - TiFlash replicas on the same cluster replaced lagging ETL pipelines.
- **Key-value store (from DynamoDB, used by 200+ services):**
  1. Create the new partitions in TiDB.
  2. Run asynchronous backfills of the history.
  3. Keep the two stores in sync both ways with TiCDC.
  4. Run shadow reads comparing results and checksums.
  5. Cut over in cohorts, with an instant rollback switch.

## Lessons they called out

- **Key design:** sequential string keys create write hotspots.
- **Separate lane for long DDL:** multi-day physical DDL on huge tables must run in a dedicated operational lane.
- **Shared-cluster limits:** 50,000+ databases in one cluster strain TiDB's metadata memory, schema cache and statistics collection, and DDL across tens of thousands of schemas becomes a fleet-wide orchestration problem.
- **Guardrails from day one:** dense multi-tenancy needs resource group quotas and query timeouts from the start.
- **Upgrades:** upgrading 130+ clusters needs staged waves, or one version line, to avoid regional downtime.

## Fleet today

- **Clusters:** more than 130 production TiDB clusters on 17 Kubernetes clusters in 13 regions on AWS and GCP, including sovereign clouds.
- **Traffic:** about 70 billion reads and writes a month, with reads up nearly 5x in a year.
- **Adoption:** 16 internal services, up from 1 in a year.
- **Densest shared cluster:** more than 50,000 databases and 250,000 tables on 1,600+ pods.
- **Operations:** hourly snapshots plus continuous PITR, and encryption at rest and in transit. Scale-outs, rebalancing and staged upgrades all go through GitOps, and TiCDC feeds event-driven services.

## What it means for a large self-managed fleet

- **A close peer:** self-hosted on Kubernetes at a similar cluster count, so its playbook is a useful benchmark for upgrade waves, GitOps and backups.
- **Migration playbook:** the KV migration steps (backfill, two-way TiCDC, shadow reads, cohort cutover) match the shape of a dual-read migration behind a data-access layer.
- **Timeouts:** runaway query limits and query timeouts from day one are the same theme as [SDS client deadlines](../../sds/sds-client-deadlines.md).
