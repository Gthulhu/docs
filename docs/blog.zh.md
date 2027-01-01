# 文章

Gthulhu 社群的技術文章、實驗紀錄與專案筆記。

<div class="grid cards" markdown>

-   :material-server:{ .lg .middle } **批次工作與延遲敏感服務共用節點：sched_ext Scheduler 能改變什麼？**

    ---

    草稿（英文）。可重現的 co-location 實驗，同時呈現 tail latency 與批次吞吐量，並與使用 Kubernetes 權重及 `cpu.idle` 的 EEVDF 比較。

    [:octicons-arrow-right-24: 閱讀文章](colocation-tail-latency.md)

-   :material-chip:{ .lg .middle } **GPU 正在等一條 CPU 執行緒：LLM 推論服務的 Host 端排程**

    ---

    草稿（英文）。CPU 忙碌時 engine 執行緒會延遲多久？只提高該執行緒的優先權會帶來什麼改變？

    [:octicons-arrow-right-24: 閱讀文章](llm-serving-host-cpu.md)

-   :material-radio-tower:{ .lg .middle } **5G User Plane 與其他工作共用 CPU 核心：sched_ext Scheduler 的適用範圍與限制**

    ---

    草稿（英文）。說明 CPU Scheduler 能影響哪些 UPF data path，並針對適用情境設計實驗。

    [:octicons-arrow-right-24: 閱讀文章](upf-shared-cores.md)

-   :material-timer-outline:{ .lg .middle } **有 Deadline 的執行緒：Pod 權重無法表達的事**

    ---

    草稿（英文）。以遊戲伺服器、影片編碼器與 RocksDB 為例，和 Kubernetes 權重、`nice` 及 `SCHED_FIFO` 比較。

    [:octicons-arrow-right-24: 閱讀文章](deadline-threads.md)

-   :material-language-go:{ .lg .middle } **告別 main.bpf.c：使用 TinyGo 與 tinybpf 以 Go 撰寫 sched_ext Scheduler**

    ---

    記錄 Qumun 的 BPF Scheduler 從 C 遷移到 Go 的過程，以及唯讀字串、Enum、函式型別與資料 Layout 四個踩坑經驗。

    [:octicons-arrow-right-24: 閱讀文章](go-ebpf-tinybpf.md)

-   :material-gauge:{ .lg .middle } **Gthulhu Go User-Space Scheduler 最佳化實錄：真正的瓶頸不只在排程演算法**

    ---

    從 runnable task stall、ring buffer 交接、BPF dispatch 順序與 Go runtime 開銷切入，說明如何最佳化 user-space scheduler，並通過 `adaptive_priority` 測試。

    [:octicons-arrow-right-24: 閱讀文章](userspace-scheduler-optimization.md)


-   :material-brain:{ .lg .middle } **什麼情況下 CPU 排程能改善 AI 推論？**

    ---

    整理 vLLM 與 DGX Spark 實驗，分析 CPU contention、static pinning、`sched_ext`，以及 host scheduling 何時會真正進入 AI inference critical path。

    [:octicons-arrow-right-24: 閱讀文章](vllm-cpu-pressure.md)

-   :material-shield-lock:{ .lg .middle } **使用 Istio Ambient Mode 強化 Gthulhu 網路安全**

    ---

    使用 Kubernetes NetworkPolicy、Istio Ambient、Waypoint、Gateway API 與 L7 Authorization 降低高權限 scheduler 元件的 blast radius。

    [:octicons-arrow-right-24: 閱讀文章](istio.md)

-   :material-network:{ .lg .middle } **使用自訂 eBPF Scheduler 改善網路效能**

    ---

    Gthulhu 早期案例：以 eBPF CPU scheduling 改善 networking workload。文章發布於 free5GC 社群 Blog。

    [:octicons-arrow-right-24: 前往 free5GC](https://free5gc.org/blog/20250726/index.en/)

-   :material-access-point-network:{ .lg .middle } **使用 GTP 訊號自動最佳化 eBPF 排程**

    ---

    探討如何利用 GTP-aware signals 動態調整 5G packet-processing workload 的 runtime scheduling。

    [:octicons-arrow-right-24: 前往 free5GC](https://free5gc.org/blog/20251126/20251126/)

</div>

## 我們會寫什麼

Gthulhu 位於 Kubernetes resource allocation 與 Linux task execution 之間，因此文章主要聚焦在：

- Linux `sched_ext` 與 eBPF scheduling；
- Kubernetes workload / topology awareness；
- AI / GPU inference 的 host-side scheduling；
- networking 與 packet-processing workload；
- runtime observability 與 scheduling policy；
- security 與 production hardening。

後續的新實驗與專案筆記都會集中到這個 Blog index，而不是讓頂層 **Blog** 直接跳到某一篇外部文章。
