# TiDB PITR ID Map

## What it maps

A PITR ID map pairs upstream database, table, and partition IDs with the downstream IDs assigned during restore. Log records still refer to upstream IDs, so BR uses the map to rewrite DDL and metadata keys for the restored cluster. For example, if source table `orders` has ID `120` and the restored table has ID `845`, replay needs the mapping `120 → 845`.

## Why a regular snapshot restore is not enough

A plain `br restore full` restores data, but does not by itself register the PITR mapping needed by a later log-only `br restore point` (`--start-ts` without `--full-backup-storage`). In BR v8.5.8, that restore loads the map saved by an earlier PITR; if it finds none and no full-backup storage was supplied, it fails with `no base id map found from saved id or last restored PiTR`. The same guard is present in the v9.0.0 beta source.

So the limitation is specifically about starting log replay without either a saved map or the matching full-backup metadata from which BR can build one. Use the coordinated `br restore point` flow with the right full backup and log backup; do not assume that a separately completed snapshot restore is enough to seed arbitrary log replay.

BR persists the mapping before replay and reuses it across retries or split restore tasks. Depending on the target and checkpoint configuration, it is stored in external storage or in `mysql.tidb_pitr_id_map`. This keeps later DDL aligned with the restored object IDs; for example, a rename in the log stream must continue to refer to the same table after a retry.

## Versions

As of 2026-11-20, the latest formal stable 8.5 release is TiDB/BR v8.5.8. The 8.5 branch also has a newer date-stamped build, `v8.5.8-20261117-b2df425`. I found no stable v9.0.0 release; the latest v9 tag is `v9.0.0-beta.2.pre`.

The behavior is the same in the latest dated 8.5.8 source and the v9 beta source: log-only restore requires a saved base ID map when no full-backup storage is provided. BR docs also describe a separate feature, available from v8.5.5 and v9.0.0, that lets an ongoing log backup record a concurrent snapshot restore under documented conditions. That does not make an unrelated standalone restore a valid base for log replay.

## Sources

- [BR v8.5.8 release](https://github.com/pingcap/tidb/releases/tag/v8.5.8) and [TiDB tags](https://github.com/pingcap/tidb/tags)
- [ID-map lookup and missing-map error in the latest dated 8.5.8 source](https://github.com/pingcap/tidb/blob/v8.5.8-20261117-b2df425/br/pkg/restore/log_client/client.go#L1033-L1084)
- [Same check in v9.0.0-beta.2.pre](https://github.com/pingcap/tidb/blob/f52d19273b447c08061632fde70e288f24b324ba/br/pkg/restore/log_client/client.go#L975-L1025)
- [Mapping fields and persistence](https://github.com/pingcap/tidb/blob/v8.5.8-20261117-b2df425/br/pkg/stream/table_mapping.go#L784-L841) · [save/load locations](https://github.com/pingcap/tidb/blob/v8.5.8-20261117-b2df425/br/pkg/restore/log_client/id_map.go#L59-L105)
- [Official PITR manual: concurrent snapshot restore and log backup](https://docs.pingcap.com/tidb/v8.5/br-pitr-manual#compatibility-between-ongoing-log-backup-and-snapshot-restore)
- [Pinterest BR checkpoint rationale for reusing the map after DDL replay](https://sourcegraph.pinadmin.com/github.com/pinternal/tidb@542b7a90d3064ec766f1319ce2b9484e381190cd/-/blob/sql/br/pkg/checkpoint/log_restore.go%3FL162-185)
