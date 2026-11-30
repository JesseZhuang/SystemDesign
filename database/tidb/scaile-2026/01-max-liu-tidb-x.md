# Max Liu: TiDB X and agent-scale instance counts

Speaker: Max Liu, PingCAP co-founder and CEO. Stream time 23:46–53:57. Part of [SCaiLE 2026](README.md).

## Scale, year over year

- **Last year:** 1 PB in production, millions of QPS and TPS, 3 million tables in one cluster, add index at 1 million rows/s.
- **This year:** 10 PB in one cluster and add index at 5.5 million rows/s. Most dimensions grew 5–10x, and a backup of any size takes seconds (on TiDB X).
- **Against unnamed cloud databases:** one caps at about 256 TB, another at tens of thousands of tables, and TiDB adds indexes at least 10x faster.

## Instance count as a new dimension

- TiDB Cloud Starter went from tens of thousands of instances to more than 3 million in six months; over 99% were created by agents.
- **"XYZ pattern":** users × projects per user × agents per project. Example: Manus builds a website from one prompt, backed by its own TiDB database. Agents also fork a database to test something and then destroy it.
- Most instances are tiny, live tens of minutes, and fewer than 5% are busy at once. Sizing each one is pointless, so cost has to fall 100–1,000x without giving up transactions, durability or isolation.

## TiDB X

- **Compute separated from storage:** you pay only for busy instances, about 10x cheaper.
- **Compute separated from compute:** heavy tasks run in their own dynamically scheduled resource pools, so online transactions keep flat latency and you don't over-provision for peaks. The heavy tasks are compaction, GC, import and export, index builds, and large joins and aggregations.
- **One busy customer cluster after moving to TiDB X:** P95 latency down more than 50%, P99 down more than 65%, P999 down more than 73%. Scale-in and scale-out got 5–10x faster.
- **Another production cluster (200 TB, 8 billion rows):** add index finished in 19 minutes, and backups took seconds.
- **Adoption:** TiDB X is 14% of TiDB Cloud revenue, expected to reach 30% by year end, and is now the default for new TiDB Cloud clusters.

## Announcements

- **TiDB Cloud Zero:** an agent asks for an instance with no email or phone signup and gets it in about a second. Thousands can be created the same way.
- **File system for agents:** each file system's metadata lives in a Starter instance and its data blocks in S3. Users set a quota instead of sizing a disk. Git-like branches and merges let sub-agents share data. It already serves more than 1 million file systems.
- **Classic TiDB to TiDB X:** migration tooling is targeted for "next October" (October 2027), with a rolling upgrade, no downtime and no source code changes.
- **Open source:** the TiDB X core will be open sourced at the end of 2026, about two months after the talk.
- **One engine** for OLTP, analytics, vector search, full-text search and agent memory, which PingCAP calls a "unified data layer."

## What it means for a large self-managed fleet

- The instance-count story is aimed at cloud and agent platforms. For a few large clusters, the useful bars are 10 PB per cluster and 5.5 million rows/s for add index.
- Background work hurting tail latency is the problem compute-compute separation solves. Until TiDB X reaches self-managed, classic TiDB's levers remain resource control, tuning compaction and backups, and scheduling heavy jobs off-peak.
- Questions for PingCAP once the core is open source:
  - What storage does self-managed TiDB X need?
  - How does it deploy on Kubernetes?
  - Does the rolling upgrade keep existing TiCDC changefeeds and BR backups working?
