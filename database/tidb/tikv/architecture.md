# TiKV architecture from source

This note follows TiKV [`v9.0.0-beta.2`](https://github.com/tikv/tikv/tree/2c38416a1ff57dc9eddaf627d862d4295e3a5347), commit [`2c38416`](https://github.com/tikv/tikv/commit/2c38416a1ff57dc9eddaf627d862d4295e3a5347). Source links below are pinned to that revision.

## Runtime and data path

TiKV exposes a KV gRPC service. The storage layer handles snapshot reads and schedules transactional writes. A write is routed to the Region's Raft peer; committed entries are applied to the local KV engine on every replica.

```mermaid
flowchart LR
  client[TiDB / KV client]

  subgraph storeA[TiKV Store A]
    rpc[KV gRPC service]
    storage[Storage API]
    read[MVCC snapshot read]
    txn[Transaction scheduler]
    adapter[RaftKv or RaftKv2 adapter]
    router[RaftStore router]
    leader[Region R leader peer]
    raftA[Local Raft engine / Raft log]
    applyA[Apply FSM]
    kvA[Local KV engine / RocksDB]

    rpc --> storage
    storage --> read --> kvA
    storage --> txn --> adapter --> router --> leader
    leader --> raftA
    leader --> applyA --> kvA
  end

  subgraph replicas[Other TiKV Stores: Region R replicas]
    peerB[Region R peer on Store B]
    applyB[Apply FSM] --> kvB[Local KV engine]
    raftB[Local Raft engine / Raft log]
    peerC[Region R peer on Store C]
    applyC[Apply FSM] --> kvC[Local KV engine]
    raftC[Local Raft engine / Raft log]
    peerB --> applyB
    peerB --> raftB
    peerC --> applyC
    peerC --> raftC
  end

  leader <-->|Raft replication| peerB
  leader <-->|Raft replication| peerC
```

Each Region is a key range replicated as a Raft group. A Store hosts many Region peers. Raft replication keeps the replicas' logs in agreement; each peer applies committed commands to its Store's KV engine. Reads use the storage snapshot/MVCC path and do not follow the write proposal path shown here.

## Transaction write path

This is the path for a per-Region `Prewrite` command. TiDB later sends `Commit` through the same RPC, scheduling, Raft, and apply layers. A transaction touching multiple Regions repeats the Region command path for each Region.

```mermaid
sequenceDiagram
  participant C as TiDB
  participant S as KV gRPC service
  participant T as Storage / txn scheduler
  participant M as MVCC command
  participant E as RaftKv or RaftKv2
  participant L as Region leader peer
  participant Q as Raft quorum
  participant A as Leader Apply FSM
  participant K as Leader Local KV engine

  C->>S: Prewrite(region, mutations)
  S->>T: kv_prewrite
  T->>M: Schedule command, read snapshot, and process mutations
  M-->>T: Locks and MVCC write modifications
  T->>E: async_write
  E->>L: Raft command (classic) or SimpleWrite message (v2)
  L->>Q: Propose and replicate log entry
  Q-->>L: Entry committed
  L->>A: Apply committed entry locally
  A->>K: Apply mutations to local KV data
  A-->>E: Applied result
  E-->>T: Write event / callback
  T-->>S: Prewrite result
  S-->>C: Prewrite response
  Note over C,S: A later Commit uses the same path.
  Note over Q,K: Each replica applies committed entries to its own KV engine.
```

The engine choice is configurable. `tikv-server` starts either the classic `RaftKv` server or `RaftKv2`; the storage configuration defaults to `RaftKv`. The two adapters differ in how they route writes into RaftStore, while sharing the transaction and Region replication model.

## PD control plane

PD manages Region placement and balancing. TiKV reports Region state and traffic through heartbeats. PD can return scheduling instructions; TiKV converts them into Region admin requests, which RaftStore processes through the Region peer.

```mermaid
flowchart LR
  pd[PD cluster]

  subgraph tikv[TiKV Store]
    peer[Region peer]
    reporter[PD reporter]
    router[RaftStore router]
    admin[Region admin command]
    peer -->|Region state and traffic stats| reporter
    reporter -->|Region heartbeat| pd
    pd -->|change peer / transfer leader / split| reporter
    reporter --> router --> admin --> peer
  end

  peer <-->|Raft consensus for replicated changes| replicas[Other Region peers]
  replicas --> stores[Their local KV engines]
```

PD's heartbeats carry Region metadata and statistics; PD's response can request peer changes, leader transfers, or splits. TiKV proposes the corresponding Region operation, and the Region's Raft group replicates state-changing commands.

## Source map

- [TiKV software stack: PD, Store, Region, and Raft replicas](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/README.md#L65-L74)
- [Server engine selection](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/cmd/tikv-server/src/main.rs#L247-L253), [engine variants](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/storage/config.rs#L69-L75), and [RaftKv default](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/storage/config.rs#L124-L130)
- [KV service handlers](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/server/service/kv.rs#L343-L374); [storage scheduler entry point](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/storage/mod.rs#L1914-L1991)
- [Prewrite MVCC snapshot processing and write result](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/storage/txn/commands/prewrite.rs#L543-L561) and [transaction scheduler calls `async_write`](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/storage/txn/scheduler.rs#L1880-L1884)
- Write adapters: [classic RaftKv sends a RaftStore command](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/server/raftkv/mod.rs#L578-L637); [RaftKv2 sends `SimpleWrite`](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/src/server/raftkv2/mod.rs#L320-L364)
- [Classic RaftStore peer proposal](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore/src/store/fsm/peer.rs#L6332-L6432); [committed-entry apply](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore/src/store/fsm/apply.rs#L1081-L1088) and [atomic KV/apply-state persistence](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore/src/store/fsm/apply.rs#L1139-L1146)
- [RaftKv2 peer command staging](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore-v2/src/operation/command/write/mod.rs#L37-L98), [proposal](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore-v2/src/operation/command/write/mod.rs#L122-L138), and [apply worker](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore-v2/src/fsm/apply.rs#L144-L162)
- [PD Region heartbeat reporting](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore-v2/src/worker/pd/region.rs#L105-L195) and [heartbeat instructions mapped to admin requests](https://github.com/tikv/tikv/blob/2c38416a1ff57dc9eddaf627d862d4295e3a5347/components/raftstore-v2/src/worker/pd/region.rs#L218-L307)
