# TiKV Regions: one sorted key space, cut into ranges

This note explains how TiKV Regions work and how TiDB maps tables and indexes onto them, using one small example table all the way through. Facts and defaults come from the v8.5.8 source: TiDB [`8b857ef`](https://github.com/pingcap/tidb/tree/8b857efa20363d50a8fa2ea7dd9809a85a61b115), TiKV [`a1fdd6a`](https://github.com/tikv/tikv/tree/a1fdd6a59bb9c8a282c15677e1894501a52425cf), and PD [`4ecadf2`](https://github.com/tikv/pd/tree/4ecadf2f59e4fa04fe0e611c6d7808e8b1806ce7). The byte examples were computed with a script that copies TiDB's codec, not worked out by hand.

## 1. The mental model

Think of the entire TiKV cluster as **one giant sorted map** from byte strings to byte strings. Keys are compared byte by byte, the way `memcmp` does. Every table, index and metadata entry in a TiDB cluster lives somewhere in this single key space.

That one space is cut into contiguous, non-overlapping ranges called **Regions**. Each Region owns a half-open range `[start_key, end_key)`. An empty `start_key` means "from the very beginning", and an empty `end_key` means "to the very end". Together, the Regions cover the whole space with no gaps and no overlaps.

```text
 ""                                                                          ""
  |---- Region 2 ----|---- Region 7 ----|---- Region 12 ----|---- Region 3 ---|
  ""            t_100_            t_100_r_5000000       t_101_
       meta and         users indexes and        users rows 5M+      everything
       older tables     rows below 5,000,000     (and so on)         after
```

Three more facts complete the picture:

- **Replication is per Region.** Each Region has 3 copies (PD's `max-replicas` defaults to 3). The copies are called *peers*, and they live on different TiKV stores and form one Raft group. One peer is the **leader**; reads and writes for that range go through it.
- **PD holds the map.** The Placement Driver knows each Region's ID, its key range, its peers, its leader and its *epoch*, a version stamp covered in section 5. PD also decides when to move peers and leaders.
- **Each TiKV store holds many Regions.** A store is one TiKV process with one RocksDB instance. That RocksDB holds the data for every peer on that store, all in one sorted keyspace.

A useful analogy is a printed encyclopedia. The alphabet is the key space, each volume (A–Be, Bf–Cz, ...) is a Region, and the publisher keeps three copies of every volume in three different libraries. When a volume gets too thick, it is split into two thinner volumes, and the shelf index (PD) is updated.

## 2. From a SQL row to a key

TiDB, the SQL layer, turns rows and index entries into keys in this space. Here is the example table used through the rest of the note:

```sql
CREATE TABLE users (
  id   BIGINT PRIMARY KEY CLUSTERED,
  name VARCHAR(32),
  KEY idx_name (name)
);
-- Suppose TiDB assigns table ID 100, and idx_name gets index ID 1.
INSERT INTO users VALUES (1, 'alice'), (2, 'bob');
```

TiDB writes these keys (from `pkg/tablecodec/tablecodec.go`):

| Entry | Logical key | Value |
| --- | --- | --- |
| Row `id=1` | `t{100}_r{1}` | encoded row: `name='alice'` |
| Row `id=2` | `t{100}_r{2}` | encoded row: `name='bob'` |
| Index entry for `'alice'` | `t{100}_i{1}{'alice'}{1}` | (small value, no row data) |
| Index entry for `'bob'` | `t{100}_i{1}{'bob'}{2}` | (small value, no row data) |
| Schema metadata | `m...` | table and DB definitions |

`idx_name` is not unique, so the handle (`id`) is appended to the index key itself; otherwise two users named `'alice'` would collide. A unique index stores the handle in the value instead. With a non-clustered primary key, the row key uses a hidden `_tidb_rowid` and the primary key becomes another index (see [clustered-pk.md](../clustered-pk.md)).

### The actual bytes

Row `id=1` becomes this 19-byte key:

```text
74 | 80 00 00 00 00 00 00 64 | 5f 72 | 80 00 00 00 00 00 00 01
't'    table ID 100              '_r'    handle 1
```

Integers are written by `codec.EncodeInt`: flip the sign bit, then write 8 bytes big-endian. Flipping the sign bit is what makes byte order match numeric order for signed numbers:

| Handle | Encoded 8 bytes | Why |
| --- | --- | --- |
| -1 | `7f ff ff ff ff ff ff ff` | negative numbers start with `0x7f` or lower |
| 0 | `80 00 00 00 00 00 00 00` | |
| 1 | `80 00 00 00 00 00 00 01` | |
| 2 | `80 00 00 00 00 00 00 02` | |

Without the flip, -1 (`ff ff ...`) would sort after every positive number.

The index entry for `'alice'` (handle 1) is 38 bytes:

```text
74 | 80..00 64 | 5f 69 | 80..00 01 | 01 | 61 6c 69 63 65 00 00 00 fc | 03 | 80..00 01
't'  table 100   '_i'    index 1    flag   "alice" padded to 8, marker  flag  handle 1
                                   bytes                               int
```

Each indexed value starts with a one-byte type flag (`0x01` for bytes, `0x03` for int). The string itself uses the *memcomparable* bytes encoding, `codec.EncodeBytes`:

- Cut the string into 8-byte groups and pad the last group with zeros.
- After each group, write a marker byte equal to `0xFF - (number of padding bytes)`.

For `"alice"`, that is 5 bytes plus 3 bytes of padding, so the marker is `0xFF - 3 = 0xFC`. For `"bob"`, it is `62 6f 62 00 00 00 00 00 fa`. This keeps strings sorted correctly, even when one string is a prefix of another, and it makes each encoded value self-delimiting, so the next column's bytes can follow safely.

### What the sort order gives you

Sorting a mix of keys with the real encoding gives this order:

```text
mDB:100 ...                 <- metadata ('m' = 0x6d sorts before 't' = 0x74)
t{100}_i{1}{'alice'}{1}     <- users indexes ('_i' = 5f 69)
t{100}_i{1}{'bob'}{2}
t{100}_r{-1}                <- users rows ('_r' = 5f 72), ordered by handle
t{100}_r{0}
t{100}_r{1}
t{100}_r{2}
t{101}_r{1}                 <- next table
```

That order explains most of TiDB's physical layout:

1. **A table is one contiguous range**, `[t{100}, t{101})`. A table scan is one range scan, and dropping a table deletes one range.
2. **Within a table, all index entries come before all rows.** Each index is its own contiguous sub-range, sorted by indexed value. All rows form another sub-range, sorted by primary key (or `_tidb_rowid`).
3. **A row and its index entries are usually far apart.** They often sit in different Regions on different stores. This is why a secondary-index lookup is a two-step read: read the index range to collect handles, then read the row keys.

### One more encoding layer: what PD and RocksDB see

The key above is what TiDB builds. Two more transformations happen before it reaches disk:

| Layer | Form of row `id=1` | Where |
| --- | --- | --- |
| TiDB key | `74 80 00 00 00 00 00 00 64 5f 72 80 00 00 00 00 00 00 01` (19 bytes) | `tablecodec` |
| Region boundary key (PD, TiKV region metadata) | `74 80 00 00 00 00 00 00 ff 64 5f 72 80 00 00 00 00 ff 00 00 01 00 00 00 00 00 fa` (27 bytes) | client-go `EncodeRegionKey` and TiKV `Key::from_raw`, which run the whole key through `EncodeBytes` again |
| RocksDB key | `'z'` + the 27 bytes + `~commit_ts` (8 bytes, descending) | TiKV `keys::DATA_PREFIX` and `Key::append_ts` |

The second `EncodeBytes` pass exists so that TiKV can append an 8-byte timestamp to every key for MVCC without breaking the sort order. The timestamp is stored bit-inverted, so for a single key the newest version sorts first. The `z` prefix separates user data from TiKV's local metadata, which uses keys that start with `0x01`.

In practice, you can ignore these layers until you look at a raw Region boundary in `pd-ctl` or a TiKV log and see the extra `ff` bytes. TiDB's tools decode them for you (section 7).

## 3. Walk-through: from an empty cluster to many Regions

Here is how Regions appear for the `users` table over time.

**Step 1 — bootstrap.** A brand-new cluster has one Region, `["", "")`, covering everything.

**Step 2 — CREATE TABLE.** TiDB's `split-table` option defaults to `true`. When it is on, `CREATE TABLE` asks TiKV to split at the table prefix `t{100}` (`ddl.SplitRecordRegion`). Then `orders` (ID 101) is created, so there is also a split at `t{101}`:

```text
before:  [""  ................................................ "")
after:   ["" ... t{100})  [t{100} ... t{101})  [t{101} ... "")
          everything else    users                orders and beyond
```

Every new table starts in its own Region, so traffic to `users` doesn't share a Raft group with older tables.

**Step 3 — the table grows.** Suppose you load 10 million users, at about 200 bytes per row. That is about 2 GiB of rows plus the `idx_name` entries. Every 10 seconds (`split-region-check-tick-interval`), the leader checks whether its Region has grown too large. In v8.5:

- The target size is 256 MiB (`region-split-size`), and a check triggers a split once the Region passes 384 MiB (`region-max-size`, 1.5× the split size).
- The key-count limits work the same way: 2.56 million keys to split into, and 3.84 million keys to trigger a split (10,000 keys per MiB of split size).

When a Region is too large, TiKV finds split keys that make roughly 256 MiB pieces and proposes the split through Raft, so all three peers split at the same log position. Split keys always fall on user-key boundaries, never in the middle of one key's MVCC versions. After loading, `SHOW TABLE users REGIONS` might look like this (illustrative):

```text
REGION_ID  START_KEY                        END_KEY                          LEADER_STORE_ID  APPROXIMATE_SIZE(MB)
21         t_100_                           t_100_i_1_016d617279000000fb     4                250
48         t_100_i_1_016d617279000000fb     t_100_r                          1                240
33         t_100_r                          t_100_r_1250000                  2                255
57         t_100_r_1250000                  t_100_r_2500000                  4                255
...
90         t_100_r_8750000                  t_101_                           3                251
```

How to read the key labels:

- `t_100_` is the table prefix, the boundary created by `CREATE TABLE`.
- `t_100_i_1_016d61...` is a boundary inside `idx_name`, at name `'mary'`. TiDB shows the encoded index value as hex because it can't always decode it.
- `t_100_r_1250000` is a row boundary at `id = 1250000`. Int handles are decoded for display (`regionKeyDecoder` in `pkg/executor/split.go`).

**Step 4 — the default split size depends on version.** Before v8.3, the default `region-split-size` was 96 MiB, so the same table would have been cut into about 2.7 times as many Regions. A cluster that upgrades from v8.1 to v8.5 picks up 256 MiB unless `region-split-size` is set explicitly. Its existing ~96 MiB Regions stay as they are, because they're above the 54 MiB merge threshold; they just grow larger before the next split.

## 4. Walk-through: how a query finds its Region

```mermaid
sequenceDiagram
  participant T as TiDB (region cache)
  participant P as PD
  participant L as TiKV leader (store 4)
  T->>T: encode key t{100}_r{1300000}
  T->>T: look up cache by start key
  alt cache miss
    T->>P: GetRegion(encoded key)
    P-->>T: Region 57 [t_100_r_1250000, t_100_r_2500000), epoch, leader on store 4
  end
  T->>L: Get(key) with region_id=57 and epoch
  L->>L: key inside range? epoch current? am I leader?
  L-->>T: value (or a region error)
```

**Point read.** `SELECT * FROM users WHERE id = 1300000`:

1. TiDB builds the key `t{100}_r{1300000}`.
2. TiDB looks up the key in its *region cache*, a sorted map from start key to Region. It finds the Region whose range contains the key, here Region 57.
3. On a cache miss, TiDB asks PD and caches the answer.
4. TiDB sends the request to the leader, tagged with the Region ID and epoch.
5. TiKV checks the range, the epoch and its leadership before reading.

**Range scan.** `SELECT COUNT(*) FROM users WHERE id BETWEEN 1000000 AND 3000000` covers `[t{100}_r{1000000}, t{100}_r{3000001})`. That range overlaps Regions 33, 57 and the next one, so TiDB sends three coprocessor tasks, one per Region, in parallel and merges the results. More Regions in a range means more parallelism and more RPCs.

**Index lookup.** `SELECT * FROM users WHERE name = 'alice'` takes two steps:

1. Scan the index range for `'alice'` (inside Region 21) to collect handles, here `id=1`.
2. Read row key `t{100}_r{1}` (inside Region 33).

A covering index skips step 2.

**When the cache is stale.** TiKV returns a *region error* instead of data, and the client fixes its cache and retries:

| Error | Meaning | Client reaction |
| --- | --- | --- |
| `NotLeader` | Leadership moved; usually includes the new leader | retry on the new leader |
| `EpochNotMatch` | The Region was split, merged or reconfigured; includes the current Region(s) | replace cache entries, re-route |
| `KeyNotInRegion` | The key falls outside this Region's range | reload from PD |
| `RegionNotFound` | This store no longer has the Region (moved or merged away) | reload from PD |
| `ServerIsBusy` | The store is overloaded | back off, possibly try a replica |

Applications usually don't see these errors; client-go absorbs them with backoff. They show up as extra latency and in the TiDB "KV Backoff" metrics.

## 5. Region lifecycle

### Epoch: the version stamp

Every Region carries `RegionEpoch { conf_ver, version }` (kvproto `metapb.proto`):

- `version` increases when the **range** changes, through a split or merge.
- `conf_ver` increases when the **peer set** changes, by adding or removing a replica.

Comparing epochs is how TiKV and PD detect stale information. If a request or heartbeat carries an older epoch, it's rejected. That stops a lagging client, or an old peer that was partitioned away, from acting on a range that no longer exists.

### Split

There are three ways a Region gets split:

| Trigger | When (v8.5 defaults) | Example |
| --- | --- | --- |
| Size or key count | larger than 384 MiB or 3.84M keys, checked every 10 s | the bulk load above |
| Load (hot Region) | sustained read QPS or bytes over thresholds: 3,000 QPS or 30 MiB/s for Regions under 4 GiB | one hot range of `users` gets hammered |
| Manual or DDL | `CREATE TABLE` (table prefix), `SPLIT TABLE`, `PRE_SPLIT_REGIONS` | pre-split before a big import |

After a split, the **right** half keeps the original Region ID, and the left half gets a new ID (`right_derive_when_split = true`). Both halves start with the same peers and leader as the original. PD then rebalances them separately.

### Merge

PD merges a Region into an **adjacent** neighbor when both are small: under 54 MiB (`max-merge-region-size`) and under 540,000 keys (`max-merge-region-keys`, 54 × 10,000). This happens after large deletes, TTL expiry, or `DROP TABLE` once GC removes the data. Only neighbors can merge, because the result must still be one contiguous range.

`enable-cross-table-merge` defaults to `true`, so two tiny tables next to each other can end up in one Region. The per-table split from `CREATE TABLE` gives each table a fresh start, but it isn't permanent.

### Move and leader transfer

These change **where** a Region lives, not **what range** it covers:

- **Add or remove a peer.** PD has a new peer catch up from a snapshot, then removes an old one, so `conf_ver` increases. This is how stores are drained and rebalanced.
- **Transfer the leader.** This moves the read/write entry point to another existing peer and is cheap. PD uses it to spread load and to drain a store before a restart.

## 6. What this means in practice

**Sequential keys create a hotspot.** With `AUTO_INCREMENT` ids, every new row has the largest key so far, so every insert goes to the *last* Region of the table. That Region has one leader on one store, so a cluster of 30 TiKV nodes can write new rows at the speed of one. Splitting doesn't help much: the right half becomes the new hot Region. The fixes all spread new keys across the range:

- `AUTO_RANDOM` ([auto-random.md](../auto-random.md)).
- `SHARD_ROW_ID_BITS` with `PRE_SPLIT_REGIONS` for tables that use a hidden row ID.
- An application-level hash prefix in the primary key.

The same applies to indexes: an index on `created_at` is a hotspot at the tail of that index's range, even if the rows themselves are spread out.

**Neighbors in key order are neighbors on disk.** Scans over a primary-key range are efficient because the rows are physically contiguous. Choose a clustered primary key that matches your most common range queries, for example `(tenant_id, created_at)`, so one tenant's recent data sits in a few Regions.

**Region count is a cost.** Every Region has a Raft group, heartbeats to PD, and an entry in every TiDB's region cache. Millions of tiny Regions burden PD and TiKV even when idle. This is one reason v8.3 raised the default split size from 96 MiB to 256 MiB. The trade-off is that larger Regions mean larger snapshots when a peer moves, and coarser units for spreading load.

**A Region boundary is just a key.** Regions don't know about tables. A boundary can fall in the middle of a table, between two indexes, or (after a cross-table merge) somewhere inside a Region holding several small tables. Only the table prefix split at `CREATE TABLE` is table-aware, and only at the moment it happens.

## 7. Tools to see it yourself

```sql
-- Regions holding the rows and indexes of a table (or one index)
SHOW TABLE users REGIONS;
SHOW TABLE users INDEX idx_name REGIONS;

-- Decode a raw key (hex of the TiDB key, without the extra EncodeBytes layer)
SELECT TIDB_DECODE_KEY('7480000000000000645F728000000000000001');
-- -> {"id":1,"table_id":"100"}  when table 100 exists with clustered PK `id`
-- -> {"_tidb_rowid":1,"table_id":"100"}  when TiDB can't resolve the table

-- Pre-split before a bulk load: 16 Regions evenly across id 0..10,000,000
SPLIT TABLE users BETWEEN (0) AND (10000000) REGIONS 16;

-- Cluster-wide Region metadata. This can be expensive on huge clusters, so filter by table.
SELECT region_id, start_key, end_key, approximate_size
FROM information_schema.tikv_region_status
WHERE db_name = 'test' AND table_name = 'users';
```

From `pd-ctl`, `region <id>` shows one Region's range, epoch, peers and leader. Commands like `region topwrite` and `region topread` list the hottest Regions. Boundaries in PD are stored in the encoded form (section 2), so a raw key copied from TiDB won't match until it is run through `EncodeBytes`.

## 8. Self-check

1. Why does table 100's `idx_name` range sort before its row range? (`'_i'` is `5f 69`, `'_r'` is `5f 72`.)
2. A user inserts handles -5 through 5. In what order are they stored? (By numeric value, thanks to the sign-bit flip.)
3. After `SPLIT TABLE` at `id = 5000000` on Region 33, which half keeps ID 33? (The right half, `[t_100_r_5000000, ...)`.)
4. You `DROP TABLE orders` and wait for GC. What happens to its Regions? (The data is deleted by range, the now-empty Regions are under 54 MiB, and PD merges them into neighbors.)
5. Why doesn't adding TiKV nodes fix an `AUTO_INCREMENT` insert hotspot? (All new keys still land in one Region with one leader.)

## Source map

All links are pinned to the v8.5.8 revisions named at the top.

- **TiDB key format.** [`pkg/tablecodec/tablecodec.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/tablecodec/tablecodec.go): the `t`, `_r`, `_i` and `m` prefixes, `EncodeRowKeyWithHandle`, `GenIndexKey`.
- **Integer and bytes encoding.** [`pkg/util/codec/number.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/util/codec/number.go) has `EncodeInt` with the sign-bit flip. [`pkg/util/codec/bytes.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/util/codec/bytes.go) has `EncodeBytes`, the 8-byte groups plus a marker.
- **Table split at CREATE TABLE.** [`pkg/ddl/split_region.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/ddl/split_region.go) (`SplitRecordRegion`). The `split-table` default is in [`pkg/config/config.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/config/config.go).
- **Region key display.** [`pkg/executor/split.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/executor/split.go) has `regionKeyDecoder`, which produces the `t_100_r_...` labels.
- **`TIDB_DECODE_KEY` output.** [`pkg/planner/core/expression_codec_fn.go`](https://github.com/pingcap/tidb/blob/8b857efa20363d50a8fa2ea7dd9809a85a61b115/pkg/planner/core/expression_codec_fn.go).
- **Split size and key thresholds.** [`components/raftstore/src/coprocessor/config.rs`](https://github.com/tikv/tikv/blob/a1fdd6a59bb9c8a282c15677e1894501a52425cf/components/raftstore/src/coprocessor/config.rs): 256 MiB, max = `split / 2 * 3`, 10,000 keys per MiB.
- **Split check interval and right-derive.** [`components/raftstore/src/store/config.rs`](https://github.com/tikv/tikv/blob/a1fdd6a59bb9c8a282c15677e1894501a52425cf/components/raftstore/src/store/config.rs): `split_region_check_tick_interval` and `right_derive_when_split`.
- **Load-based split thresholds.** [`components/raftstore/src/store/worker/split_config.rs`](https://github.com/tikv/tikv/blob/a1fdd6a59bb9c8a282c15677e1894501a52425cf/components/raftstore/src/store/worker/split_config.rs).
- **Data prefix and MVCC timestamp suffix.** [`components/keys/src/lib.rs`](https://github.com/tikv/tikv/blob/a1fdd6a59bb9c8a282c15677e1894501a52425cf/components/keys/src/lib.rs) has the `z` data prefix. [`components/txn_types/src/types.rs`](https://github.com/tikv/tikv/blob/a1fdd6a59bb9c8a282c15677e1894501a52425cf/components/txn_types/src/types.rs) has `Key::from_raw` and `append_ts`.
- **Merge thresholds, cross-table merge, replica count.** [`pkg/schedule/config/config.go`](https://github.com/tikv/pd/blob/4ecadf2f59e4fa04fe0e611c6d7808e8b1806ce7/pkg/schedule/config/config.go): 54 MiB, keys = size × 10,000, `enable-cross-table-merge = true`, `max-replicas = 3`.
- **Region metadata and errors.** kvproto [`metapb.proto`](https://github.com/pingcap/kvproto/blob/master/proto/metapb.proto) (`Region`, `RegionEpoch`) and [`errorpb.proto`](https://github.com/pingcap/kvproto/blob/master/proto/errorpb.proto) (`NotLeader`, `EpochNotMatch`, ...).
- **Region key encoding in the client.** client-go `internal/locate/pd_codec.go` (`CodecPDClient.GetRegion` encodes the key before asking PD).

Further reading in the PingCAP docs: [TiDB Computing](https://docs.pingcap.com/tidb/stable/tidb-computing) (the key-value mapping), [TiDB Storage](https://docs.pingcap.com/tidb/stable/tidb-storage) (Regions and Raft), and [Troubleshoot Hotspot Issues](https://docs.pingcap.com/tidb/stable/troubleshoot-hot-spot-issues).
