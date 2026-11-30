# Plaud: MySQL to TiDB, and an agent platform on TiDB

Speaker: Yizhao Xu, head of AI, Plaud (maker of a note-taking recorder for offline conversations). Stream time 71:46–93:13. Part of [SCaiLE 2026](README.md).

## Why Plaud left MySQL

- **Setup:** four regions (US, Japan, APAC, Europe) where data must stay in-region, and no downtime is acceptable.
- **Size and sharding:** more than 300 million rows. MySQL slowed above about 5–10 million rows per table, so they sharded by hand.
- **Schema changes:** consumer AI products change tables constantly, and every MySQL schema change hurt.
- **Write load:** users edit transcripts and summaries, which created write pressure.
- **Result:** they migrated from early 2026 to about October, starting with small regions and low-traffic services. Now there is no sharding, DDL is online, and stress tests reached 10x the old MySQL setup.

## Migration lessons

- **TiDB-only DDL broke the downstream:** TiCDC replicated DDL that the MySQL downstream couldn't apply. They caught it in testing.
- **GC left long:** they set a long GC lifetime for testing and forgot to reset it in production, so the database kept growing.
- **Downstream couldn't keep up with TiCDC:** a reindex finished in 5 minutes on TiDB, but the downstream vector index took 20 minutes to absorb the change stream. Size downstream consumers for TiDB's write rate, not the old database's.
- **Multi-region IDs:** IDs collided across regions until they switched to Snowflake IDs.

## Agent platform design

- **Writes go through one service:** producers write to a Redis stream (cache, transport and durable outbox). A single stateless write service, scaled as replicas with each message going to one replica, writes to TiDB. They call this an ownership choice, not a capacity limit.
- **Data layout:** TiDB is the system of record in each of the four regions, plus a small global database for the skill catalog. TiCDC feeds the retrieval index and the lakehouse.
- **Every agent step is a row:** user, workspace, step, content and cost. Sessions can then resume after LLM, sandbox or client failures, and billing follows the steps. One conversation can produce thousands of steps.
- **Multi-tenancy by workspace:** every row carries a workspace and a member, and workspace keys are unique across regions, so a whole workspace can move between regions.
- **Search:** vectors live in a retrieval index built from TiDB change data; TiDB full-text search covers chat history. TiDB stays the source of truth.
- **Billing exactly once:** every AI call becomes a usage event with a stable global ID. Delivery is at least once, so writes use `INSERT IGNORE` and a retried event can't be charged twice. Kafka carries the events.

## Schema velocity was the real win

- The agent schema grew from 9 to 49 tables in three months, with 5–16 migration commits a week.
- **Rules that keep it safe:**
  - DDL only adds things.
  - Code tolerates a new column before its DDL runs.
  - Migrations use no TiDB-only syntax, because TiCDC replays them downstream.
  - JSON fields get promoted to real columns later when search needs them.

## What Plaud wants from TiDB next

- Tenants as a first-class unit, so a workspace can move easily.
- Better noisy-neighbor control, and analytics on TiDB.
- More downstream tools that read TiDB change data well.
- Schema as code: one reviewed change rolled across dozens of clusters, with preflight checks and rollback.

## What it means for a large self-managed fleet

- **Familiar mistakes:** the GC and downstream-lag lessons are the same ones behind [disk growth from a stalled changefeed](../../oncall/gc-caused-disk-full-eks-migration-changefeed-2026-11.md). Check GC lifetime and changefeed sinks before every cutover.
- **Portable patterns:** additive-only DDL, globally unique IDs, and `INSERT IGNORE` with a stable ID for retried writes work for any TiDB client that retries.
