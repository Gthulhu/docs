# Batch jobs next to a latency-sensitive service: what a sched_ext scheduler changes

!!! note
    Author: [TO FILL]<br>
    Date: [TO FILL]

!!! warning "Draft: not ready to publish"
    The bare-metal table below holds placeholders (`{{...}}`), to be filled from runs on real hardware. The only numbers here come from an emulated machine and are labeled as such.

!!! warning "The emulated numbers after the port are superseded"
    Code review found defects in the builds of Gthulhu/qumun#33, #34 and #35, and the fixed code [was measured again](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/kits/fourth-round.md). The tables below still show the earlier runs. There is still no win over EEVDF. For #33, the ratio of p99.9 to EEVDF over 15 repetitions is now 1.08 / 0.89, so with 3 vCPUs it is no longer on par. For #34 with a policy, p99 is now +21% / +12%: worse with 3 vCPUs, a tie with 4. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 3 / 4 vCPUs, guest kernel 7.0.0-56-generic).*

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

While the bare-metal runs are pending, we ran the same kit in an emulated machine. **In the first session, the policy made tail latency 1.8 times worse than EEVDF.** We traced the slow requests, found two defects in Gthulhu's kernel mode, and fixed them. **With the fix, Gthulhu comes close to EEVDF but does not beat it:** similar tail latency, a slower median and about a fifth less batch work. [Two further changes](#after-the-port-parity-not-a-win) recovered most of that batch work. The result is parity, not a win.

| Emulation setup | |
|---|---|
| Emulator | QEMU 8.2.2, TCG (no KVM), started with virtme-ng 1.42 |
| Guest | 4 vCPUs on a 4-CPU host, 3 GB, Ubuntu kernel 7.0.0-56-generic |
| Gthulhu | commit `2dfd190`, kernel mode; policy: priority 1, 5 ms slice for the service threads |
| Fix | qumun [`0b0562b`](https://github.com/Gthulhu/qumun/commit/0b0562be01e49032146fff62901af7c1f117e50c); ported to current qumun in [Gthulhu/qumun#33](https://github.com/Gthulhu/qumun/pull/33), not merged or released yet |
| Service | 2 threads, a request every 10 ms that costs 2 ms of CPU |
| Batch | 8 busy processes |
| Runs | 5 repetitions of 60 s in shuffled order; 40 of 40 valid, no ejections |

Requests are 10 times longer and further apart than in the bare-metal setup, because the default load would mostly measure the emulator. We chose this from runs without batch, before comparing schedulers, and did not change it afterwards.

### Before and after the fix

Old and new builds ran in the same shuffled session, because the host's speed drifts.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 4 vCPUs, guest kernel 7.0.0-56-generic):*

| | p50 ms | p99 ms | p99.9 ms | Batch units/s |
|---|---:|---:|---:|---:|
| **(a) No batch, EEVDF** | 3.82 [3.16, 4.12] | 5.53 [4.80, 6.33] | 7.14 [5.85, 8.52] | – |
| No batch, Gthulhu with policy, fixed | 3.65 [3.23, 3.97] | 5.88 [5.50, 6.97] | 8.55 [7.85, 19.4] | – |
| **(b) Batch, EEVDF with Kubernetes weights** | 3.37 [2.92, 4.07] | 10.3 [8.07, 11.5] | 16.2 [10.4, 21.5] | 2,866 [2,325, 3,191] |
| Batch, EEVDF with `cpu.idle` | 3.73 [2.60, 4.23] | 10.2 [8.03, 10.8] | 14.3 [10.1, 15.2] | 2,481 [2,225, 3,451] |
| Batch, Gthulhu, policy off | 4.91 [4.45, 5.14] | 12.7 [11.8, 13.2] | 18.0 [16.5, 28.9] | 2,645 [2,456, 3,070] |
| Batch, Gthulhu, policy on, **before the fix** | 4.20 [3.81, 4.44] | 28.4 [15.7, 109] | 59.5 [25.8, 172] | 2,281 [2,141, 2,424] |
| Same, with a 20 ms policy slice | 3.96 [3.56, 5.24] | 12.0 [9.16, 38.7] | 28.2 [11.5, 72.0] | 2,460 [1,566, 2,905] |
| **(c) Batch, Gthulhu, policy on, with the fix** | 3.83 [3.35, 4.37] | 9.69 [9.15, 10.8] | 14.6 [11.7, 16.0] | 2,341 [1,900, 2,773] |

*Median of 5 repetitions, [min, max].*

Policy on compared with EEVDF with weights, as ratios of medians within each session. For latency, below 1 is better; for throughput, above 1 is better. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements.*

| EEVDF → Gthulhu, policy on | p50 | p99 | p99.9 | Batch throughput |
|---|---:|---:|---:|---:|
| First session, before the fix | 1.20 | 1.81 | 2.66 | 0.89 |
| This session, before the fix | 1.25 | 2.76 | 3.67 | 0.80 |
| This session, only a longer policy slice (20 ms) | 1.18 | 1.17 | 1.74 | 0.86 |
| **This session, with the fix** | **1.14** | **0.94** | **0.90** | **0.82** |

The 0.94 is not a win: the ranges overlap, and Gthulhu's p99 was higher than EEVDF's in 3 of 5 repetitions. A later session with the same setup gave 0.99.

### The same comparison with less emulator noise

With 4 vCPUs on 4 host CPUs, the emulator itself was short of CPU time (see below), which hides small differences. We added a session with 3 vCPUs and 6 batch processes, so that one host CPU stayed free. It is less favourable to Gthulhu.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, **3 vCPUs**, guest kernel 7.0.0-56-generic, 25 of 25 runs valid):*

| | p50 ms | p99 ms | p99.9 ms | Batch units/s |
|---|---:|---:|---:|---:|
| No batch, EEVDF | 3.61 [3.20, 3.97] | 5.41 [4.97, 5.86] | 7.15 [6.07, 7.73] | – |
| Batch, EEVDF with Kubernetes weights | 2.67 [2.51, 3.17] | 5.04 [4.69, 5.56] | 7.61 [6.55, 14.8] | 2,373 [1,870, 2,493] |
| Batch, Gthulhu, policy off | 4.68 [4.54, 4.90] | 10.7 [10.2, 11.0] | 14.5 [14.1, 15.5] | 1,949 [1,846, 2,131] |
| Batch, Gthulhu, policy on, before the fix | 2.79 [2.70, 3.45] | 5.55 [5.04, 12.8] | 12.8 [12.6, 25.3] | 1,942 [1,625, 2,170] |
| Batch, Gthulhu, policy on, with the fix | 2.99 [2.71, 3.54] | 5.44 [5.21, 5.84] | 7.65 [6.79, 8.57] | 1,860 [1,686, 2,062] |
| **EEVDF → Gthulhu with the fix** | **1.12** | **1.08** | **1.01** | **0.78** |

**Gthulhu with the fix still loses to EEVDF here.** Its p50 was higher in all 5 repetitions, its p99 equal or higher in all 5, and it got less batch work done in all 5. The fix mattered most for p99.9.

### After the port: parity, not a win

We ported the fix to the current qumun and tried five more changes, each measured with the same workload. Two survived, and both are in [Gthulhu/qumun#33](https://github.com/Gthulhu/qumun/pull/33):

- **No idle polling.** In kernel mode, the Gthulhu process no longer wakes up 100 times a second for a queue that is never used. Its CPU use fell from 10-15% of one CPU to about 3%.
- **Full slices for batch work.** While a policy is active, CPU-bound tasks are switched less often. Boosted threads preempt them anyway.

We ran three sessions in each of two guests, 15 repetitions of 60 s per build and guest. The table has the ratio of medians to EEVDF with Kubernetes weights, and in how many repetitions Gthulhu was better. For latency, below 1 is better; for throughput, above 1 is better.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, guest kernel 7.0.0-56-generic, all runs valid):*

| EEVDF → Gthulhu, policy on | p50 | p99 | p99.9 | Batch throughput |
|---|---:|---:|---:|---:|
| 3 vCPUs, before the fix | 1.05 (1/15) | 1.02 (4/15) | 2.08 (4/15) | 0.92 (0/15) |
| 3 vCPUs, ported fix | 1.04 (3/15) | 0.98 (7/15) | 0.93 (8/15) | 0.92 (3/15) |
| **3 vCPUs, fix and both changes** | **1.05** (1/15) | **0.97** (6/15) | **0.95** (10/15) | **1.00** (8/15) |
| 4 vCPUs, before the fix | 1.12 (1/15) | 2.02 (1/15) | 2.86 (0/15) | 0.88 (0/15) |
| 4 vCPUs, ported fix | 1.07 (5/15) | 1.03 (8/15) | 0.90 (12/15) | 0.86 (3/15) |
| **4 vCPUs, fix and both changes** | **1.05** (5/15) | **0.98** (9/15) | **0.83** (13/15) | **0.97** (9/15) |

**The 0.83 is not a win either.** Before measuring, we decided that a win needs a median p99.9 at least 10% lower and at least 4 of 5 repetitions better, in both guests. No session met that. With 4 vCPUs the ratio was 0.51, then 0.81, then 1.03. Gthulhu also stays about 5% behind at the median. Batch throughput could not become a win here: EEVDF lost only about 2% of the machine to idle time and overhead.

The longer batch slices have a price. While a policy is active, an interactive thread *without* a boost had a 15% higher p99 in the same emulated setup.

### Why the policy hurt

We traced `sched_switch` and `sched_waking` and split each slow request into waiting to start, being interrupted, and running.

**Scheduler defects, which exist on real hardware too:**

1. **A boosted thread that outlived its slice gave way to batch work.** At the end of a slice the kernel asks Gthulhu for the next task before it queues the old one again ([kernel](https://github.com/torvalds/linux/blob/v7.0/kernel/sched/ext.c#L2248)). Gthulhu handed over a batch process ([`goland_dispatch`](https://github.com/Gthulhu/qumun/blob/41cb93f/ebpf/main.go#L1329)), and the boosted thread, still recorded as the one running, then queued behind it without preempting ([`handlePriorityTask`](https://github.com/Gthulhu/qumun/blob/41cb93f/ebpf/main.go#L806)). In the traces, threads were interrupted after 5.8 ms, just past the 5 ms slice, for a median of 5 ms. This compounds: a thread with a backlog never sleeps, so it got about half a CPU just when it had to catch up. One short stall took 3.6 seconds to clear.
2. **Boosted threads never moved to another CPU while the machine was busy.** With no idle CPU, a boosted thread always went back to its last one ([`handlePriorityTask`](https://github.com/Gthulhu/qumun/blob/41cb93f/ebpf/main.go#L791)), even if the other boosted thread ran there and batch work ran elsewhere. In 3 of 13 instrumented runs of the old build, both threads shared one CPU from start to end; in the worst, p99 was 63 ms.

A test shows both without any latency measurement. On two kernels, the old build interrupts a boosted thread 77 to 79 times in 20 bursts and leaves two boosted threads on one CPU in 100 of 100 rounds. The fixed build: 2 and 0. A longer policy slice avoids the first defect but not the second.

**Effects of the emulator, which hit EEVDF as well:**

- **Late timers.** With 4 vCPUs, 1% of timers fired about 6 ms late, because QEMU's main thread waited for a host CPU. With 3 vCPUs it was under 1 ms, and the p99 of EEVDF fell from about 10 to 6 ms. These two checks were short traced runs.
- **Uneven speed.** In the 60-second traces, 5 to 6% of requests under EEVDF, and 5 to 10% under Gthulhu, needed more than 5 ms of CPU time for their 2 ms of work. EEVDF tolerated that. In Gthulhu each one ran into the first defect, so **the emulator made a real defect look much worse than it would on a quiet machine**.

**Limits of the experiment:**

- **There was little left to improve.** In the quieter session, EEVDF with Kubernetes weights had about the same p99 with batch as without. No scheduler can beat that; it can only match it. This workload can show harm, but hardly a benefit.
- Each p99.9 rests on 12 requests per repetition.

We also ruled out some suspects. The log shows priorities set once and not lost. cgroup weights are ignored with and without the policy, so they do not explain the difference between the two. The non-preemptive boost (priority 10) had a p99 of 11.6 to 12.7 ms, about the same as no policy.

**Not the cause: the inverted controller.** Gthulhu's optional runtime controller changes priorities in the wrong direction: it assumes that a higher number is stronger, while the scheduler treats lower as stronger ([#206](https://github.com/Gthulhu/Gthulhu/issues/206)). Our runs do not use the controller; every boosted thread had a fixed level of 1, which is the strong end. We still tested it, with fixed levels on the old build and 5 repetitions of the same workload.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 4 vCPUs, guest kernel 7.0.0-56-generic, 40 of 40 runs valid):*

| | p50 ms | p99 ms |
|---|---:|---:|
| EEVDF with Kubernetes weights | 3.52 [3.18, 3.93] | 10.1 [9.14, 11.0] |
| Policy off | 5.25 [4.84, 5.84] | 13.7 [12.1, 17.3] |
| Level 1, before the fix (our policy) | 4.26 [3.70, 4.71] | 40.0 [25.3, 503] |
| Level 9, before the fix | 3.63 [2.98, 7.12] | 20.6 [15.7, 55.2] |
| Level 10, before the fix | 5.22 [4.66, 5.89] | 12.3 [11.0, 15.7] |
| Level 12, before the fix | 5.16 [4.60, 5.55] | 13.0 [11.1, 14.8] |
| Level 20, before the fix | 5.03 [4.74, 5.27] | 12.8 [11.1, 13.2] |
| Level 1, with the fix | 3.95 [3.23, 4.20] | 10.0 [8.49, 10.7] |

Levels 10 to 20 avoid the long tail only because they do almost nothing here: they match "policy off". Levels 1 and 9 help the median and then run into the two defects. With those fixed, the same level 1 matches EEVDF at p99.

### What it would take to beat EEVDF

Fixing defects is not enough. From the code and the measurements:

- **Lower overhead.** With the first fix, Gthulhu's BPF programs used about 4.6% of the emulated machine and its Go process about 5%. The Go process is now mostly idle. Boosted threads still take 1.5 to 1.9 times as long as under EEVDF to start running, at the median. Looking up priorities in per-task storage instead of hash maps is an untested next step. On real hardware the shares will differ.
- **Preemption without a policy.** Unboosted tasks wait in one shared queue and never preempt. EEVDF can preempt when a more urgent task wakes. That is why p99 with the policy off was 2.1 times that of EEVDF.
- **Support for `cpu.weight`.** EEVDF knows from the Pod's CPU request that the service matters more. Gthulhu needed a policy to learn the same. We have built this since, and it did not beat EEVDF either: see [below](#with-support-for-cpuweight).
- **Workloads that EEVDF handles badly.** A custom scheduler needs a case where weights are not enough, such as more boosted threads than CPUs, or knowledge that the kernel lacks. [A later post](deadline-threads.md) shows one, threads with and without a deadline in the same process, but there `SCHED_FIFO` does as well as Gthulhu or better.

### With support for `cpu.weight`

[Gthulhu/qumun#34](https://github.com/Gthulhu/qumun/pull/34) makes kernel mode divide the CPUs by `cpu.weight`, so a Pod's CPU request counts again. It also lets a waking thread preempt one with less than half its weight, without any policy. It is not merged. We ran the same workload again, 5 repetitions in each of two guests, with the rule fixed beforehand. The table shows the change against EEVDF with Kubernetes weights. For latency, negative is better for Gthulhu; for throughput, positive.

*QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, guest kernel 7.0.0-56-generic, 40 of 40 runs valid):*

| Against EEVDF with weights, 3 / 4 vCPUs | p50 | p99 | p99.9 | Batch throughput |
|---|---:|---:|---:|---:|
| Gthulhu, no policy | +9% / +15% | +12% / +7% | −21% / +1% | −1% / −4% |
| Gthulhu, policy on | +10% / +7% | +5% / +6% | −22% / +3% | −2% / −3% |

**Without a policy, Gthulhu is now close to EEVDF.** In an earlier round with the old build in the same session, the p99 without a policy was 2.1 and 1.3 times that of EEVDF, and weight support removed 50% and 25% of it. It is still not better than EEVDF: with 3 vCPUs p99 is worse by our rule, with 4 it is a tie.

**With a policy it is still parity at best.** p99 is a tie, but it was higher than under EEVDF in 9 of 10 repetitions, and so was p50 in all 10. Both rounds [are published](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261228-cpu-weight-2).

**A further round is again a tie.** With rules for threads of equal weight, p99 changed by +2% / −8% against EEVDF with a policy and by −17% / +5% without, and batch throughput by −1% / −5% and 0% / −4%. User mode now honours `cpu.weight` as well: its p99 fell by 88% to 97%, but it is still 11% to 43% higher than under EEVDF, with 17% to 30% less batch throughput. *QEMU TCG emulated environment, relative comparison only — absolute values are not bare-metal measurements (QEMU 8.2.2, 3 / 4 vCPUs, guest kernel 7.0.0-56-generic).* [All results](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/kits/third-round.md).

How far to trust this: emulation changes the relative cost of scheduler code, interrupts and application work, so even the ratios may differ on real hardware. The default bare-metal load has requests of 0.2 ms, far below the slice, so the first defect should rarely show there, and the second may. The fix has not been timed in user mode, where the slice problem remains. It also has a price: a boosted thread that never sleeps now leaves a task pinned to the same CPU about 2% of it instead of 32%.

The raw data ([first session](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227), [with the fix](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227-fix), [3 vCPUs](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227-fix-3cpu), [priority levels](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227-levels), [after the port](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227-improvements)), the [traces and sweeps behind the diagnosis](https://github.com/Gthulhu/Gthulhu/tree/main/docs/blog/kits/colocation/emulated-20261227-diagnosis) and the [commands](https://github.com/Gthulhu/Gthulhu/blob/main/docs/blog/measurement-runbook.md#8-functional-verification-via-virtme-ng) are in the main repository.

## What to know before trying this

- **CPU requests and limits stop working on that node.** The released Gthulhu does not implement the kernel's cgroup callbacks for CPU weight and bandwidth. While it is attached, requests lose their weight and limits are not enforced; `cpuset` still works. Without a policy, a batch Pod competes as an equal of your service. [Gthulhu/qumun#34](https://github.com/Gthulhu/qumun/pull/34), not merged, makes requests count in kernel mode. Limits stay unenforced.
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
