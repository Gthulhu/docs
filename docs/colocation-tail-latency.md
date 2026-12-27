# Batch jobs next to a latency-sensitive service: what a sched_ext scheduler changes

!!! note
    Author: [TO FILL]<br>
    Date: [TO FILL]

!!! warning "Draft: not ready to publish"
    The bare-metal table below holds placeholders (`{{...}}`), to be filled from runs on real hardware. The only numbers here come from an emulated machine and are labeled as such.

Most clusters have CPU to spare and cannot use it. Fill a node with batch work and the service that shares it still has enough CPU on average, but its slowest requests get slower. So the spare capacity stays idle.

Researchers describe the same trade-off. The HarvestContainers paper (NSDI '26) argues that cgroup controls divide CPU by *time*, while latency-sensitive containers need *whole cores* at peak; its prototype shares up to 75% of unused cores while keeping tail latency within 4% of running alone [[1]](#references). Meta reports 28% lower p99 latency in its ads retrieval stage after moving from kernel 6.4 with CFS to 6.9 with a custom sched_ext scheduler [[2]](#references). That is Meta's scheduler and workload, not ours, but it shows that CPU scheduling policy can matter in production.

This post measures what [Gthulhu](https://github.com/Gthulhu/Gthulhu), a Kubernetes-aware sched_ext scheduler, does for a small, reproducible version of the problem.

## The problem in one picture

A request arrives and its thread becomes runnable. If a batch process holds the CPU, the thread waits until the scheduler takes the CPU away. That wait is often zero. The 99th percentile is made of the times it is not.

Linux already has answers. EEVDF, the default scheduler, honours `cpu.weight`, which Kubernetes derives from CPU requests, and `cpu.idle` marks a group as background work. A fair test has to beat those, not an untuned machine.

Gthulhu's answer is different: name the threads that matter, and let them preempt everything else as soon as they wake.

## Setup of the bare-metal runs

| | |
|---|---|
| Machine | {{env.coloc.cpu}}, {{env.coloc.nproc}} CPUs, virtualization: {{env.coloc.virt}} |
| Kernel | {{env.coloc.kernel}} |
| Gthulhu | {{env.coloc.gthulhu_commit}} |
| Service | 2 threads; each handles a request every 1 ms that costs 200 µs of CPU |
| Batch | 2 busy processes per CPU |
| Runs | 5 repetitions of 60 s, in shuffled order |

The service is synthetic: a timer and a fixed amount of computation, without network or disk. Latency counts from the moment a request was *due*, so one stall is charged to every request it delays. The machine ran no Kubernetes; processes were placed in cgroups with the weights Kubernetes would set for a 2-CPU request and a BestEffort Pod.

We decided before measuring that the comparison that counts is boosted Gthulhu against EEVDF with weights and with `cpu.idle`.

## Bare-metal results

*Pending. This table is filled only from runs on real hardware.*

| | p50 µs | p99 µs | p99.9 µs | Batch throughput, % |
|---|---:|---:|---:|---:|
| EEVDF, service alone | {{coloc.eevdf-solo.resp_p50_us}} | {{coloc.eevdf-solo.resp_p99_us}} | {{coloc.eevdf-solo.resp_p999_us}} | – |
| Gthulhu, service alone | {{coloc.gthulhu-solo.resp_p50_us}} | {{coloc.gthulhu-solo.resp_p99_us}} | {{coloc.gthulhu-solo.resp_p999_us}} | – |
| EEVDF, equal weights | {{coloc.eevdf-equal.resp_p50_us}} | {{coloc.eevdf-equal.resp_p99_us}} | {{coloc.eevdf-equal.resp_p999_us}} | {{coloc.eevdf-equal.batch_rel_pct}} |
| **EEVDF, Kubernetes weights** | {{coloc.eevdf-weighted.resp_p50_us}} | {{coloc.eevdf-weighted.resp_p99_us}} | {{coloc.eevdf-weighted.resp_p999_us}} | {{coloc.eevdf-weighted.batch_rel_pct}} |
| **EEVDF, batch `cpu.idle`** | {{coloc.eevdf-idle.resp_p50_us}} | {{coloc.eevdf-idle.resp_p99_us}} | {{coloc.eevdf-idle.resp_p999_us}} | {{coloc.eevdf-idle.batch_rel_pct}} |
| Gthulhu, no policy | {{coloc.gthulhu-kernel.resp_p50_us}} | {{coloc.gthulhu-kernel.resp_p99_us}} | {{coloc.gthulhu-kernel.resp_p999_us}} | {{coloc.gthulhu-kernel.batch_rel_pct}} |
| **Gthulhu, service boosted** | {{coloc.gthulhu-kernel-boost.resp_p50_us}} | {{coloc.gthulhu-kernel-boost.resp_p99_us}} | {{coloc.gthulhu-kernel-boost.resp_p999_us}} | {{coloc.gthulhu-kernel-boost.batch_rel_pct}} |
| Gthulhu user mode, boosted | {{coloc.gthulhu-user-boost.resp_p50_us}} | {{coloc.gthulhu-user-boost.resp_p99_us}} | {{coloc.gthulhu-user-boost.resp_p999_us}} | {{coloc.gthulhu-user-boost.batch_rel_pct}} |

*Median of 5 repetitions, [min, max]. Throughput is relative to EEVDF with Kubernetes weights.*

The Gthulhu process itself used {{coloc.gthulhu-kernel-boost.gthulhu_cpu_pct}}% of one CPU in kernel mode and {{coloc.gthulhu-user-boost.gthulhu_cpu_pct}}% in user mode.

[TO WRITE AFTER MEASUREMENT: what changed at p99 and p99.9 against the two bold EEVDF rows, and what it cost in batch throughput. Say so if ranges overlap or if EEVDF was better.]

[TO WRITE AFTER MEASUREMENT: number of runs ejected by the kernel watchdog or otherwise invalid, per row, including zero.]

## Emulated reference run

!!! danger "Emulated numbers"
    **QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements**

While the bare-metal runs are pending, we ran the same kit in an emulated machine, where every arm sees the same simulated hardware. **In this run Gthulhu did not help: with the policy on, tail latency was worse than with EEVDF.**

| Emulation setup | |
|---|---|
| Emulator | QEMU 8.2.2, TCG (no KVM), started with virtme-ng 1.42 |
| Guest | 4 vCPUs on a 4-CPU host, 3 GB, Ubuntu kernel 7.0.0-56-generic |
| Gthulhu | commit `2dfd190`, kernel mode; policy: priority 1 for the service threads |
| Service | 2 threads, a request every 10 ms that costs 2 ms of CPU |
| Batch | 8 busy processes |
| Runs | 5 repetitions of 60 s in shuffled order; 30 of 30 valid, no ejections |

Requests are 10 times longer and further apart than in the bare-metal setup, because the default load would mostly measure the emulator. We chose this from runs without batch, before comparing schedulers.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 4 vCPUs, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Batch units/s |
|---|---:|---:|---:|---:|
| **(a) No batch, EEVDF** | 3.14 [3.04, 3.62] | 4.84 [4.62, 5.53] | 6.33 [5.57, 63.5] | – |
| No batch, Gthulhu with policy | 3.35 [3.16, 3.70] | 5.64 [5.40, 5.90] | 7.51 [6.97, 8.07] | – |
| **(b) Batch, EEVDF with Kubernetes weights** | 2.72 [2.62, 2.88] | 8.46 [8.32, 8.77] | 10.5 [9.64, 10.6] | 3,733 [3,430, 3,794] |
| Batch, EEVDF with `cpu.idle` | 2.97 [2.79, 3.41] | 8.68 [8.15, 9.45] | 10.9 [10.1, 11.5] | 3,424 [3,215, 3,614] |
| Batch, Gthulhu, policy off | 4.39 [4.02, 4.65] | 10.7 [9.44, 12.3] | 14.4 [12.9, 17.9] | 3,463 [3,050, 3,644] |
| **(c) Batch, Gthulhu, policy on** | 3.26 [2.66, 3.62] | 15.3 [10.9, 18.7] | 27.9 [18.7, 134] | 3,317 [3,083, 3,482] |

*Median of 5 repetitions, [min, max].*

The same data as ratios of medians. For latency, below 1 is better; for throughput, above 1 is better. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements.*

| Before → after, with batch | p50 | p99 | p99.9 | Batch throughput |
|---|---:|---:|---:|---:|
| EEVDF → Gthulhu, policy off | 1.61 | 1.26 | 1.37 | 0.93 |
| Policy off → policy on | 0.74 | 1.43 | 1.94 | 0.96 |
| **EEVDF → Gthulhu, policy on** | **1.20** | **1.81** | **2.66** | **0.89** |

- **The policy helped the typical request and hurt the slowest ones.** Compared with Gthulhu without a policy, p50 was lower and p99 higher in all 5 repetitions.
- **EEVDF was better where it matters.** Its p99 was lower than Gthulhu's with the policy in all 5 repetitions, and the ranges do not overlap. It also got more batch work done.
- **We do not know the cause yet.** One candidate from reading the code: when no CPU is idle, a boosted thread is queued only on the CPU it last used. If the other boosted thread is running there, it waits, even if a batch process could be preempted elsewhere. This is untested.

How far to trust this: each p99.9 rests on 12 requests per repetition, and one run without any batch work reached 63 ms, so p99.9 includes noise from the host. Emulation also changes the relative cost of scheduler code, interrupts and application work, so even the ratios may differ on real hardware. This is a reason to run the bare-metal test, not a substitute for it.

The [raw data](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227) and the [commands](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/measurement-runbook.md#8-functional-verification-via-virtme-ng) are in the main repository.

## What to know before trying this

- **CPU requests and limits stop working on that node.** Gthulhu does not implement the kernel's cgroup callbacks for CPU weight and bandwidth. While it is attached, requests lose their weight and limits are not enforced; `cpuset` still works. Without a policy, a batch Pod competes as an equal of your service.
- **A boost is close to absolute.** A boosted thread that never sleeps can starve others on its CPU. Boost threads that do short bursts of work.
- **Scheduling is not all of interference.** Shared cache, memory bandwidth and SMT siblings are untouched.
- **If Gthulhu stalls, the kernel removes it** after about 5 seconds and everything returns to EEVDF. The machine survives, but the benefit disappears quietly.
- **This was one small machine with a synthetic service**, not a cluster.

## Reproduce it

You need a kernel 6.12+ with `CONFIG_SCHED_CLASS_EXT=y`, and a [built Gthulhu](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/measurement-runbook.md).

```bash
cd Gthulhu/docs/blog/kits && sudo python3 colocation/run.py --gthulhu ../../../main
```

The [kit](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation) has the source, the raw output format and a Kubernetes variant. If your numbers disagree with ours, please open an issue.

## References

1. A. Hall et al., [Harvesting Spare CPU Resources in Container Systems](https://www.usenix.org/conference/nsdi26/presentation/hall), NSDI '26.
2. Meta Engineering, [Modernizing the Meta Ads Service With an Open Source Kernel Scheduler](https://engineering.fb.com/2026/07/13/ml-applications/modernizing-the-meta-ads-service-with-an-open-source-kernel-scheduler/), July 2026.
