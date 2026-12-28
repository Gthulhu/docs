# Threads with a deadline: what Pod weights cannot express

!!! note
    Author: [TO FILL]<br>
    Date: [TO FILL]

!!! warning "Draft: not ready to publish"
    The bare-metal tables below hold placeholders (`{{...}}`), to be filled from runs on real hardware. The only numbers here come from an emulated machine and are labeled as such.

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

QEMU 8.2.2 without KVM, one guest with 3 and one with 4 vCPUs, guest kernel 7.0.0-56-generic. Gthulhu `2dfd190` in kernel mode with [Gthulhu/qumun#33](https://github.com/Gthulhu/qumun/pull/33), which is not merged; the policy is priority 1 with a 5 ms slice. 5 repetitions of 60 s per row and guest, in shuffled order. All runs are valid, with no ejections.

Change of p99 with Gthulhu and its policy, 3 vCPUs / 4 vCPUs. Negative is better for Gthulhu. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements.*

| | against Kubernetes weights | against `nice 19` | against `SCHED_FIFO` |
|---|---:|---:|---:|
| Game server | −44% / −55%: **better** | 0% / −8%: tie | +1% / −1%: tie |
| Encoder | −55% / −48%: **better** | −20% / −29%: **better** | +11% / +20%: inconclusive, worse with 4 |
| RocksDB | −38% / −28%: **better** | −31% / −9%: inconclusive | +1% / +14%: inconclusive, worse with 4 |

**Naming threads helps, and Pod weights cannot do it. But Gthulhu is not the only way to name them:** `SCHED_FIFO` was as good or better in all three cases.

### Game server

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late ticks, % | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 5.5 [5.4, 5.8] | 12.2 [11.7, 13.8] | 17.3 [16.9, 21.3] | 0.22 [0.18, 0.56] | – |
| **EEVDF, Kubernetes weights** | 6.4 [6.1, 6.5] | 15.4 [13.9, 18.9] | 19.2 [17.8, 70.6] | 0.89 [0.52, 2.45] | 1,279 [1,156, 1,327] |
| **EEVDF, helpers at `nice 19`** | 4.5 [4.5, 4.6] | 8.6 [8.5, 11.0] | 9.4 [9.1, 16.3] | 0.00 [0.00, 0.12] | 1,696 [1,602, 1,781] |
| **EEVDF, critical threads `SCHED_FIFO`** | 4.4 [4.3, 4.5] | 8.5 [8.3, 9.0] | 9.7 [9.3, 20.7] | 0.00 [0.00, 0.20] | 1,310 [1,278, 1,348] |
| Gthulhu, no policy | 6.7 [6.6, 6.8] | 14.8 [14.2, 15.4] | 19.1 [18.1, 20.8] | 0.68 [0.44, 0.91] | 1,560 [1,525, 1,588] |
| **Gthulhu, critical threads boosted** | 4.5 [4.5, 4.6] | 8.6 [8.5, 8.8] | 9.9 [9.0, 10.3] | 0.00 [0.00, 0.03] | 1,622 [1,569, 1,643] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late ticks, % | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 6.1 [5.7, 7.1] | 14.7 [13.3, 20.7] | 21.6 [18.1, 26.2] | 0.65 [0.34, 3.66] | – |
| **EEVDF, Kubernetes weights** | 7.6 [7.2, 7.9] | 33.0 [32.3, 38.9] | 49.8 [45.0, 57.4] | 11.65 [9.60, 14.80] | 1,439 [1,419, 1,496] |
| **EEVDF, helpers at `nice 19`** | 6.0 [5.8, 7.0] | 16.1 [15.2, 23.7] | 31.9 [23.7, 37.3] | 1.17 [0.82, 6.37] | 1,710 [1,345, 1,771] |
| **EEVDF, critical threads `SCHED_FIFO`** | 5.7 [5.5, 5.9] | 14.9 [14.0, 16.4] | 21.0 [20.1, 22.7] | 0.74 [0.56, 1.59] | 1,442 [1,311, 1,491] |
| Gthulhu, no policy | 13,899 [11,851, 16,580] | 21,220 [19,441, 24,711] | 21,555 [19,628, 24,949] | 100 [100, 100] | 1,670 [1,584, 1,738] |
| **Gthulhu, critical threads boosted** | 5.8 [5.6, 6.2] | 14.8 [14.1, 18.7] | 21.9 [18.6, 28.4] | 0.73 [0.48, 2.67] | 1,929 [1,783, 2,016] |

*Median of 5 repetitions, [min, max].*

**Without a policy, the game server collapsed with 4 vCPUs.** It fell about 20 seconds behind in all 5 repetitions. Gthulhu ignores CPU weights, so a tick thread with a backlog gets the share of any batch process, and that was less than it needs.

### Encoder

480×270 at 30 frames per second, because the emulator is slow.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late frames, % | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 15.3 [13.1, 20.2] | 26.2 [21.7, 38.5] | 31.8 [26.4, 45.6] | 0.00 [0.00, 2.94] | – |
| **EEVDF, Kubernetes weights** | 20.5 [18.6, 21.0] | 44.9 [29.6, 84.9] | 65.1 [34.9, 159] | 6.28 [0.11, 7.83] | 856 [809, 1,061] |
| **EEVDF, helpers at `nice 19`** | 12.8 [11.5, 15.8] | 25.4 [25.1, 29.6] | 37.6 [29.4, 59.2] | 0.17 [0.00, 0.67] | 1,194 [936, 1,353] |
| **EEVDF, critical threads `SCHED_FIFO`** | 11.2 [10.6, 12.4] | 18.3 [15.2, 23.0] | 25.6 [17.9, 28.7] | 0.00 [0.00, 0.00] | 902 [759, 1,029] |
| Gthulhu, no policy | 20.1 [17.9, 21.4] | 31.1 [28.0, 37.0] | 36.1 [33.8, 56.2] | 0.56 [0.11, 2.39] | 1,124 [989, 1,328] |
| **Gthulhu, critical threads boosted** | 12.1 [10.7, 13.0] | 20.3 [15.4, 23.7] | 26.3 [16.3, 33.9] | 0.00 [0.00, 0.11] | 1,468 [1,336, 1,682] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Late frames, % | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 16.1 [14.3, 18.5] | 30.4 [25.3, 32.6] | 35.8 [35.1, 42.6] | 0.39 [0.17, 0.89] | – |
| **EEVDF, Kubernetes weights** | 20.2 [18.2, 22.3] | 51.3 [37.5, 62.9] | 66.7 [53.4, 82.5] | 10.56 [3.11, 13.72] | 1,589 [1,332, 1,819] |
| **EEVDF, helpers at `nice 19`** | 16.6 [15.1, 17.4] | 38.0 [32.1, 57.1] | 55.3 [39.3, 81.8] | 2.61 [0.89, 5.33] | 1,867 [1,762, 2,068] |
| **EEVDF, critical threads `SCHED_FIFO`** | 11.8 [11.0, 12.4] | 22.4 [19.3, 26.9] | 30.0 [24.7, 35.2] | 0.00 [0.00, 0.11] | 1,598 [1,522, 1,810] |
| Gthulhu, no policy | 19.5 [17.7, 22.6] | 31.1 [28.3, 43.8] | 39.0 [34.0, 50.7] | 0.33 [0.22, 7.00] | 1,727 [1,499, 2,084] |
| **Gthulhu, critical threads boosted** | 13.9 [12.0, 16.1] | 26.9 [22.4, 32.5] | 34.1 [26.4, 62.7] | 0.11 [0.00, 0.83] | 2,162 [1,892, 2,388] |

*Median of 5 repetitions, [min, max].*

This says nothing about cloud gaming services that encode on the GPU.

### RocksDB

A request is 4 lookups. Buffers and levels are tiny, to force constant compaction, and the files are in memory.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Files in level 0 at the end | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 3.1 [2.7, 4.0] | 7.7 [7.1, 10.7] | 15.4 [10.7, 20.3] | 3 [3, 7] | – |
| **EEVDF, Kubernetes weights** | 2.9 [2.8, 3.0] | 8.3 [7.3, 11.9] | 23.2 [10.9, 61.1] | 3 [3, 8] | 1,096 [1,041, 1,152] |
| **EEVDF, helpers at `nice 19`** | 2.5 [2.2, 2.7] | 7.4 [6.5, 8.8] | 12.9 [10.9, 19.1] | 8 [5, 10] | 1,304 [1,155, 1,399] |
| **EEVDF, critical threads `SCHED_FIFO`** | 2.3 [2.1, 2.3] | 5.1 [3.8, 5.4] | 7.4 [6.7, 8.8] | 7 [3, 8] | 1,164 [1,147, 1,417] |
| Gthulhu, no policy | 3.3 [3.3, 3.5] | 8.5 [7.8, 9.6] | 17.7 [14.4, 18.2] | 16 [11, 18] | 1,741 [1,695, 1,761] |
| **Gthulhu, critical threads boosted** | 2.3 [2.2, 2.6] | 5.1 [4.6, 10.6] | 27.9 [24.9, 29.0] | 18 [11, 18] | 1,676 [1,428, 1,769] |

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **4 vCPUs**, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Files in level 0 at the end | Batch units/s |
|---|---:|---:|---:|---:|---:|
| EEVDF, no batch | 3.3 [2.8, 3.7] | 9.1 [6.8, 10.2] | 15.0 [9.6, 20.2] | 4 [2, 6] | – |
| **EEVDF, Kubernetes weights** | 3.2 [2.9, 3.7] | 13.4 [10.4, 16.1] | 29.2 [13.5, 46.0] | 5 [4, 7] | 1,466 [1,402, 1,644] |
| **EEVDF, helpers at `nice 19`** | 3.0 [2.6, 3.4] | 10.5 [9.4, 12.5] | 19.6 [15.7, 24.9] | 9 [7, 11] | 1,644 [1,462, 1,767] |
| **EEVDF, critical threads `SCHED_FIFO`** | 2.6 [2.5, 3.1] | 8.5 [8.0, 9.6] | 11.4 [9.7, 14.2] | 5 [2, 7] | 1,561 [1,325, 1,747] |
| Gthulhu, no policy | 3.9 [3.6, 4.1] | 12.7 [11.2, 13.0] | 18.4 [16.5, 20.8] | 15 [11, 16] | 1,809 [1,672, 2,014] |
| **Gthulhu, critical threads boosted** | 2.7 [2.6, 3.3] | 9.6 [8.4, 10.2] | 27.5 [18.8, 29.2] | 17 [15, 17] | 2,026 [1,768, 2,119] |

*Median of 5 repetitions, [min, max]. The session with 3 vCPUs is a repeat: other work on the host disturbed the first one. We decided to repeat it before looking at the results, and [both are published](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/rocksdb/emulated-20261228).*

**p99 improves and p99.9 gets worse.** With Gthulhu's policy it is 2.2 and 1.4 times that of `nice 19`. We traced it. In about 0.3% of the requests, a boosted reader waited 10 to 48 ms for another thread. Mostly that was a RocksDB thread for flush or compaction, which had no boost and was itself waiting for a CPU behind batch jobs. This is priority inversion, presumably over a lock. Boosting the flush and compaction threads at a weaker level might fix it; we have not tried.

The lower p99 is also partly borrowed. Compaction fell behind, with 17 to 18 files in level 0 instead of 3 to 5, and RocksDB slows writes down at 20.

### Who pays

The boost took CPU time from the wrong threads. Against Kubernetes weights, the helpers of the game server got 24% and 35% less work done, those of the encoder 46% and 42% less. The batch jobs, which matter least, got 27% to 71% *more* in the three cases. `SCHED_FIFO` barely changed either in the first two. The reason is again that Gthulhu ignores weights: a helper thread in an important Pod is worth no more than a batch job.

## When would you use Gthulhu for this?

- **If you can change the program,** start with `nice 19` for the threads that can wait. It is one call. For the game server it did as well as anything else.
- **If you can grant `CAP_SYS_NICE`** and trust the critical threads to sleep, `SCHED_FIFO` did best here.
- **If you can do neither,** for example with a vendor's binary, a Gthulhu node policy selects threads by name from outside. That is its advantage here: operation, not speed. A privileged agent running `chrt` could do the same.
- **If critical threads share locks with the others,** as in a database, look at p99.9 before you trust p99.

## What to know before trying this

- **CPU requests and limits stop working on that node,** as described [in the co-location post](colocation-tail-latency.md#what-to-know-before-trying-this). Every service there needs a policy, not only the one you want to speed up.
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
