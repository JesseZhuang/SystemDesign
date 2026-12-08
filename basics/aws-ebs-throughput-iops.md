AWS EBS: throughput vs IOPS (and EC2 limits)
=============================================

Elastic Block Store (EBS) volumes attach to EC2 over the network. Performance is not one number: **IOPS** and **throughput (bandwidth)** are separate limits, and the **instance** has its own cap on how much EBS traffic it can drive.

## IOPS vs throughput

| Term | What it measures | Typical use case |
| --- | --- | --- |
| **IOPS** | How many I/O operations per second the volume can complete | Many **small random** reads/writes (databases, metadata-heavy workloads) |
| **Throughput** | How many **MiB/s** (or MB/s) of data move per second | **Large sequential** reads/writes (scans, backups, analytics, streaming I/O) |

On current **SSD** volume types (e.g. **gp3**, **io2**), AWS documents IOPS for a standard **4 KiB** block size unless noted otherwise. A single large I/O still counts as one operation but moves more bytes—so you can hit the **throughput** ceiling before the **IOPS** ceiling (or the reverse) depending on I/O size and pattern.

**Rule of thumb:**  
`throughput (MiB/s) ≈ IOPS × I/O size (MiB)` for a simplified steady-state model. Example: 3,000 IOPS × 4 KiB ≈ ~12 MiB/s if every operation is 4 KiB; larger I/O sizes need fewer IOPS to saturate the same MiB/s cap.

## Volume-side limits (EBS)

Each volume type publishes **maximum IOPS** and **maximum throughput** (and often **baseline** vs **burst** for gp2/gp3). You provision or inherit these on the volume; they are enforced **per volume** (and sometimes per volume size).

Examples of how AWS separates the knobs (check current quotas in your region):

- **gp3**: Baseline **3,000 IOPS** and **125 MiB/s**; you can raise IOPS and throughput independently up to type/size caps (extra cost).
- **io2 / io2 Block Express**: High, provisioned **IOPS** (latency-sensitive DBs).
- **st1 / sc1**: **Throughput-oriented** HDD; IOPS scale with volume size; not for low-latency random I/O.

If the application asks for more IOPS or MiB/s than the volume allows, latency rises (queuing at the block layer) or throughput flatlines.

## Instance-side limits (EC2 ↔ EBS bandwidth)

Even a “fast” volume cannot go faster than the **EC2 instance** allows for EBS:

1. **EBS-optimized instances** expose a documented **maximum EBS bandwidth** (aggregate read and/or write, per instance type and size). See [Amazon EBS-optimized instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html) and the **EBS baseline/burst bandwidth** column in instance tables.
2. **Multiple volumes** on one instance **share** that instance EBS budget (unless using features that partition limits—verify in docs for your instance generation). Ten volumes each provisioned for high MiB/s can still stall if the **instance** cap is lower than the sum of demand.
3. **Non-EBS-optimized** or older behavior: EBS traffic can compete with other network traffic on the instance; effective EBS performance may be well below volume specs.

So the **effective** limit is roughly:

```text
achievable performance ≤ min(volume IOPS limit, volume throughput limit,
                           instance EBS bandwidth, network/enqueue behavior)
```

TiDB/K8s note: a pod on a node with heavy peer replication and EBS WAL I/O can be fine on paper (high gp3 IOPS) but still **throttle** if the **node’s instance type** has a low EBS bandwidth cap or many volumes contend on the same host.

## Random vs sequential (why both metrics exist)

- **Random small I/O** → often **IOPS-limited** first (databases, RocksDB/LMDB-style writes).
- **Sequential large I/O** → often **throughput-limited** first (compaction, backup, `dd`, large scans).

Measuring only one metric (e.g. “we have 10k IOPS”) misses the case where **MiB/s** is the bottleneck for your actual I/O size.

## Sizing checklist

1. **Workload**: random vs sequential; typical read/write size; read/write ratio; queue depth.
2. **Volume**: type, size, provisioned IOPS and throughput (gp3/io2).
3. **Instance**: EBS-optimized or not; **max EBS bandwidth** for that instance size; how many volumes share the host.
4. **Multiple attachments**: RAID0 striping can spread load across volumes but still bounded by **instance** EBS limits (and often by application parallelism).
5. **Validate**: `fio` or DB metrics (latency p99, disk await, %util) under production-like I/O size—not only synthetic 4 KiB or only sequential bandwidth.

## References

- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EBS-optimized instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html)
- [Monitor the bandwidth on Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-io-stats.html)