# Blog

Technical articles, experiments, and project notes from the Gthulhu community.

<div class="grid cards" markdown>

-   :material-server:{ .lg .middle } **Batch Jobs Next to a Latency-Sensitive Service: What a sched_ext Scheduler Changes**

    ---

    Draft. A reproducible co-location experiment that reports tail latency and batch throughput together, against EEVDF with Kubernetes weights and `cpu.idle`.

    [:octicons-arrow-right-24: Read article](colocation-tail-latency.md)

-   :material-chip:{ .lg .middle } **Your GPU Is Waiting for a CPU Thread: Scheduling the Host Side of LLM Serving**

    ---

    Draft. How late does the engine thread run when the CPUs are busy, and what does boosting only that thread change?

    [:octicons-arrow-right-24: Read article](llm-serving-host-cpu.md)

-   :material-radio-tower:{ .lg .middle } **Sharing Cores with a 5G User Plane: Where a sched_ext Scheduler Helps, and Where It Cannot**

    ---

    Draft. Which UPF data paths a CPU scheduler can influence, and an experiment for the one it can.

    [:octicons-arrow-right-24: Read article](upf-shared-cores.md)

-   :material-timer-outline:{ .lg .middle } **Threads with a Deadline: What Pod Weights Cannot Express**

    ---

    Draft. A game server, a video encoder and RocksDB, compared with Kubernetes weights, `nice` and `SCHED_FIFO`.

    [:octicons-arrow-right-24: Read article](deadline-threads.md)

-   :material-language-go:{ .lg .middle } **Goodbye main.bpf.c: Writing a sched_ext Scheduler in Go**

    ---

    How Qumun's BPF scheduler moved from C to Go with TinyGo and tinybpf, and four pitfalls along the way: read-only strings, enums, function types, and data layout.

    [:octicons-arrow-right-24: Read article](go-ebpf-tinybpf.md)

-   :material-gauge:{ .lg .middle } **Fine-Tuning Gthulhu's Go User-Space Scheduler**

    ---

    How we traced stalled tasks and slow wakeups to ring-buffer handoffs, BPF dispatch ordering, Go runtime crossings, and CPU yielding—then passed the `adaptive_priority` benchmark.

    [:octicons-arrow-right-24: Read article](userspace-scheduler-optimization.md)


-   :material-brain:{ .lg .middle } **When Does CPU Scheduling Help AI Inference?**

    ---

    What our vLLM and DGX Spark experiments actually show about CPU contention, static pinning, `sched_ext`, and when host scheduling becomes part of the AI inference critical path.

    [:octicons-arrow-right-24: Read article](vllm-cpu-pressure.md)

-   :material-shield-lock:{ .lg .middle } **Hardening Gthulhu Network Security with Istio Ambient Mode**

    ---

    Reduce the blast radius of privileged scheduler components with Kubernetes NetworkPolicy, Istio Ambient, Waypoint, Gateway API, and L7 authorization.

    [:octicons-arrow-right-24: Read article](istio.md)

-   :material-network:{ .lg .middle } **Improving Network Performance with Custom eBPF-based Schedulers**

    ---

    An early Gthulhu case study on using eBPF-based CPU scheduling to improve networking workloads. Published on the free5GC community blog.

    [:octicons-arrow-right-24: Read on free5GC](https://free5gc.org/blog/20250726/index.en/)

-   :material-access-point-network:{ .lg .middle } **Implementing GTP-driven Automatic Scheduling Optimization with eBPF-based Scheduler**

    ---

    Explore how GTP-aware signals can drive automatic runtime scheduling decisions for 5G packet-processing workloads. Published on the free5GC community blog.

    [:octicons-arrow-right-24: Read on free5GC](https://free5gc.org/blog/20251126/20251126/)

</div>

## What we write about

Gthulhu sits between Kubernetes resource allocation and Linux task execution, so most articles focus on practical questions around:

- Linux `sched_ext` and eBPF scheduling;
- Kubernetes workload and topology awareness;
- AI / GPU inference host-side scheduling;
- networking and packet-processing workloads;
- runtime observability and scheduling policy;
- security and production hardening.

New experiments and project notes will be added here rather than making the top-level **Blog** navigation point directly to a single external article.
