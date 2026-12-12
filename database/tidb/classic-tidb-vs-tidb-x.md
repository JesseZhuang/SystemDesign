# Classic TiDB vs. TiDB X: what a hot tenant can still affect

TiDB X (the newer cloud kernel, sometimes called NextGen) changes where data lives and where background work runs. It reduces several sources of interference, but it doesn't make a hot key, a shared SQL node, or a shared connection pool disappear.

## What changed in the kernel

- **Durable storage.** Classic TiKV keeps Raft-replicated data on each store's local disks. TiDB X uses shared object storage such as S3 as its authoritative persistent store. Serving nodes cache data locally, but local disks are not just a cache: the RF engine persists Raft logs locally before uploading WAL chunks asynchronously.
- **Storage engine.** Classic TiKV's RocksDB KV engine is shared by many Regions on a store. Compaction, I/O, and shared engine metadata or mutexes can become points of contention. TiDB X's *LSM forest* gives each Region an independent LSM tree; that reduces engine-level coupling, not all contention between Regions on the same compute.
- **Background work.** Classic compaction runs alongside foreground traffic on TiKV; DDL and backup also draw on resources along their execution paths. TiDB X's *compute-compute separation* offloads work such as compaction, DDL/index builds, and backup to elastic background compute.
- **Scaling and backup.** Rebalancing classic TiKV moves Region data, and a classic BR snapshot backup reads data from TiKV and writes backup files. X can load data from shared storage on demand; its backup path uses object-store metadata and incremental Raft logs. PingCAP [reported](scaile-2026/01-max-liu-tidb-x.md) 5–10× faster scaling for one customer and backups completing in seconds. Those are reported results, not promises about cold-cache latency or restore time.
- **Analytics and indexes.** Classic TiFlash maintains columnar replicas as Raft learners. In X, columnar serving can use shared object storage. TiCI (TiDB Column Index) is the index architecture to look up for columnar, full-text, and vector indexing; check the target build and tier for each capability. The [public TiCI protocol](https://github.com/pingcap/kvproto/tree/master/proto/tici) is not a feature matrix.

## Cloud tiers and SQL Resource Control

Classic is the baseline for self-managed TiDB 8.5 and Cloud Dedicated. PingCAP's [TiDB X architecture guide](https://github.com/pingcap/docs/blob/4f08916e417aee1f62f9e52cb77cdd81d1b942ef/tidb-cloud/tidb-x-architecture.md) lists X for Starter, Essential, and Premium. Check the kernel of an existing instance; the architecture guide does not establish a June 30, 2026 creation-date cutoff for Essential. Public TiKV v9 is also not a reliable proxy for the X kernel.

- **Self-managed / Dedicated:** [SQL Resource Control](https://github.com/pingcap/docs/blob/4f08916e417aee1f62f9e52cb77cdd81d1b942ef/tidb-resource-control-ru-groups.md) uses resource groups and RU quotas for TiDB flow control and priority scheduling in TiKV and supported TiFlash paths. An RU budget is not a reservation of cores, connections, or disk bandwidth.
- **Starter / Essential:** The resource-group guide explicitly excludes both. Platform multi-tenancy and cloud RU metering do not give you a configurable SQL quota per application tenant.
- **Premium:** Background compute isolation handles foreground-versus-maintenance interference. It is not a substitute for throttling one foreground tenant, and does not by itself establish whether an instance exposes `CREATE RESOURCE GROUP`. Verify SQL feature support for the deployed offering.

## Example: one tenant floods the orders table

Tenant A runs a large report and updates its newest orders; tenant B's small point reads get slower. Pick the lever based on what they share:

1. **Key range:** On classic TiDB, a table per tenant (including separate databases), tenant-specific LIST/RANGE partitions, or a clustered key such as `(tenant_id, order_id)` can separate tenant data logically. A database name alone doesn't reserve Regions or stores. Inspect row **and index** ranges with `SHOW TABLE ... REGIONS`; a shared secondary index can still be hot. If A's inserts pile up at one tail, [AUTO_RANDOM](auto-random.md) for eligible clustered keys or `SHARD_ROW_ID_BITS` for hidden row IDs can spread inserts. Neither fixes repeated writes to one existing row.
2. **Storage and admission:** On classic, use a per-tenant SQL account bound to a resource group with a non-burstable `RU_PER_SEC` budget. If A still needs separate storage capacity, [placement policies](https://github.com/pingcap/docs/blob/4f08916e417aee1f62f9e52cb77cdd81d1b942ef/placement-rules-in-sql.md) can constrain its table or partition replicas to eligible labeled stores where you control labels and placement. Verify placement and capacity; a policy alone doesn't create dedicated nodes or isolate TiDB.
3. **Compute or instance:** On X, separate Region trees help with engine-level interference, but both tenants can still share foreground SQL and serving capacity. Use separate SQL compute or virtual clusters/keyspaces where exposed by the product; a keyspace is a namespace, not a resource reservation. If the requirement is separate instance capacity, consider separate Premium instances and verify the isolation boundary.

## Why TiDB can be busy when the hot Region is in TiKV

- **Waiting:** Slow storage RPCs keep statements in flight longer, occupying application pool slots and TiDB goroutines or executor concurrency. Waiting goroutines need not burn a CPU core.
- **Processing:** If the plan returns many rows from coprocessors, TiDB may buffer and process them for joins, sorts, or final aggregation. Memory pressure and GC on a shared SQL node can affect other tenants; a slow point read isn't automatically memory-heavy.
- **Contention and retries:** Conflicting writes can cause pessimistic lock waits or statement retries. Commit can also encounter conflicts or RPC retries. This adds latency and some retry work, but does not mean every conflict retries an entire two-phase commit.
- **Routing churn:** A split can invalidate cached boundaries (`EpochNotMatch`); a leader move typically produces `NotLeader`. Client-go can often update routing from the response; PD lookups can rise if cache entries must be reloaded. Heat alone doesn't imply a PD refresh storm.

Start with A and B's SQL plans and latency breakdown: storage wait and lock/backoff, TiDB CPU/memory, and Region errors. For B's point reads, also check whether they share the hot Region or only the same TiKV store or TiDB node. Each points to a different fix. See [TiKV Regions](tikv/regions.md) and [lock and execution timeouts](lock-wait-and-execution-timeouts.md).
