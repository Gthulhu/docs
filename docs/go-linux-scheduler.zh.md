# 用 Go 重寫整個 Linux Scheduler：Gthulhu 與 Qumun 的 User Space 與 eBPF

!!! note
    Author: [Ian Chen](https://www.linkedin.com/in/ian-chen-88b70b1aa/)<br>
    Date: 2026/12/02

從 Linux 6.12 開始，`sched_ext` 讓我們可以把 CPU 排程器寫成 BPF 程式載入 Kernel，而不必修改 Kernel 本身。目前大多數的 `sched_ext` 排程器，都是以 C 撰寫 BPF 程式，再搭配 C 或 Rust 撰寫的 User Space 元件，[scx](https://github.com/sched-ext/scx) 專案中的排程器就是如此。

[Gthulhu](https://github.com/Gthulhu/Gthulhu) 的出發點不太一樣：我們希望讓開發者可以用 Go 寫 Linux 排程器。排程策略跑在 User Space 的 Go 程式裡，再透過我們的排程器框架 [Qumun](https://github.com/Gthulhu/qumun) 與 Kernel 溝通。不過，其中一直有一塊不是 Go：Qumun 的 BPF 程式。這份兩千多行的 C 程式負責把 Runnable Task 送到 User Space，再把 Go 做出的決策派發回 Kernel。

這週我們把這份程式改寫成 Go，現在排程器的兩半都是 Go 了。本文會完整介紹 User Space 與 BPF 兩部分的設計，並說明要把 Go 編譯成 Kernel 願意載入的 BPF 排程器，需要克服哪些問題。先說結論：Go 的語法從來不是障礙，真正的工作在於那些 C 與 BPF 生態系視為理所當然、而 Go 與 TinyGo 卻有不同做法的慣例。

## User Space 排程器如何與 sched_ext 合作

`sched_ext` 排程器本身是一個 `struct_ops` Map，也就是一張 Kernel 在排程事件發生時會呼叫的 Callback 表：Task 被喚醒時，`select_cpu` 替它挑一顆 CPU；Task 變成 Runnable 時呼叫 `enqueue`；CPU 需要工作時呼叫 `dispatch`；`running`、`stopping`、`tick` 等 Callback 則回報 Task 的執行狀況。排程器會把 Task 放進 Dispatch Queue（DSQ），CPU 再從 DSQ 取出下一個要執行的 Task。

Qumun 採用 `scx_rustland_core` 的 User Space 排程模型，它的 BPF 部分最初也是以此為基礎。BPF Callback 只做最少的事：Task 變成 Runnable 時，BPF 把它送到 User Space；等 User Space 決定好這個 Task 該在何時、在哪裡執行，BPF 再把它派發出去。排程策略本身，也就是下一個執行誰、執行多久、在哪顆 CPU 上執行，全部放在一般的 Go 程式裡，因此可以直接使用 Go 的函式庫、測試與工具鏈。

一個 Task 走過的路徑如下：

```mermaid
flowchart LR
  A["Task 變成 Runnable"] --> B["BPF enqueue"]
  B --> C["queued ring buffer"]
  C --> D["Go 排程迴圈"]
  D --> E["選擇 Task、Time Slice、CPU"]
  E --> F["dispatched user ring buffer"]
  F --> G["BPF dispatch"]
  G --> H["DSQ"]
  H --> I["CPU 執行 Task"]
```

圖中每個箭頭都是 Kernel 與 User Space 之間的一次交接，這個設計大部分的工程心力也都花在這裡。

## User Space 的部分

Qumun 的 Go 套件 `goland_core` 負責載入 BPF 物件檔、Attach 排程器，並把兩個 Ring Buffer 包裝成一組精簡的 API。Gthulhu 的排程迴圈就建立在這組 API 上，簡化後大致如下：

```go
runtime.LockOSThread()
for {
	bpfModule.DrainQueuedTask()          // 從 queued ring buffer 讀出 Runnable Task
	t := bpfModule.SelectQueuedTask()    // 依照策略挑出下一個 Task
	if t == nil {
		bpfModule.BlockTilReadyForDequeue(ctx)
		continue
	}
	task := core.NewDispatchedTask(t)
	task.SliceNs = bpfModule.DetermineTimeSlice(t)
	_, task.Cpu = bpfModule.SelectCPU(t)
	bpfModule.DispatchTask(task)         // 透過 user ring buffer 把決策送回 BPF
}
```

預設策略以 Virtual Runtime 排程，給 Latency-Sensitive 的 Task 較早的 Deadline，並依照 CPU 拓撲挑選 CPU：先選閒置中的前一顆 CPU，其次是閒置的 SMT Sibling 或整顆 Core，再來是共用 L2 或 L3 Cache 的 CPU。排程策略以 Plugin 的形式存在，因此換一套排程演算法，只是換一個 Go 套件，而不是重寫一份 BPF 程式。

Gthulhu 在此之上加了一層 Kubernetes 整合。Manager 把使用者對 Workload 的排程意圖轉成各節點的策略，每個節點上的 Decision Maker 再把策略對應到實際的 Linux Thread。每條策略帶有 Priority 與 Time Slice，並以 Thread ID 為鍵、找不到時退回 Thread Group，因為 Linux 排程的單位是 Thread 而不是 Process。排程迴圈在挑選 Task 與決定 Time Slice 時，會參考這些策略。

User Space 部分真正困難的地方，最後證明是交接而不是策略。排程迴圈跑在鎖定的 OS Thread 上，Go Runtime 不會把它搬走；從 Go 呼叫 Qumun C Wrapper 時，走的是精簡的 `runtime.asmcgocall` Bridge 而不是標準 cgo，在 Microbenchmark 中每次呼叫約 21 ns，標準 cgo 則約 220 ns；排程迴圈也直接消費 queued ring buffer，而不經過另一個 Goroutine。配合 Dispatch 交接流程的修正，這些工作讓 Gthulhu 在 `schtest adaptive_priority` 測試的分數從 9.66 降到 0.19–0.22（通過門檻為 0.50），同環境下 `scx_rustland` 為 0.16。這些測試使用的是 C 版本的 BPF 程式，細節可參考 [Gthulhu Go User-Space Scheduler 最佳化實錄](userspace-scheduler-optimization.md)。

## BPF 的部分：為什麼 Go 不能直接編譯成 eBPF

以 C 撰寫的 eBPF 程式，會由 clang 編譯成 LLVM IR，再交給 LLVM 的 BPF 後端產生 ELF 物件檔。物件檔除了 BPF 指令，還帶有 BTF，也就是型別資訊：libbpf 用它來依照執行中的 Kernel 重新計算欄位存取的位置（CO-RE），Verifier 則用它來檢查程式。

Go 官方編譯器有自己的後端，直接產生機器碼而不經過 LLVM，因此接不上 BPF 後端。[TinyGo](https://tinygo.org) 則可以：它是建立在 LLVM 之上的 Go 編譯器，輸出可以停在 LLVM IR；而且 TinyGo 原本就是為微控制器設計的，Runtime 很小，也能在沒有 Garbage Collector 與 Goroutine 的環境下運作。

TinyGo 本身沒有 BPF Target。由 Kyle Seneker 開發的 [tinybpf](https://github.com/kyleseneker/tinybpf) 補上了這一段：它接手 TinyGo 產生的 IR，把它改寫成 LLVM BPF 後端與 Verifier 都能接受的 IR。

```mermaid
flowchart LR
  A["main.go"] -->|TinyGo| B["LLVM IR"]
  B -->|tinybpf passes| C["BPF-ready IR"]
  C -->|"llvm-link, opt, llc"| D["main.bpf.o"]
  D -->|libbpf| E["Kernel Verifier"]
```

tinybpf 的 Pass 會移除 BPF 無法執行的 Go Runtime 呼叫、把函式放進對應的 Program Section、把沒有函式本體的 `bpfKfunc...` 宣告轉成帶有 Kernel BTF 原型的 kfunc Extern、把 Map 變數轉成帶有 BTF 的 `.maps` 定義，並把 `bpfCore...` Struct 的欄位存取改寫成讓 CO-RE 生效的 Intrinsic。上游 tinybpf 最近加入了 `struct_ops` 支援，這正是能寫出 `sched_ext` 排程器的關鍵。在這個基礎上，我們的 [fork](https://github.com/Gthulhu/tinybpf) 補上了 Qumun 需要的功能：以 Kernel BTF 宣告 kfunc、`bpf.KsymExists`、Sleepable `struct_ops`、帶 kptr 的 Typed Map、`bpf.Callback`、Kernel 變數，以及數個 CO-RE 與 BTF 的修正。

## 以 Go 撰寫的 BPF 長什麼樣子

Kernel 的 Struct 宣告成名稱以 `bpfCore` 開頭的 Go Struct。tinybpf 會在 BTF 中把它命名為 `task_struct`，欄位則轉成 `nr_cpus_allowed` 這類名稱，因此 libbpf 可以和執行中的 Kernel 配對：

```go
type bpfCoreTaskStruct struct {
	Pid               int32
	Tgid              int32
	Flags             uint32
	Comm              [taskCommLen]byte
	NrCpusAllowed     int32
	CpusPtr           unsafe.Pointer // const struct cpumask *
	MigrationDisabled uint16
	Scx               bpfCoreSchedExtEntity
}
```

kfunc 則是宣告成沒有函式本體的 Go 函式：

```go
func bpfKfuncScxBpfKickCpu(cpu int32, flags uint64)
func bpfKfuncBpfCpumaskTestCpu(cpu uint32, mask unsafe.Pointer) bool
```

Callback 就是一般的 Go 函式，以下是 `select_cpu` 的開頭：

```go
func goland_select_cpu(ctx unsafe.Pointer) int32 {
	args := (*selectCPUArgs)(ctx)
	p, prevCPU, wakeFlags := args.P, args.PrevCPU, args.WakeFlags
	thisCPU := int32(bpf.GetSmpProcessorID())
	thisAllowed := bpfKfuncBpfCpumaskTestCpu(uint32(thisCPU), p.CpusPtr)

	// Use a CPU the task can run on: prev_cpu, else the waker's, else the first allowed.
	if !bpfKfuncBpfCpumaskTestCpu(uint32(prevCPU), p.CpusPtr) {
		if thisAllowed {
			prevCPU = thisCPU
		} else {
			prevCPU = int32(bpfKfuncBpfCpumaskFirst(p.CpusPtr))
		}
	}
	// ...
}
```

排程器本身是一個 `sched_ext_ops` 值，欄位就是這些函式，libbpf 會把它當成 `struct_ops` Map Attach 上去：

```go
var goland = bpfCoreSchedExtOps{
	SelectCpu: goland_select_cpu,
	Enqueue:   goland_enqueue,
	Dispatch:  goland_dispatch,
	// ...
}
```

`go tool tinybpf build .` 會產出 `main.bpf.o`。它沿用 C 版本物件檔的 Map、Program 與變數名稱及 Layout，因此 Qumun 的 libbpf Skeleton、C Wrapper 與 Go 的 User Space 部分都不需要修改。2,167 行的 `main.bpf.c`，改寫成 [`ebpf/main.go`](https://github.com/Gthulhu/qumun/blob/main/ebpf/main.go) 中 1,787 行的 Go。除了把策略交給 User Space 的模式，Go 版本的 BPF 也保留了 Qumun 的 Kernel Mode：由 BPF 自行依照 Deadline 排程所有 Task，做法與 `scx_bpfland` 相同。

## Go 與 C 的分歧

物件檔第一次就編譯成功了，但要讓 Kernel 載入，還需要四個修正，而且沒有一個是排程邏輯的錯誤，每一個都來自 C 工具鏈默默遵守的某項慣例。每個問題的完整經過，可以參考[告別 main.bpf.c](go-ebpf-tinybpf.md)。

**Format String 必須可寫。** Verifier 第一個拒絕的是 `select_cpu`：

```
243: (85) call scx_bpf_error_bstr#140667
write into map forbidden, value_size=412 off=52 size=1
```

`scx_bpf_error_bstr` 的參數是 `char *fmt` 而不是 `const char *`，所以 Verifier 要求那塊記憶體必須可寫。TinyGo 卻把字串常數放在唯讀的 `.rodata.str1.1`。scx 的 C 巨集 `scx_bpf_error()` 是以 `static char ___fmt[]` 宣告 Format String，讓它落在 `.data`，因此避開了這個問題。Go 版本現在把每個 Format String 放進可寫的 `.data.fmt` 變數。出錯的呼叫位在一條實際上不會執行的邊界檢查路徑上，但 Verifier 會檢查每一條路徑。

**Kernel 的 Enum 需要對應的 Local Enum。** 接著是 `exit` Callback 失敗：

```
failed to resolve CO-RE relocation <byte_off> [163] struct scx_exit_info.kind (0:0 @ offset 0)
```

在 Kernel 中，`scx_exit_info.kind` 的型別是 `enum scx_exit_kind`，而 libbpf 只會把 Enum 欄位和同名的 Local Enum 配對。Go 沒有 C 的 Enum，所以這個欄位原本是 `int32`。現在 tinybpf 會把以 Enum 命名的整數型別，例如 `type bpfCoreScxExitKind int32`，在 BTF 中描述成那個 Enum。我們以 `bpftool gen min_core_btf` 搭配由 scx `vmlinux.h` 編譯出的 BTF，離線檢查了所有 Relocation：修正前，101 個 Relocation 中只有這一個無法配對；修正後全部都能配對。

**函式型別需要回傳型別。** 改用 LLVM 23 後，`llc` 在 `DebugHandlerBase::beginFunction` 中 Crash。我們在 CI Runner 上逐步縮小 Debug Info 的範圍後發現，TinyGo 描述函式型別時只列出參數，也就是 `!DISubroutineType(types: !{params...})`，而 LLVM 會把第一個元素當成回傳型別。結果每個 Go 函式的 BTF `FUNC_PROTO` 都錯了一格：`replaceCpumask(slot)` 被描述成 `struct bpf_cpumask *(void)`。LLVM 22 只是默默產生錯誤的 BTF；LLVM 23 則在最佳化把函式標記為 `DW_CC_nocall` 後讀超出陣列範圍。tinybpf 新增了一個 Pass，依照函式在 IR 中的簽名補上回傳型別。

**資料 Layout 必須符合 User Space 的讀法。** 排程器終於載入並開始執行，但統計數字看起來不對：`nr_running` 像是一個 Timestamp，Exit Kind 則是 `1635151433`，也就是 `0x61766E49`，ASCII 的 `"Inva"`，正好是 `"Invalid cpu: %d"` 的開頭。Qumun 的 User Space 會依照 C 版本物件檔的 Layout，從 Offset 0 直接解碼 `.bss` 與 `.data`。TinyGo 依照 Go 的宣告順序排列變數，又刪掉了一個沒有任何 BPF 程式使用的計數器，導致後面的欄位全部錯位；新增的 Format String 也被排在 `.data` 中 Exit Info 的前面。依照 C 版本物件檔的順序宣告變數、保留那個未使用的計數器，並把 Format String 移到獨立的 Section 之後，`.bss` 的 21 個 Offset 與 C 版本完全一致。

## 限制

用 Go 寫 BPF，實際上只能使用 Go 的一個很小的子集：不能配置 Heap、不能使用 Goroutine 與 Interface、迴圈必須有界，Stack 也只有 512 bytes，所以程式讀起來更像是用 Go 語法寫的 C，而不是一般的 Go。編譯時除了 Clang（C Wrapper 與監控用 BPF 程式仍然使用它），還需要 TinyGo 0.44 與 LLVM 22 以上版本，安裝方式請見[安裝指南](installation.md#tinygo-llvm-22)。

我們還沒有比較 Go 版本與 C 版本 BPF 的效能。兩者產生的指令不同，上面提到的 `adaptive_priority` 數字也來自 C 版本，不應視為 Go 版本的結果。

## 結論

經過這次改寫，Gthulhu 的排程器從上到下都是 Go：User Space 的排程策略與 Kubernetes 整合，以及 BPF 中的 `sched_ext` Callback。一套語言與一套工具鏈涵蓋整個排程器，`go vet`、`gofmt`、Go Module 與 Go 的測試，都能直接用在 BPF 的部分。

這次遷移讓我們學到的是：把 Go 編譯成 BPF 其實是容易的部分。要讓 Go 寫的排程器真正被載入，必須滿足 Verifier 的記憶體規則、CO-RE 的型別配對規則、LLVM 對 Debug Info 的假設，以及既有 User Space 所依賴的資料 Layout，而這些在 C 裡都是自然而然就成立的事。這些知識現在大多收進了 tinybpf，下一個用 Go 寫的 BPF 程式不必再重新踩一次。我們希望這能讓 Go 開發者更容易踏入 `sched_ext` 與 eBPF 的世界，也計畫把我們對 tinybpf 的修改貢獻回上游。

## 關於作者

Ian Chen 是一名專注於 5G 與 Cloud Native 架構的開源開發者，也是 Gthulhu 專案的發起人，同時是 free5GC 的主要貢獻者之一。

## 相關連結

- [Gthulhu](https://github.com/Gthulhu/Gthulhu)
- [Qumun](https://github.com/Gthulhu/qumun) 與 [Go 版本的 BPF 排程器](https://github.com/Gthulhu/qumun/blob/main/ebpf/main.go)
- [tinybpf](https://github.com/kyleseneker/tinybpf) 與 [Gthulhu 的 fork](https://github.com/Gthulhu/tinybpf)
- [Qumun：以 Go 改寫 BPF 排程器（qumun#26）](https://github.com/Gthulhu/qumun/pull/26)
- [Gthulhu：編譯 Go 版本的 BPF 排程器（Gthulhu#162）](https://github.com/Gthulhu/Gthulhu/pull/162)
- [`sched_ext` / scx](https://github.com/sched-ext/scx)
- [TinyGo](https://tinygo.org)
