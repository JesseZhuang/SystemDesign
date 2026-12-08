# Pinterest runs TiDB at fleet scale

Source: user-provided auto-caption transcript of a SCaiLE 2026 session, 00:03–24:23. Figures are as stated in the talk and have not been independently verified.

For engineers studying large TiDB deployments, this note distills the session's fleet operations, migration, recovery, and analytics design.

## Fleet operations

At the time of the talk, the fleet had about 40 clusters, 1,000 tables, 3.6 PB of data, and 10,000 TiDB and TiKV instances. Workloads differed by cluster, while the operating team could not grow with the fleet. The four operating pillars were **capacity, change, recoverability, and observability**. TiDB Operator provides declarative target state; management can be standardized while sizing remains workload-specific.

## Migrate through a repeatable workflow

The migration moves clusters from Teletraan to EKS, adopts TiDB Operator, and uses shared compute deployment infrastructure. The repeatable sequence is:

1. Plan for the move from local NVMe to EBS, which changes cost and can add latency spikes.
2. Back up and restore; for large clusters each step took 6–8 hours.
3. Use TiCDC to scan and catch up changes; an initial scan could start 8–24 hours behind.
4. Compare source and target dumps with offline validation workflows.
5. Ramp dual reads and writes, switch the source of truth, soak for weeks, then decommission the old cluster.

More than 20 migrations had completed and about a dozen were in progress. The largest clusters, approaching 1,000 instances, were left until the process matured. (03:17–08:43)

## Make recovery operational

Daily snapshots and PITR logs need monitoring, a defined retention window, and cleanup to control S3 cost. Practice restores with current runbooks before an incident. Alert early without creating alert fatigue; AI can help analyze signals, but operators still need actionable alerts and working playbooks. (08:44–10:42)

## Build analytics from backups and change streams

TiSpark read TiKV directly, requiring dedicated read-only capacity to protect OLTP. Region pressure could fail Spark tasks and the application. The backup converter reads TiKV snapshots from S3, keeping analytical scans off the live cluster.

```mermaid
flowchart LR
  Snapshot["TiKV snapshot and metadata in S3"] --> Spark["Airflow scheduled Spark job"]
  Spark --> Decode["Region and SST tasks with Rust decoder"]
  Decode --> Base["Iceberg baseline in Parquet"]
  TiDB["TiDB changes after snapshot time"] --> TiCDC --> Kafka
  Kafka --> Flink["Flink incremental merge"]
  Base --> Flink
  Flink --> Lake["Updated Iceberg tables"]
```

The Spark driver reads schema, key-range, and SST metadata. Executors process regions and SSTs in parallel; a Rust decoder reuses TiKV native libraries to decode rows into the SQL schema. Spark writes Iceberg in Parquet. The talk reports about 7× faster conversion with 7× parallelism at similar vCPU-hours, including a dataset of hundreds of terabytes, billions of rows, and millions of files. (14:27–19:03)

For freshness, TiCDC starts from the snapshot timestamp and publishes inserts, updates, and deletes to Kafka; Flink merges them into the Iceberg baseline. Most tables were reported at 5–10 minutes of delay, with larger tables trading freshness against cost. The fleet had 600+ changefeeds and exceeded 1 million rows/s and 10 GB/s. The newer TiCDC architecture splits high-throughput work across nodes for more scalable, predictable catch-up; it also supports cluster migrations. (19:04–23:12)

## System design lessons

- **Standardize operations, tailor capacity.** Automate desired state and migration checks without treating every workload as identical.
- **Use snapshots as a baseline and CDC for freshness.** This keeps analytical reads away from OLTP while limiting staleness.
- **Partition work along the data layout.** Region and SST tasks scale backup conversion with added Spark resources.
- **Make recovery and cutover provable.** Validate independently, shift traffic in stages, practice restores, and soak before removing the old cluster.
