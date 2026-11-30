I’d break TiKV into **8 core learning modules**, rather than trying to learn every Rust crate separately.

**Start with the storage/MVCC layer, trace one read and one transaction end to end, and only then go deep into Raft.** Starting inside `raftstore` makes it easy to get lost in scheduling and state machines before understanding what they are replicating.

## 1. The eight modules

The order below is a **learning order**, not the order in which a request executes.

| # | Learning module | What you should understand | Main source locations |
|---|---|---|---|
| **1** | **Storage interfaces and local engines** | What is a snapshot? A write batch? Which interface represents replicated storage versus local RocksDB access? | [`src/storage/kv/`](https://github.com/tikv/tikv/tree/master/src/storage/kv), [`components/engine_traits/`](https://github.com/tikv/tikv/tree/master/components/engine_traits), [`components/engine_rocks/`](https://github.com/tikv/tikv/tree/master/components/engine_rocks) |
| **2** | **MVCC and data representation** | How versions, locks, and write records represent a transaction; how a timestamp selects a visible value | [`src/storage/mvcc/`](https://github.com/tikv/tikv/tree/master/src/storage/mvcc), [`src/storage/txn/store.rs`](https://github.com/tikv/tikv/blob/master/src/storage/txn/store.rs) |
| **3** | **Transactions and scheduling** | Prewrite, commit, rollback, conflict detection, latches, and pessimistic locking | [`src/storage/txn/`](https://github.com/tikv/tikv/tree/master/src/storage/txn), especially [`scheduler.rs`](https://github.com/tikv/tikv/blob/master/src/storage/txn/scheduler.rs) |
| **4** | **RPC and replicated-engine bridge** | How a client request reaches storage, and how storage operations become Region-addressed Raft commands | [`src/server/service/kv.rs`](https://github.com/tikv/tikv/blob/master/src/server/service/kv.rs), [`src/storage/mod.rs`](https://github.com/tikv/tikv/blob/master/src/storage/mod.rs), [`src/server/raftkv/`](https://github.com/tikv/tikv/tree/master/src/server/raftkv) |
| **5** | **Raftstore: replication and apply** | Region peers, proposals, Raft Ready handling, log persistence, committed-entry application, and callbacks | [`components/raftstore/src/store/`](https://github.com/tikv/tikv/tree/master/components/raftstore/src/store) |
| **6** | **Region lifecycle and cluster control** | Splitting, merging, replica changes, snapshots, PD interaction, and moving data between stores | [`components/raftstore/`](https://github.com/tikv/tikv/tree/master/components/raftstore), [`components/pd_client/`](https://github.com/tikv/tikv/tree/master/components/pd_client) |
| **7** | **Coprocessor and query execution** | How TiDB pushes scans, filters, and aggregation into TiKV; how execution consumes snapshots | [`src/coprocessor/`](https://github.com/tikv/tikv/tree/master/src/coprocessor), [`components/tidb_query_executors/`](https://github.com/tikv/tikv/tree/master/components/tidb_query_executors) |
| **8** | **GC and background storage maintenance** | Why old versions can be deleted, safe points, compaction, and background work that affects space and latency | [`src/server/gc_worker/`](https://github.com/tikv/tikv/tree/master/src/server/gc_worker), plus engine/raftstore maintenance code |

**Do not study classic raftstore and `raftstore-v2` simultaneously.** Learn one coherent implementation first—classic is the path we have been discussing—then compare the tablet-based implementation.

## 2. Where to start: one key, two versions

Your first exercise should be small enough to understand without a cluster.

Assume:

- Transaction A writes `k = v1`, with `start_ts = 10`, `commit_ts = 20`.
- Transaction B writes `k = v2`, with `start_ts = 30`, `commit_ts = 40`.

Work out what the storage contains after each **prewrite** and **commit**, then answer:

| Read timestamp | Expected result |
|---|---|
| `15` | No committed value |
| `25` | `v1` |
| `45` | `v2` |

Assume both transactions have completed, no other writes, and no GC.

Read the MVCC implementation and nearby tests until you can explain:

1. What goes into the `default`, `write`, and `lock` column families?
2. Why does a committed write record need the transaction’s `start_ts`?
3. What changes when a value is stored as a **short value**?
4. What happens if a reader encounters an unresolved lock?

**Milestone:** You can draw the records on paper and explain a read without mentioning Raft.

That separation matters: **MVCC decides what data means; Raft decides how replicas agree on state changes.**

## 3. Then trace three concrete paths

Instead of reading directories exhaustively, follow these three paths.

### Path A: a transactional point read

```mermaid
flowchart LR
    A["kv_get RPC"] --> B["Storage"]
    B --> C["RaftKv snapshot request"]
    C --> D["Read-safety checks"]
    D --> E["Region snapshot"]
    E --> F["MVCC lookup"]
    F --> G["Visible value"]
```

Questions to answer:

- Why is a snapshot needed?
- When can a leader serve a local read?
- When does the read require raftstore handling?
- How does the read timestamp affect the returned version?

**Milestone:** Explain why an ordinary read does not require appending a new Raft log entry.

### Path B: prewrite followed by commit

```mermaid
flowchart LR
    A["Transaction RPC"] --> B["TxnScheduler"]
    B --> C["Acquire latches"]
    C --> D["Inspect MVCC snapshot"]
    D --> E["Construct mutations"]
    E --> F["RaftKv write"]
    F --> G["Raftstore"]
```

Start with ordinary optimistic two-phase commit. Leave async commit, 1PC, and pessimistic-lock optimizations for later.

Questions:

- What does prewrite validate?
- What does commit change?
- Why are **scheduler latches** different from **transaction locks**?
- Which part is coordinated by the client/TiDB, rather than by a single TiKV request?

**Milestone:** Explain a transaction conflict using both the command code and the resulting MVCC records.

### Path C: one write through replication and apply

Follow:

**RaftKv → router → Peer → proposal → Ready handling → persistence/apply → callback**

Questions:

- When is an entry proposed, committed, persisted locally, and applied?
- Which of those events are distinct?
- Which work runs in the peer FSM versus the apply FSM?
- When is the client allowed to receive a response?

**Milestone:** Explain why “written to Raft,” “committed,” and “visible in the KV engine” are not interchangeable.

## 4. A practical study sequence

| Pass | Focus | Stop when you can… |
|---|---|---|
| **1: Local correctness** | Modules 1–2 | Explain snapshots, write batches, and MVCC versions |
| **2: Request correctness** | Modules 3–4 | Trace a read, prewrite, and commit |
| **3: Distributed correctness** | Module 5 | Explain replication, persistence, apply, and recovery boundaries |
| **4: Cluster behavior** | Module 6 | Explain a Region split and replica movement |
| **5: Specialized execution** | Modules 7–8 | Explain query pushdown and safe version reclamation |

For each module, use the same routine:

1. Read the public types and interfaces.
2. Trace one happy path.
3. Read one relevant test.
4. Trace one failure case.
5. Draw a small diagram from memory.

You do **not** need to finish an entire module before following a call into the next one.

## 5. What to postpone

Until the core paths make sense, defer:

- `raftstore-v2` and tablet implementation details.
- Async commit and 1PC.
- Pessimistic-lock optimizations.
- CDC, resolved timestamps, backup, and restore.
- Resource control and detailed performance tuning.
- RocksDB implementation internals and the full Raft algorithm implementation.

Also distinguish the two engine boundaries early:

- **`src/storage/kv`**: the engine interface consumed by transaction/storage logic, implemented by adapters such as `RaftKv`.
- **`components/engine_traits`**: lower-level interfaces for local storage engines.

Confusing those two makes the code look much more tangled than it is.

**My recommendation: begin with “one key, two versions,” then trace `kv_get`, then prewrite/commit.** Those exercises give you the vocabulary and concrete state changes needed to understand almost everything below them.

The repository’s [overview](https://github.com/tikv/tikv/blob/master/doc/maintenance-guides/repo-overview.md) and [storage guide](https://github.com/tikv/tikv/blob/master/doc/maintenance-guides/src/storage.md) are useful navigation companions. The links above use `master`; for actual study, stay on one release tag or commit so the paths remain consistent.


**Not exactly: you should not equate “TiKV v9” with “TiDB X.”** They refer to different things:

- **TiKV v9** is a version line in the public TiKV repository.
- **TiDB X** is PingCAP’s newer cloud architecture, with shared object storage and redesigned storage/background-processing components.

I found **no official statement that public TiKV v9 is the storage implementation of TiDB X**. Also, my earlier discussion of `raftstore-v2` should not be read as establishing that connection.

## 1. Public TiKV v9 versus v8.5.8

“Version 9” needs qualification: the public release I verified is **`v9.0.0-beta.1`**, while the current `master` package version is **`9.0.0-beta.2`**.

| Aspect | TiKV **v8.5.8** | Public TiKV **v9** |
|---|---|---|
| Release status | Patch release in the **8.5 LTS** series | Verified release is **9.0.0-beta.1**; `master` identifies as **9.0.0-beta.2** |
| Release date | **August 27, 2026** | **March 31, 2025** for beta.1 |
| How to interpret it | Maintained, production-oriented release baseline | Beta/development version line—not proof of a newer supported production release |
| Architecture | Classic TiKV architecture: transactional KV, MVCC, Regions, Raft, local storage engines | Still the public TiKV codebase; the version number alone does not establish a TiDB X architecture |
| Fix coverage | Has a specific, documented patch-fix set | Must check the exact tag/commit and backports; do not assume “9 includes all 8.5.8 fixes” |
| Best learning use | Good baseline when studying an **8.5.8 deployment** | Useful for following development, provided you pin a commit and distinguish experimental paths |

**Important:** the v9 beta release is **older than v8.5.8**, despite its higher major number. Version numbers across development and maintenance branches are not a chronological ordering.

Sources: [TiKV v9 beta release](https://github.com/tikv/tikv/releases/tag/v9.0.0-beta.1), [current package version](https://raw.githubusercontent.com/tikv/tikv/master/Cargo.toml), [8.5.8 release notes](https://docs.pingcap.com/tidb/stable/release-8.5.8/).

### What v8.5.8 specifically changes

Its TiKV release notes primarily list **fixes**, including:

- MVCC consistency during external SST ingestion concurrent with writes.
- Raft connection retry behavior.
- Leader transfer blocked by cache warmup.
- Unnecessary flow control during transient RocksDB compaction spikes.
- Coprocessor crashes for certain `LIKE` expressions.
- CPU overhead and write-workload regressions.

That is a maintenance patch, **not an architectural switch to TiDB X**. [Release notes](https://docs.pingcap.com/tidb/stable/release-8.5.8/)

## 2. Classic TiKV versus TiDB X: the architectural comparison

This is the more substantial difference:

| Dimension | Classic TiKV, as used in the 8.5 architecture | TiDB X |
|---|---|---|
| Persistent data foundation | Data held on TiKV nodes’ local disks and replicated across peers | **Shared object storage** is the authoritative persistent-data layer |
| KV engine organization | Classic path shares a RocksDB KV engine across Regions on a store | Redesigned KV engine with an **independent LSM tree per Region**, described as an “LSM forest” |
| Scaling/data placement | Region movement commonly involves transferring data between stores | Serving nodes can load required data from shared storage on demand |
| Compaction | Runs on TiKV nodes alongside foreground traffic | Offloaded to elastic background compaction workers |
| Local disks | Store the local persistent replica | Still used for low-latency caching, log persistence, and staging—not eliminated |
| Raft/log storage | Classic Raft log storage path | Redesigned “RF engine,” with locally persisted logs uploaded asynchronously to object storage |

These are documented architecture differences, **not a verified source diff between public v9 and v8.5.8**. [TiDB X architecture](https://docs.pingcap.com/tidbcloud/tidb-x-architecture/)

### Don’t confuse `raftstore-v2` with TiDB X

Public **Partitioned Raft KV / `raftstore-v2`** uses Region-associated RocksDB tablets. That is **not sufficient to identify it with TiDB X’s shared-storage engine**. Public documentation still labels Partitioned Raft KV experimental. [Documentation](https://github.com/pingcap/docs/blob/master/partitioned-raft-kv.md)

## Where I recommend you start

For your module-by-module learning:

1. **Use the [`v8.5.8` source tag](https://github.com/tikv/tikv/tree/v8.5.8)** if that is the version you operate or want to understand.
2. Learn **MVCC → transaction scheduler → `RaftKv` → classic raftstore → RocksDB/Raft log storage**.
3. Compare public `master` afterward, module by module.
4. Study TiDB X as a **separate architectural track**, rather than assuming it is simply “TiKV 9.”

**Bottom line: learn v8.5.8 for a concrete, stable TiKV implementation; don’t choose public v9 merely because you want to learn TiDB X.**

**PingCAP publishes TiDB X kernel versions, but I could not find an official mapping to individual public TiDB, TiKV, PD, and TiFlash versions. And the assumption that all TiDB X source is already open needs correcting.**

## 1. What version information is public?

PingCAP publishes releases such as **`TiDB-X-CLOUD.202603.1`**:

- `202603` identifies a baseline branch created in March 2026.
- `.1` identifies its first patch release.

That is a **TiDB X kernel release identifier**, not a declaration that it consists of “TiDB v9 + TiKV v9 + PD v9.” The release notes describe changes and link selected implementation PRs, but do not provide a complete component-to-tag/commit manifest. [Official release notes](https://docs.pingcap.com/tidbcloud/tidb-x-cloud.202603.1/)

| Information | What I could verify publicly |
|---|---|
| TiDB X kernel release identifier | **Published** |
| Features, fixes, and selected source PRs | **Published** |
| Exact TiDB/TiKV/PD/TiFlash versions for each X release | **No authoritative mapping found** |
| Public source commits for the complete X storage stack | **No complete mapping found** |
| Reproducible source/build manifest for a deployed X release | **Not found** |

So **neither public TiKV `v9` nor `v8.5.8` can be identified as “the TiDB X TiKV version” from the version number alone.**

## 2. Is TiDB X already open source?

The clearest official statement I found is PingCAP’s **October 15, 2026** announcement:

> “plans to open source the core code of TiDB X” **“by the end of 2026.”**

As of **November 27, 2026**, I could not verify a completed release of that core from the official sources I checked. The announcement itself does **not** identify the repositories, release tags, or license. [PingCAP announcement](https://www.pingcap.com/press-release/tidb-scaile-2026-announcements/)

Two qualifications matter:

- **“Plans to open source” is not “already released.”**
- **“Core code” does not necessarily mean every TiDB Cloud service or operational component.**

Existing open-source TiDB/TiKV code can be reused by TiDB X without making the **entire redesigned storage implementation** publicly available.

## 3. What this means for your source-code study

The TiDB X architecture documentation describes new **RF and KV engines**, shared object storage, and offloaded background work. That documentation explains the design, but does not establish which public TiKV tag contains the implementation. [TiDB X architecture](https://docs.pingcap.com/tidbcloud/tidb-x-architecture/)

**I should therefore qualify my earlier diagrams:** they describe the public TiKV code paths discussed—not a verified TiDB X source architecture. In particular, public `raftstore-v2` should not be treated as synonymous with TiDB X.

For an exact answer from PingCAP, the useful question is:

> For TiDB X kernel release `<release>`, what are the component build versions, repository URLs, and commit SHAs for TiDB, TiKV, PD, and TiFlash? Where is the TiDB X RF/KV-engine source published, under what license, and which components are excluded?

**Bottom line:** there is a public TiDB X product/kernel version scheme and a stated core open-source plan, but I found no public evidence supporting a simple **“TiDB X = these specific open-source component versions”** mapping.
