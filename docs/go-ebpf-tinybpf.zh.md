# 告別 main.bpf.c：使用 TinyGo 與 tinybpf 以 Go 撰寫 sched_ext Scheduler

!!! note
    Author: [Ian Chen](https://www.linkedin.com/in/ian-chen-88b70b1aa/)<br>
    Date: 2026/12/01

Gthulhu 從一開始就希望讓開發者可以「用 Go 寫 Linux Scheduler」。排程策略跑在 User Space 的 Go 程式裡，透過 [Qumun](https://github.com/Gthulhu/qumun) 與 Kernel 的 `sched_ext` 溝通。

不過，一直有一塊拼圖不是 Go：Qumun 的 BPF 程式 `main.bpf.c`。這份兩千多行的 C 程式負責把 Runnable Task 送到 User Space，再把 Go 做出的排程決策派發回 Kernel。只要想調整 BPF 端的行為，就得回到 C、`vmlinux.h` 與 clang 的世界。

筆者一直在想：既然整個專案都是 Go，BPF 程式有沒有機會也用 Go 寫？

這篇文章紀錄 Qumun 的 BPF Scheduler 從 C 遷移到 Go 的過程，以及過程中踩到的幾個有趣的坑 [[1]](#references)[[2]](#references)。

## 為什麼不能直接用 Go 寫 eBPF？

要回答這個問題，得先看 eBPF 程式是怎麼被編譯出來的。

以 C 撰寫的 eBPF 程式，是由 clang 編譯成 LLVM IR，再交給 LLVM 的 BPF 後端產生 ELF 物件檔。物件檔裡除了 BPF 指令，還有描述型別的 BTF，libbpf 載入時會用它來做 CO-RE relocation，Kernel 的 Verifier 也會用它來檢查程式。

問題在於，Go 官方的編譯器（gc）有自己的後端，直接產生機器碼，完全不經過 LLVM。因此，gc 沒有辦法接上 LLVM 的 BPF 後端。

這時候 [TinyGo](https://tinygo.org) 就派上用場了。TinyGo 是建立在 LLVM 之上的 Go 編譯器，它的輸出可以停在 LLVM IR。此外，TinyGo 原本就是為微控制器設計的，Runtime 非常精簡，也能在沒有 GC 與 Goroutine 的情況下運作，這和 BPF 極度受限的執行環境相當接近。

> 補充：TinyGo 本身並沒有 BPF Target。把 TinyGo 的輸出變成 Verifier 能接受的 BPF 物件檔，正是 tinybpf 要做的事。

## tinybpf：把 TinyGo 的 IR 變成 BPF

[tinybpf](https://github.com/Gthulhu/tinybpf) 是一個 Go → TinyGo → LLVM IR → BPF ELF 的編譯流程 [[3]](#references)。整體架構如下：

```mermaid
flowchart LR
  A["main.go"] -->|TinyGo| B["LLVM IR"]
  B -->|tinybpf passes| C["BPF-ready IR"]
  C -->|"llvm-link / opt / llc"| D["main.bpf.o"]
  D -->|libbpf| E["Kernel Verifier"]
```

*圖一：tinybpf 的編譯流程*

其中最關鍵的是中間那一段，tinybpf 會用一連串 Pass 改寫 TinyGo 產生的 IR：

- **移除 Go Runtime**：BPF 沒有 GC、沒有 Heap、也沒有 Goroutine Scheduler，TinyGo 塞進來的 Runtime 呼叫都必須清掉。
- **Section 與 Program 型別**：依照設定把函式放進 `struct_ops/...` 等 Section，讓 libbpf 知道它們是哪一種 BPF Program。
- **Helper 與 kfunc**：Go 裡宣告但沒有函式本體的 `bpfKfuncXxx` 會被改寫成 `.ksyms` 的 Extern，並從 Kernel BTF 取得函式原型。
- **Map**：`bpf.MapOf[K, V]` 這類全域變數會變成 `.maps` Section 中帶有 BTF 的 Map 定義。
- **CO-RE**：存取 `bpfCore` 開頭的 Struct 欄位時，會改寫成 LLVM 的 `preserve.access.index`，讓 libbpf 在載入時依照目標 Kernel 的 Struct Layout 重新計算 Offset。

tinybpf 源自 [kyleseneker/tinybpf](https://github.com/kyleseneker/tinybpf)。有趣的是，上游專案曾一度認為 `struct_ops` 與 Go 不相容，並把它從支援的 Program 型別中移除；後來作者又重新實作了 `struct_ops`，並以 cilium/ebpf 的 `sched_ext` 範例作為第一個 `struct_ops` 範例，這也讓用 Go 撰寫 `sched_ext` Scheduler 成為可能。在這個基礎上，為了讓 Qumun 能夠完整遷移，筆者在 Gthulhu 的 fork 中陸續補上了以 Kernel BTF 宣告 kfunc、`bpf.KsymExists`、Sleepable `struct_ops`、Typed Map、`bpf.Callback` 與 Kernel 變數等功能。

## 牛刀小試

先來看看用 Go 寫出來的 BPF 程式長什麼樣子。

Kernel 的 Struct 只要宣告成 `bpfCore` 開頭的 Go Struct，就能透過 CO-RE 存取：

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

tinybpf 會把型別名稱轉成 `task_struct`，欄位名稱轉成 `nr_cpus_allowed` 這樣的 snake_case，因此 libbpf 可以直接和 Kernel BTF 配對。

kfunc 則是宣告成沒有函式本體的 Go 函式：

```go
func bpfKfuncScxBpfKickCpu(cpu int32, flags uint64)
func bpfKfuncBpfCpumaskTestCpu(cpu uint32, mask unsafe.Pointer) bool
```

接著就能像一般 Go 程式一樣撰寫 `sched_ext` 的 Callback，例如 `select_cpu`：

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

最後，把所有 Callback 填進一個 `sched_ext_ops`，它就是 libbpf 會 Attach 的 `struct_ops` Map：

```go
var goland = bpfCoreSchedExtOps{
	SelectCpu: goland_select_cpu,
	Enqueue:   goland_enqueue,
	Dispatch:  goland_dispatch,
	// ...
}
```

編譯只需要一行指令：

```bash
cd qumun/ebpf
go tool tinybpf build .
```

產出的 `main.bpf.o` 和 clang 編出來的 C 版本格式相同，因此 libbpf、bpftool Skeleton 與 Qumun 的 Loader 都不需要修改。原本 2,167 行的 `main.bpf.c`，改寫成 1,787 行的 `main.go` [[2]](#references)。

## 踩坑實錄

編譯得過，不代表載入得了。

實際把 Go 版本的 Qumun 放到 `sched_ext` Kernel 上執行後，筆者遇到了幾個問題。有趣的是，這些問題幾乎都不是 Go 程式寫錯，而是 **Go 與 TinyGo 的慣例，和 C 與 BPF 生態系的期待不一致**。

### 坑一：字串常數是唯讀的

第一次載入時，Verifier 拒絕了 `select_cpu`：

```
243: (85) call scx_bpf_error_bstr#140667
write into map forbidden, value_size=412 off=52 size=1
```

`scx_bpf_error_bstr` 的第一個參數是 `char *fmt`，注意，它不是 `const`。因此 Verifier 會要求這塊記憶體必須可寫。

然而，TinyGo 會把 Go 的字串常數放進唯讀的 `.rodata.str1.1`。那麼，C 是怎麼避開這個問題的呢？原來，scx 的 `scx_bpf_error()` Macro 是用 `static char ___fmt[] = fmt;` 把字串放進可寫的 `.data`。

因此，Go 版本也比照辦理，讓每個 Format String 成為 `.data.fmt` 中的變數：

```go
//go:section .data.fmt
var fmtInvalidCPU = newScxFmt("Invalid cpu: %d")
```

> 補充：這個錯誤發生在 `cpuToDSQ` 中 `cpu >= 1024` 的檢查分支。即使這條路徑在執行時幾乎不可能走到，Verifier 仍然會檢查所有可能的路徑。

### 坑二：Go 沒有 C 的 enum

修好第一個問題後，`exit` Callback 接著失敗：

```
failed to resolve CO-RE relocation <byte_off> [163] struct scx_exit_info.kind (0:0 @ offset 0)
```

在 Kernel 中，`scx_exit_info.kind` 的型別是 `enum scx_exit_kind`。libbpf 做 CO-RE 配對時，Enum 欄位只會和同名的 Local Enum 配對。但 Go 沒有 C 的 enum，原本只能宣告成 `int32`，自然配對不起來。

為了解決這個問題，筆者在 tinybpf 加入了一個慣例：以 `bpfCore` 開頭的整數型別，會在 BTF 中被描述成同名的 Enum [[4]](#references)：

```go
type bpfCoreScxExitKind int32 // enum scx_exit_kind

type bpfCoreScxExitInfo struct {
	Kind     bpfCoreScxExitKind
	ExitCode int64
	// ...
}
```

為了確認修正有效，筆者使用 `bpftool gen min_core_btf` 在離線環境執行 libbpf 的 CO-RE 配對邏輯，目標 BTF 則由 scx 內附的 `vmlinux.h` 編譯而來。修正前，101 個 Relocation 中只有 `scx_exit_info.kind` 配對失敗；修正後，全部都能成功配對。

### 坑三：少了回傳值的函式型別

接下來的問題出現在 tinybpf 的 CI。改用 LLVM 23 編譯 Qumun 時，`llc` 直接 Segmentation Fault：

```
Running pass 'BPF Assembly Printer' on function '@main.cpuToDSQ'
#5 llvm::DebugHandlerBase::beginFunction(llvm::MachineFunction const*)
```

在本機的 LLVM 22 一切正常，所以筆者在 GitHub Actions 上準備了 LLVM 23 的環境，一步一步縮小範圍。最後發現，只要把「描述函式參數的那一筆 `#dbg_value`」移除，問題就消失了。

追查下去，原因出在 TinyGo 產生的 Debug Info：

```
define internal i32 @main.replaceCpumask(ptr %slot, ptr %context) !dbg !3964
!3966 = !DISubroutineType(types: !3967)
!3967 = !{!3968}            ; 只有 slot 的型別
```

LLVM 的慣例是 `types[0]` 為回傳型別，後面才是參數；TinyGo 卻只列出參數。這代表每個 Go 函式在 BTF 中的 `FUNC_PROTO` 都錯了一格，例如 `replaceCpumask` 被描述成 `struct bpf_cpumask *(void)`。LLVM 22 只是默默產生錯誤的 BTF；LLVM 23 在 `opt` 把函式標記成 `DW_CC_nocall` 後，則會讀到陣列範圍之外而 Crash。

修正方式是在 tinybpf 新增一個 Pass，依照函式在 IR 中的回傳型別補上缺少的那一格 [[5]](#references)。修正後，`replaceCpumask` 正確地成為 `int (slot)`。

### 坑四：數字怪怪的

終於，Scheduler 成功載入並開始排程了。但觀察 Gthulhu 的輸出，數字看起來不太對勁：

```
"nr_running":5684743161800421, "nr_online_cpus":0, ...
uei kind=1635151433 ... message=" scheduler timer"
```

`nr_running` 看起來像是一個 Timestamp。更有趣的是 `kind=1635151433`，換成 16 進位是 `0x61766E49`，也就是 ASCII 的 `"Inva"`，正好是 `"Invalid cpu: %d"` 的開頭。

原來，Qumun 的 User Space 是以 C 物件檔的 Layout，從 Offset 0 直接 Decode `.bss` 與 `.data`。而 Go 版本有兩個地方和 C 不同：

- **`.bss`**：TinyGo 依照 Go 的宣告順序排列變數，而且會刪掉沒有被 BPF 程式使用的 `nr_failed_dispatches`，導致後面的欄位全部錯位。
- **`.data`**：坑一新增的 Format String 被排在 `uei` 前面。

修正方式是依照 C 物件檔的順序宣告變數、保留 `nr_failed_dispatches`，並把 Format String 移到獨立的 `.data.fmt` [[6]](#references)。為了確認修正正確，筆者把原本的 C 版本也編譯出來，逐一比對 Symbol Offset：`.bss` 的 21 個變數與 C 版本完全一致，`uei` 也回到 `.data` 的開頭。

## 編譯環境的變化

遷移到 Go 之後，編譯 Gthulhu 需要的工具也有所調整：

| 工具 | 版本 | 用途 |
|------|------|------|
| Go | 1.26+ | User Space Scheduler 與 BPF Scheduler |
| TinyGo | 0.44 | 將 Qumun 的 BPF Scheduler 編譯成 LLVM IR |
| LLVM | 22+ | tinybpf 使用的 `llvm-link`、`opt`、`llc` |
| Clang | 17+ | 監控用 BPF 程式、C Wrapper 與 libbpf |

tinybpf 本身不需要另外安裝，它是透過 `go tool` 執行的 Go 工具。Makefile、CI 與 Container Image 也都已經更新，詳細的安裝步驟可以參考[安裝指南](installation.md#tinygo-llvm-22)。

## 結論

回頭看這次的遷移，筆者最大的收穫是：**用 Go 寫 eBPF 是可行的，但真正的挑戰不在 Go 的語法，而在 Go 與 C 生態系之間的那些隱性約定。**

Verifier 對記憶體權限的要求、CO-RE 對 Enum 的配對規則、LLVM 對 Debug Info 的假設，以及 User Space 對資料 Layout 的期待，這些在 C 的世界裡都是「理所當然」的事情。而 tinybpf 要做的，就是把這些約定一一補齊。

當然，用 Go 寫 BPF 程式仍然有不少限制：不能配置 Heap、不能使用 Goroutine 與 Interface、迴圈必須有界，Stack 也只有 512 bytes。某種程度上，這更像是「用 Go 的語法寫 C」。但換來的是，Gthulhu 的 User Space 與 BPF 程式終於可以共用同一套語言與工具鏈，`go vet`、`gofmt` 與 Go Module 都能直接派上用場。

未來，筆者也希望 tinybpf 能夠支援更多 eBPF 的使用情境，讓更多 Go 開發者可以更輕鬆地踏入 eBPF 的世界。

## References

1. [Gthulhu/qumun#26：以 Go 改寫 Qumun 的 BPF Scheduler](https://github.com/Gthulhu/qumun/pull/26)
2. [Gthulhu/Gthulhu#162：使用 Go 版本的 Qumun](https://github.com/Gthulhu/Gthulhu/pull/162)
3. [Gthulhu/tinybpf](https://github.com/Gthulhu/tinybpf)
4. [Gthulhu/tinybpf#12：CO-RE enum 型別](https://github.com/Gthulhu/tinybpf/pull/12)
5. [Gthulhu/tinybpf#13：補上函式的回傳型別](https://github.com/Gthulhu/tinybpf/pull/13)
6. [Gthulhu/qumun#29：讓 .bss 與 .data 的 Layout 與 C 版本一致](https://github.com/Gthulhu/qumun/pull/29)

## 關於作者

Ian Chen 是一名對 5G 與 Cloud Native 架構研究充滿熱忱的開源開發者，也是 Gthulhu 專案的發起人。他同時是 free5GC 的主要貢獻者之一，致力於推廣開源的 5G 網路解決方案。
