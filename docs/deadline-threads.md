# Threads with a deadline: what Pod weights cannot express

!!! note
    Author: [TO FILL]<br>
    Date: [TO FILL]

!!! warning "Draft: not ready to publish"
    The bare-metal tables below hold placeholders (`{{...}}`), to be filled from runs on real hardware. The only numbers here come from an emulated machine and are labeled as such.

!!! warning "The emulated numbers are superseded"
    Code review found defects in the Gthulhu builds measured here, and the fixed code [was measured again](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/kits/fourth-round.md). The tables below still show the earlier runs. What changed, for p99 against EEVDF with weights: RocksDB without a policy is now better (−49% / −35%, was inconclusive). With a policy it is now worse than `SCHED_FIFO`. The two extra rules for threads of equal weight show no p99 gain. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 3 / 4 vCPUs, guest kernel 7.0.0-56-generic).*

A game server computes the next state of a match 64 times a second. If a tick is late, every player notices. In the same process, other threads save, compress and log, and nobody waits for those.

Kubernetes sees one container. Its CPU weight covers all threads alike, so it cannot say that four milliseconds matter now and the rest can wait. This post asks whether naming the threads that matter, with [Gthulhu](https://github.com/Gthulhu/Gthulhu), helps, and whether it helps more than what Linux already offers for single threads.

## Three programs with the same shape

| | Threads with a deadline | Threads without one | What is real |
|---|---|---|---|
| Game server | 2 tick loops at 64 Hz | helpers: half busy, half idle | nothing: a fixed sequence of CPU work |
| Software video encoder | 2 encoder threads | the same helpers | the x264 encoder |
| Key-value store | 2 readers and 1 writer | compaction | RocksDB and its compaction |

Next to each run two busy batch processes per CPU.

How well documented is the problem? Best for databases. The RocksDB project writes that "background activities like compaction can negatively affect latency of higher-priority tasks like request processing", and its own benchmark shows p99 about 93% lower after lowering the CPU priority of the compaction threads, though p50 got worse [[1]](#references). For game servers, a study of Minecraft-like services found cloud deployment to be a significant source of tick variability [[2]](#references). OBS warns its users that a game can starve the encoder [[3]](#references). **The helper threads in our game server and encoder are an assumption:** we found no published profile of them.

## The comparison that counts

Beating plain Pod weights is not enough, because Linux has tools for single threads:

- `nice 19` on the threads that can wait. Needs a change in the application, but no privilege. RocksDB has a call for it.
- `SCHED_FIFO` on the threads that cannot. Needs `CAP_SYS_NICE`.

We fixed the rule before measuring. "Better" means a median p99 at least 10% lower and at least 4 of 5 repetitions lower, in both test machines. "Worse" is the mirror image. Anything else is a tie or inconclusive.

## Bare-metal results

*Pending. These tables are filled only from runs on real hardware.*

| Game server, tick | p50 µs | p99 µs | p99.9 µs | Batch throughput, % |
|---|---:|---:|---:|---:|
| EEVDF, no batch | {{game.eevdf-solo.tick_p50_us}} | {{game.eevdf-solo.tick_p99_us}} | {{game.eevdf-solo.tick_p999_us}} | – |
| **EEVDF, Kubernetes weights** | {{game.eevdf-weighted.tick_p50_us}} | {{game.eevdf-weighted.tick_p99_us}} | {{game.eevdf-weighted.tick_p999_us}} | {{game.eevdf-weighted.batch_rel_pct}} |
| **EEVDF, helpers at `nice 19`** | {{game.eevdf-nice.tick_p50_us}} | {{game.eevdf-nice.tick_p99_us}} | {{game.eevdf-nice.tick_p999_us}} | {{game.eevdf-nice.batch_rel_pct}} |
| **EEVDF, critical threads `SCHED_FIFO`** | {{game.eevdf-fifo.tick_p50_us}} | {{game.eevdf-fifo.tick_p99_us}} | {{game.eevdf-fifo.tick_p999_us}} | {{game.eevdf-fifo.batch_rel_pct}} |
| Gthulhu, no policy | {{game.gthulhu-kernel.tick_p50_us}} | {{game.gthulhu-kernel.tick_p99_us}} | {{game.gthulhu-kernel.tick_p999_us}} | {{game.gthulhu-kernel.batch_rel_pct}} |
| **Gthulhu, critical threads boosted** | {{game.gthulhu-kernel-boost.tick_p50_us}} | {{game.gthulhu-kernel-boost.tick_p99_us}} | {{game.gthulhu-kernel-boost.tick_p999_us}} | {{game.gthulhu-kernel-boost.batch_rel_pct}} |

| Encoder, frame | p50 µs | p99 µs | p99.9 µs | Batch throughput, % |
|---|---:|---:|---:|---:|
| EEVDF, no batch | {{stream.eevdf-solo.frame_p50_us}} | {{stream.eevdf-solo.frame_p99_us}} | {{stream.eevdf-solo.frame_p999_us}} | – |
| **EEVDF, Kubernetes weights** | {{stream.eevdf-weighted.frame_p50_us}} | {{stream.eevdf-weighted.frame_p99_us}} | {{stream.eevdf-weighted.frame_p999_us}} | {{stream.eevdf-weighted.batch_rel_pct}} |
| **EEVDF, helpers at `nice 19`** | {{stream.eevdf-nice.frame_p50_us}} | {{stream.eevdf-nice.frame_p99_us}} | {{stream.eevdf-nice.frame_p999_us}} | {{stream.eevdf-nice.batch_rel_pct}} |
| **EEVDF, critical threads `SCHED_FIFO`** | {{stream.eevdf-fifo.frame_p50_us}} | {{stream.eevdf-fifo.frame_p99_us}} | {{stream.eevdf-fifo.frame_p999_us}} | {{stream.eevdf-fifo.batch_rel_pct}} |
| Gthulhu, no policy | {{stream.gthulhu-kernel.frame_p50_us}} | {{stream.gthulhu-kernel.frame_p99_us}} | {{stream.gthulhu-kernel.frame_p999_us}} | {{stream.gthulhu-kernel.batch_rel_pct}} |
| **Gthulhu, critical threads boosted** | {{stream.gthulhu-kernel-boost.frame_p50_us}} | {{stream.gthulhu-kernel-boost.frame_p99_us}} | {{stream.gthulhu-kernel-boost.frame_p999_us}} | {{stream.gthulhu-kernel-boost.batch_rel_pct}} |

| RocksDB, get | p50 µs | p99 µs | p99.9 µs | Batch throughput, % |
|---|---:|---:|---:|---:|
| EEVDF, no batch | {{kv.eevdf-solo.get_p50_us}} | {{kv.eevdf-solo.get_p99_us}} | {{kv.eevdf-solo.get_p999_us}} | – |
| **EEVDF, Kubernetes weights** | {{kv.eevdf-weighted.get_p50_us}} | {{kv.eevdf-weighted.get_p99_us}} | {{kv.eevdf-weighted.get_p999_us}} | {{kv.eevdf-weighted.batch_rel_pct}} |
| **EEVDF, helpers at `nice 19`** | {{kv.eevdf-nice.get_p50_us}} | {{kv.eevdf-nice.get_p99_us}} | {{kv.eevdf-nice.get_p999_us}} | {{kv.eevdf-nice.batch_rel_pct}} |
| **EEVDF, critical threads `SCHED_FIFO`** | {{kv.eevdf-fifo.get_p50_us}} | {{kv.eevdf-fifo.get_p99_us}} | {{kv.eevdf-fifo.get_p999_us}} | {{kv.eevdf-fifo.batch_rel_pct}} |
| Gthulhu, no policy | {{kv.gthulhu-kernel.get_p50_us}} | {{kv.gthulhu-kernel.get_p99_us}} | {{kv.gthulhu-kernel.get_p999_us}} | {{kv.gthulhu-kernel.batch_rel_pct}} |
| **Gthulhu, critical threads boosted** | {{kv.gthulhu-kernel-boost.get_p50_us}} | {{kv.gthulhu-kernel-boost.get_p99_us}} | {{kv.gthulhu-kernel-boost.get_p999_us}} | {{kv.gthulhu-kernel-boost.batch_rel_pct}} |

*Median of 5 repetitions, [min, max]. Throughput is relative to EEVDF with Kubernetes weights.*

[TO WRITE AFTER MEASUREMENT: p99 and p99.9 against the three bold EEVDF rows, and the price for helpers, compaction and batch jobs. Say so if ranges overlap or if Linux was better.]

## Emulated reference runs

!!! danger "Emulated numbers"
    **QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements**

QEMU 8.2.2 without KVM, one guest with 3 and one with 4 vCPUs, guest kernel 7.0.0-56-generic. Gthulhu `2dfd190` in kernel mode; the policy is priority 1 with a 5 ms slice. 5 repetitions of 60 s per row and guest, in shuffled order.

### First: CPU requests have to count

Our first runs used a Gthulhu that ignores `cpu.weight`, as the released version does. Its policy helped the threads with a deadline and hurt the rest. [Gthulhu/qumun#34](https://github.com/Gthulhu/qumun/pull/34) adds support for `cpu.weight` in kernel mode; it is not merged. We ran old and new builds in the same sessions. 3 vCPUs / 4 vCPUs; *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements:*

| | Without support | With support |
|---|---:|---:|
| Game server, no policy: late ticks | 76% / 100% | 0.3% / 9.5% |
| Game server, policy: helper work against EEVDF | −27% / −44% | +8% / +16% |
| Encoder, policy: helper work against EEVDF | −53% / −35% | +3% / +8% |
| RocksDB, policy: p99.9 against EEVDF | +54% / +20% | −61% / −53% |

*EEVDF with Kubernetes weights, whose own late ticks in these sessions were 8.4% / 34%.*

- **The collapse is gone.** Without a policy, a tick thread with a backlog used to get the share of any batch process, and that was less than it needs.
- **The helpers keep their share.** They belong to the important Pod, and used to lose to batch jobs.
- **The priority inversion in RocksDB is gone, too.** Boosted readers used to wait 10 to 48 ms for a RocksDB thread that was itself queued behind batch jobs. In traces, that happened 27, 21 and 24 times per run before, and 0, 0 and 1 times now.

Traces of these sessions also showed a defect in the new build: a heavy thread could take the CPU from a boosted one for a whole slice. We fixed it and measured everything again. **All numbers below are from that second round,** with 180 of 180 runs valid and no ejections.

### Against what Linux offers

Change of p99, 3 vCPUs / 4 vCPUs. Negative is better for Gthulhu. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements.*

| | | against Kubernetes weights | against `nice 19` | against `SCHED_FIFO` |
|---|---|---:|---:|---:|
| Game server | policy | −45% / −55%: **better** | −1% / −9%: tie | +9% / −4%: tie |
| | no policy | −40% / −51%: **better** | +6% / −1%: tie | +18% / +5%: inconclusive, worse with 3 |
| Encoder | policy | −44% / −60%: **better** | −34% / −40%: **better** | +3% / +4%: tie |
| | no policy | −34% / −59%: **better** | −23% / −38%: **better** | +21% / +7%: inconclusive, worse with 3 |
| RocksDB | policy | −35% / −23%: **better** | −31% / +1%: inconclusive | +20% / +8%: inconclusive, worse with 3 |
| | no policy | +2% / −26%: inconclusive | +8% / −3%: tie | +86% / +4%: inconclusive, worse with 3 |

**Naming threads beats Pod weights under EEVDF in all three cases. Gthulhu never beat `SCHED_FIFO`.** And once Gthulhu respects weights, the policy adds less: compared with no policy it is a tie for the game server and inconclusive for the other two.

### Game server

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late ticks, % | Helper units/s | Batch units/s |
|---|---:|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 6.9 [6.6, 7.1] | 17.3 [16.6, 18.4] | 22.0 [19.6, 23.8] | 1.78 [1.24, 2.94] | 1,360 [1,333, 1,391] | 1,114 [993, 1,154] |
| **EEVDF, helpers at `nice 19`** | 5.0 [4.8, 5.3] | 9.7 [9.0, 11.5] | 12.1 [9.9, 18.1] | 0.03 [0.00, 0.33] | 915 [897, 960] | 1,494 [1,404, 1,605] |
| **EEVDF, critical threads `SCHED_FIFO`** | 4.7 [4.6, 4.8] | 8.8 [8.7, 9.1] | 9.8 [9.7, 10.9] | 0.00 [0.00, 0.01] | 1,365 [1,323, 1,369] | 1,146 [1,085, 1,175] |
| Gthulhu, no policy | 5.4 [5.4, 5.8] | 10.3 [10.3, 12.8] | 13.6 [13.1, 19.5] | 0.03 [0.03, 0.35] | 1,512 [1,430, 1,514] | 961 [837, 962] |
| **Gthulhu, critical threads boosted** | 5.1 [4.9, 5.6] | 9.6 [9.1, 12.5] | 12.7 [10.0, 23.1] | 0.03 [0.00, 0.36] | 1,429 [1,322, 1,456] | 906 [711, 955] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late ticks, % | Helper units/s | Batch units/s |
|---|---:|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 7.5 [7.0, 8.2] | 25.8 [20.3, 45.1] | 40.9 [28.7, 91.9] | 6.37 [4.25, 15.9] | 1,759 [1,596, 1,817] | 1,496 [1,284, 1,622] |
| **EEVDF, helpers at `nice 19`** | 5.7 [5.4, 5.8] | 12.8 [12.2, 15.4] | 17.8 [16.1, 29.4] | 0.21 [0.13, 0.94] | 1,481 [1,422, 1,491] | 1,863 [1,838, 1,928] |
| **EEVDF, critical threads `SCHED_FIFO`** | 5.6 [5.1, 6.3] | 12.0 [10.8, 16.5] | 15.2 [12.9, 22.4] | 0.05 [0.00, 1.48] | 1,816 [1,571, 1,876] | 1,620 [1,278, 1,734] |
| Gthulhu, no policy | 5.9 [5.9, 6.2] | 12.6 [12.3, 14.3] | 15.5 [14.8, 19.7] | 0.08 [0.05, 0.52] | 2,007 [1,941, 2,010] | 1,397 [1,281, 1,420] |
| **Gthulhu, critical threads boosted** | 5.4 [5.4, 5.9] | 11.6 [11.4, 14.8] | 18.8 [14.0, 20.8] | 0.10 [0.04, 0.56] | 1,994 [1,850, 2,014] | 1,357 [1,130, 1,444] |

*Median of 5 repetitions, [min, max].*

### Encoder

480×270 at 30 frames per second, because the emulator is slow.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late frames, % | Helper units/s | Batch units/s |
|---|---:|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 20.0 [19.5, 20.3] | 33.9 [33.3, 40.4] | 41.3 [39.8, 53.2] | 1.17 [1.00, 4.06] | 1,364 [1,330, 1,395] | 1,046 [975, 1,074] |
| **EEVDF, helpers at `nice 19`** | 13.6 [13.3, 16.3] | 29.1 [28.2, 33.7] | 45.5 [33.8, 53.7] | 0.39 [0.11, 1.06] | 1,092 [962, 1,147] | 1,261 [1,050, 1,327] |
| **EEVDF, critical threads `SCHED_FIFO`** | 11.2 [10.9, 11.6] | 18.6 [16.3, 20.0] | 23.1 [22.1, 24.5] | 0.00 [0.00, 0.00] | 1,351 [1,337, 1,390] | 1,054 [1,018, 1,096] |
| Gthulhu, no policy | 13.5 [13.0, 15.1] | 22.4 [20.8, 27.4] | 31.6 [27.2, 32.9] | 0.06 [0.00, 0.06] | 1,462 [1,380, 1,476] | 875 [746, 921] |
| **Gthulhu, critical threads boosted** | 12.9 [12.7, 16.4] | 19.2 [18.8, 27.5] | 23.8 [21.8, 38.6] | 0.00 [0.00, 0.22] | 1,390 [1,210, 1,426] | 882 [569, 918] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late frames, % | Helper units/s | Batch units/s |
|---|---:|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 21.4 [19.9, 28.3] | 64.5 [41.5, 199] | 86.5 [70.2, 241] | 11.7 [4.61, 40.4] | 1,702 [1,492, 1,823] | 1,396 [1,093, 1,561] |
| **EEVDF, helpers at `nice 19`** | 17.9 [17.4, 19.5] | 43.3 [33.5, 58.8] | 80.1 [59.9, 104] | 2.94 [1.11, 9.50] | 1,366 [1,208, 1,535] | 1,776 [1,581, 1,952] |
| **EEVDF, critical threads `SCHED_FIFO`** | 13.1 [12.8, 15.0] | 24.9 [21.8, 31.7] | 31.4 [24.9, 39.8] | 0.00 [0.00, 0.67] | 1,750 [1,569, 1,836] | 1,405 [1,205, 1,532] |
| Gthulhu, no policy | 14.6 [13.9, 16.5] | 26.7 [23.6, 43.9] | 34.8 [29.2, 57.8] | 0.22 [0.00, 3.61] | 1,957 [1,802, 2,009] | 1,240 [979, 1,374] |
| **Gthulhu, critical threads boosted** | 14.5 [13.0, 19.3] | 25.8 [22.5, 41.5] | 34.6 [28.5, 54.6] | 0.17 [0.00, 4.56] | 1,882 [1,654, 1,945] | 1,187 [768, 1,364] |

*Median of 5 repetitions, [min, max].*

This says nothing about cloud gaming services that encode on the GPU.

### RocksDB

A request is 4 lookups. Buffers and levels are tiny, to force constant compaction, and the files are in memory.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Files in level 0 at the end | Batch units/s |
|---|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 3.5 [3.4, 3.9] | 9.9 [9.8, 15.5] | 15.9 [13.1, 28.9] | 7 [3, 9] | 943 [845, 1,021] |
| **EEVDF, helpers at `nice 19`** | 3.0 [2.7, 3.3] | 9.4 [7.9, 14.2] | 19.4 [13.1, 28.7] | 9 [5, 12] | 1,119 [902, 1,167] |
| **EEVDF, critical threads `SCHED_FIFO`** | 2.5 [2.5, 2.8] | 5.4 [5.1, 6.1] | 8.0 [7.1, 9.8] | 7 [4, 9] | 1,124 [897, 1,184] |
| Gthulhu, no policy | 3.5 [3.3, 3.9] | 10.1 [6.9, 11.0] | 29.8 [16.0, 139] | 5 [5, 9] | 737 [541, 886] |
| **Gthulhu, critical threads boosted** | 2.8 [2.7, 3.1] | 6.5 [4.8, 7.3] | 12.2 [6.9, 14.7] | 9 [6, 9] | 796 [686, 968] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Files in level 0 at the end | Batch units/s |
|---|---:|---:|---:|---:|---:|
| **EEVDF, Kubernetes weights** | 3.7 [3.2, 4.6] | 13.4 [11.0, 16.7] | 24.7 [19.9, 32.8] | 6 [3, 8] | 1,393 [1,018, 1,443] |
| **EEVDF, helpers at `nice 19`** | 3.2 [3.0, 3.6] | 10.2 [9.1, 14.0] | 19.1 [13.3, 30.9] | 10 [5, 12] | 1,585 [1,276, 1,691] |
| **EEVDF, critical threads `SCHED_FIFO`** | 3.2 [2.7, 3.5] | 9.6 [7.7, 10.2] | 12.1 [9.2, 16.9] | 4 [2, 7] | 1,352 [1,260, 1,636] |
| Gthulhu, no policy | 3.4 [3.2, 4.2] | 10.0 [9.1, 12.8] | 16.4 [11.4, 32.7] | 6 [2, 8] | 1,336 [1,000, 1,437] |
| **Gthulhu, critical threads boosted** | 3.8 [3.4, 4.6] | 10.4 [8.7, 13.4] | 13.1 [11.3, 28.1] | 4 [3, 7] | 1,088 [727, 1,288] |

*Median of 5 repetitions, [min, max].*

**With the policy, p99.9 is now better than with weights and than with `nice 19`,** and a tie with `SCHED_FIFO` by our rule, though 53% and 8% higher.

**Without a policy, p99.9 got worse with 3 vCPUs: 87% higher than under EEVDF with weights,** in all 5 repetitions, and 139 ms in one. With 4 vCPUs it was 33% lower. We traced 12 more runs without a policy. In 20 of the 35 long waits, no batch job was running: flush and compaction held two CPUs, and the readers and the writer shared the third. They all belong to one Pod and weigh the same, so weights cannot help, and this is what a policy is for. Gthulhu's own process also interrupted the readers, and one wait was a stall of the emulator. **None of the traces reproduced the 139 ms run; it is unexplained.**

### A further step: threads of equal weight

The p99.9 above comes from threads of one Pod that weigh the same. So we tried a rule that lets a thread preempt one of equal weight whose bursts of work are longer, and another that stops threads with long bursts from preempting anything. A new round, 500 valid runs, criteria fixed beforehand, neither rule merged:

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 3 / 4 vCPUs, guest kernel 7.0.0-56-generic):*

| Without a policy | Before the rules | With them |
|---|---:|---:|
| RocksDB p99.9 against EEVDF with weights | −12% / −17% | −33% / −16% |
| RocksDB: waits of 10 ms or more for a CPU, 12 traced runs each, 3 vCPUs, in separate sessions | 27 | 1 |
| Game server: worst tick p99 of 5 runs | 14 / 35 ms | 18 / **254 ms** |

**The first two rows are what we wanted. The last one is a regression.** When a tick thread falls behind, it works off its backlog without sleeping. Its burst grows, and to the rules it looks like a batch job: it may not preempt any more, and the helper threads of its own Pod take the CPU from it. So it falls further behind. The length of a burst cannot tell a late thread from a batch job. With a policy, which names the thread, p99 stayed at 18 ms.

Four of our nine criteria were missed, among them batch work of at least 90% of EEVDF's in every case. [All results](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/kits/third-round.md), including user mode.

### Who pays

Batch jobs do. Against EEVDF with weights they got less work done in every case. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements:*

| Batch work, 3 / 4 vCPUs | policy | no policy |
|---|---:|---:|
| Game server | −19% / −9% | −14% / −7% |
| Encoder | −16% / −15% | −16% / −11% |
| RocksDB | −16% / −22% | −22% / −4% |

In the first two cases most of it went to the helper threads, which got 2% to 15% more: helpers and batch jobs together did 0.94 to 1.05 times the work. `SCHED_FIFO` got as good a p99 without that price.

## When would you use Gthulhu for this?

- **If you can change the program,** start with `nice 19` for the threads that can wait. It is one call. For the game server it did as well as anything else.
- **If you can grant `CAP_SYS_NICE`** and trust the critical threads to sleep, `SCHED_FIFO` did best here.
- **If you can do neither,** for example with a vendor's binary, a Gthulhu node policy selects threads by name from outside. That is its advantage here: operation, not speed. A privileged agent running `chrt` could do the same.
- **If critical threads share locks with the others,** as in a database, look at p99.9 before you trust p99. With a Gthulhu that ignores `cpu.weight`, it got worse.

## What to know before trying this

- **CPU requests and limits stop working on that node** with the released Gthulhu, as described [in the co-location post](colocation-tail-latency.md#what-to-know-before-trying-this). Every service there then needs a policy. [Gthulhu/qumun#34](https://github.com/Gthulhu/qumun/pull/34), not merged, makes requests count; limits stay unenforced.
- **Policies are polled every 5 seconds by default,** so short-lived threads never get one.
- **Emulation changes the relative cost of things.** Even the ratios may differ on real hardware.

## Reproduce it

You need a kernel 6.12+ with `CONFIG_SCHED_CLASS_EXT=y`, and a [built Gthulhu](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/measurement-runbook.md).

```bash
cd Gthulhu/docs/blog/kits && sudo python3 game-server/run.py --gthulhu ../../../main
```

The kits for the [game server](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/game-server), the [encoder](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/game-streaming) and [RocksDB](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/rocksdb) hold the source, the raw data and the plan written before the runs. The [ranked list of cases](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/integration-cases.md) says why we chose these and rejected others.

## References

1. RocksDB, [pull request #3763: lower CPU priority for background threads](https://github.com/facebook/rocksdb/pull/3763).
2. [Meterstick: Benchmarking Performance Variability in Cloud and Self-hosted Minecraft-like Games](https://www.arxiv.org/abs/2112.06963), ICPE 2023. *Read only as a search excerpt.*
3. OBS Project, [High CPU usage / encoding taking too long](https://obsproject.com/forum/threads/high-cpu-usage-high-encoding-taking-too-long-to-encode-read-this-first.23334). *Read only as a search excerpt.*
