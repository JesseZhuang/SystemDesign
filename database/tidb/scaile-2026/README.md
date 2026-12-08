# PingCAP SCaiLE 2026: morning keynotes

Source: the [SCaiLE 2026 morning live stream](https://www.youtube.com/watch?v=DyJI2T7IwO8) transcript (Computer History Museum, Mountain View; fall 2026). The transcript is auto-generated captions, so these pages use corrected names (for example "Taddy Bakes" is TiDB X, "my circle" is MySQL, "Cloud" in the third talk is Plaud). Numbers are as the speakers said them; PingCAP's claims are not independently checked.

Theme: "infinite agents, infinite data, one infrastructure."

## Talks

The stream has four talks between the host's opening (20:04) and closing (117:03) remarks. Stream times are from the transcript.

| # | Talk | Speaker | Stream time |
|---|---|---|---|
| 1 | [TiDB X and agent-scale instance counts](01-max-liu-tidb-x.md) | Max Liu, PingCAP co-founder and CEO | 23:46–53:57 |
| 2 | [TiDB at Atlassian](02-atlassian.md) | Vinod Kumar, Atlassian | 54:10–71:26 |
| 3 | [Plaud: MySQL to TiDB and an agent platform](03-plaud.md) | Yizhao Xu, head of AI, Plaud | 71:46–93:13 |
| 4 | [Deployment options and the agentic data platform](04-patrick-bossman-products.md) | Patrick Bossman, PingCAP | 93:26–116:52 |

## Additional SCaiLE 2026 session

This separately recorded session is not part of the morning live stream above.

- [Pinterest runs TiDB at fleet scale](05-pinterest-tidb-fleet-scale.md) — transcript time 00:03–24:23.

The deep-dive sessions Max mentioned (Sunny Bains, chief architect, and the field CTO) are not in this recording.

## Main takeaways for a large self-managed fleet

- **Self-managed TiDB stays on 8.5 for now.** An upgrade path from classic TiDB to TiDB X is targeted for October 2027, as a rolling upgrade with no downtime and no application changes. The TiDB X core is to be open sourced at the end of 2026.
- **TiCDC's new architecture removes the classic ceiling** of about 800 MB/s. Throughput scales with TiCDC nodes, one large table can be split across nodes for faster catch-up, and DDL can run in parallel.
- **Compute-compute separation** is TiDB X's answer to background work (compaction, GC, import, index builds, backups) causing OLTP latency spikes. PingCAP showed one customer's P999 latency dropping 73% after moving to TiDB X.
- **Atlassian's operating rules** for 130+ clusters: resource-group quotas and query timeouts from day one, staged upgrade waves, key design that avoids write hotspots, and multi-day DDL kept in a separate operational lane.
- **Plaud's migration lessons repeat common TiDB mistakes:** a long GC lifetime left on after testing, downstream consumers that can't keep up with TiCDC, and TiDB-only DDL that MySQL downstreams can't apply. Compare [GC and a stalled changefeed](../../oncall/gc-caused-disk-full-eks-migration-changefeed-2026-11.md).
- **Agents change the load shape.** Over 99% of TiDB Cloud Starter's 3 million instances were created by agents. These workloads are many small, short-lived, spiky databases rather than a few large ones. That matters for cloud products more than for a fleet of large clusters, but agent callers can also multiply load on existing systems.
