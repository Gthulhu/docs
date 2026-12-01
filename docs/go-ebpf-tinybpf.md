# Goodbye main.bpf.c: Writing a sched_ext Scheduler in Go with TinyGo and tinybpf

!!! note
    Author: [Ian Chen](https://www.linkedin.com/in/ian-chen-88b70b1aa/)<br>
    Date: 2026/12/01

From the start, Gthulhu set out to let developers write a Linux scheduler in Go. The scheduling policy runs in a Go program in user space and talks to the kernel's `sched_ext` through [Qumun](https://github.com/Gthulhu/qumun).

One piece of the puzzle, however, was never Go: Qumun's BPF program, `main.bpf.c`. This C program of more than two thousand lines sends runnable tasks to user space and dispatches the decisions Go makes back to the kernel. To change anything on the BPF side, you had to return to the world of C, `vmlinux.h`, and clang.

The author kept wondering: if the whole project is Go, could the BPF program be Go too?

This post records how Qumun's BPF scheduler moved from C to Go, and the interesting pitfalls along the way [[1]](#references)[[2]](#references).

## Why can't Go simply compile to eBPF?

To answer that, look at how an eBPF program is built.

An eBPF program written in C is compiled by clang to LLVM IR, which LLVM's BPF backend turns into an ELF object. Besides BPF instructions, the object carries BTF, which describes its types: libbpf uses it for CO-RE relocations at load time, and the kernel's verifier uses it to check the program.

The catch is that Go's official compiler, gc, has its own backend and emits machine code directly, without LLVM. gc therefore has no way to reach LLVM's BPF backend.

This is where [TinyGo](https://tinygo.org) comes in. TinyGo is a Go compiler built on LLVM, and its output can stop at LLVM IR. TinyGo was also designed for microcontrollers: its runtime is tiny and can work without a GC or goroutines, which is close to BPF's very restricted environment.

> Note: TinyGo itself has no BPF target. Turning TinyGo's output into a BPF object the verifier accepts is exactly tinybpf's job.

## tinybpf: from TinyGo's IR to BPF

[tinybpf](https://github.com/Gthulhu/tinybpf) is a Go → TinyGo → LLVM IR → BPF ELF pipeline [[3]](#references):

```mermaid
flowchart LR
  A["main.go"] -->|TinyGo| B["LLVM IR"]
  B -->|tinybpf passes| C["BPF-ready IR"]
  C -->|"llvm-link / opt / llc"| D["main.bpf.o"]
  D -->|libbpf| E["Kernel Verifier"]
```

*Figure 1: tinybpf's build pipeline*

The key step is in the middle, where a series of passes rewrite the IR TinyGo produces:

- **Removing the Go runtime**: BPF has no GC, no heap, and no goroutine scheduler, so the runtime calls TinyGo inserts have to go.
- **Sections and program types**: functions are placed in sections such as `struct_ops/...`, so libbpf knows which kind of BPF program each is.
- **Helpers and kfuncs**: a Go function named `bpfKfuncXxx` declared without a body becomes a `.ksyms` extern, with its prototype taken from kernel BTF.
- **Maps**: globals such as `bpf.MapOf[K, V]` become map definitions in `.maps`, with BTF.
- **CO-RE**: accesses to fields of structs named `bpfCore...` become LLVM's `preserve.access.index`, so libbpf can recompute offsets for the target kernel's struct layouts at load time.

tinybpf started as [kyleseneker/tinybpf](https://github.com/kyleseneker/tinybpf). Interestingly, the upstream project once considered `struct_ops` incompatible with Go and removed it from the supported program types; its author later implemented `struct_ops` again, with a port of cilium/ebpf's `sched_ext` as the first `struct_ops` example, which made a `sched_ext` scheduler in Go possible. On top of that, to port Qumun completely, the author added kfuncs declared from kernel BTF, `bpf.KsymExists`, sleepable `struct_ops`, typed maps, `bpf.Callback`, and kernel variables in Gthulhu's fork.

## A first taste

Let's see what a BPF program written in Go looks like.

A kernel struct is declared as a Go struct whose name starts with `bpfCore`, and is accessed through CO-RE:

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

tinybpf names the type `task_struct` and its fields in snake_case, such as `nr_cpus_allowed`, so libbpf matches them against kernel BTF.

A kfunc is a Go function declared without a body:

```go
func bpfKfuncScxBpfKickCpu(cpu int32, flags uint64)
func bpfKfuncBpfCpumaskTestCpu(cpu uint32, mask unsafe.Pointer) bool
```

Then `sched_ext` callbacks are written like ordinary Go, for example `select_cpu`:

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

Finally, the callbacks fill a `sched_ext_ops`, the `struct_ops` map libbpf attaches:

```go
var goland = bpfCoreSchedExtOps{
	SelectCpu: goland_select_cpu,
	Enqueue:   goland_enqueue,
	Dispatch:  goland_dispatch,
	// ...
}
```

Building it takes one command:

```bash
cd qumun/ebpf
go tool tinybpf build .
```

The resulting `main.bpf.o` has the same format as the C version clang builds, so libbpf, the bpftool skeleton, and Qumun's loader need no changes. The 2,167-line `main.bpf.c` became a 1,787-line `main.go` [[2]](#references).

## Lessons from the pitfalls

Compiling is not the same as loading.

Running the Go version of Qumun on a `sched_ext` kernel turned up several problems. Interestingly, almost none of them were bugs in the Go code: they came from **conventions of Go and TinyGo that differ from what C and the BPF ecosystem expect**.

### Pitfall 1: string constants are read-only

On the first load, the verifier rejected `select_cpu`:

```
243: (85) call scx_bpf_error_bstr#140667
write into map forbidden, value_size=412 off=52 size=1
```

The first parameter of `scx_bpf_error_bstr` is `char *fmt`. Note that it is not `const`, so the verifier requires the memory to be writable.

TinyGo, however, places Go string constants in the read-only `.rodata.str1.1`. How does C avoid this? scx's `scx_bpf_error()` macro declares the string as `static char ___fmt[] = fmt;`, which puts it in the writable `.data`.

The Go version does the same, with each format string a variable in `.data.fmt`:

```go
//go:section .data.fmt
var fmtInvalidCPU = newScxFmt("Invalid cpu: %d")
```

> Note: the error was in `cpuToDSQ`'s check for `cpu >= 1024`. Even though that path almost never runs, the verifier checks every possible path.

### Pitfall 2: Go has no C enums

With the first problem fixed, the `exit` callback failed next:

```
failed to resolve CO-RE relocation <byte_off> [163] struct scx_exit_info.kind (0:0 @ offset 0)
```

In the kernel, `scx_exit_info.kind` is an `enum scx_exit_kind`. When libbpf matches CO-RE relocations, an enum field only matches a local enum of the same name. Go has no C enums, so the field was an `int32`, and it could not match.

To fix this, the author added a convention to tinybpf: an integer type named `bpfCore...` is described in BTF as the enum of that name [[4]](#references):

```go
type bpfCoreScxExitKind int32 // enum scx_exit_kind

type bpfCoreScxExitInfo struct {
	Kind     bpfCoreScxExitKind
	ExitCode int64
	// ...
}
```

To confirm the fix, the author ran libbpf's CO-RE matching offline with `bpftool gen min_core_btf`, against BTF compiled from scx's bundled `vmlinux.h`. Before the fix, `scx_exit_info.kind` was the only one of 101 relocations without a match; after it, all of them matched.

### Pitfall 3: function types without a return type

The next problem showed up in tinybpf's CI. With LLVM 23, `llc` crashed with a segmentation fault while compiling Qumun:

```
Running pass 'BPF Assembly Printer' on function '@main.cpuToDSQ'
#5 llvm::DebugHandlerBase::beginFunction(llvm::MachineFunction const*)
```

LLVM 22 was fine locally, so the author set up LLVM 23 on GitHub Actions and narrowed it down step by step. In the end, removing the one `#dbg_value` record that describes the function's parameter made the crash go away.

The cause turned out to be TinyGo's debug info:

```
define internal i32 @main.replaceCpumask(ptr %slot, ptr %context) !dbg !3964
!3966 = !DISubroutineType(types: !3967)
!3967 = !{!3968}            ; only slot's type
```

LLVM's convention is that `types[0]` is the return type, followed by the parameters; TinyGo lists only the parameters. So every Go function's BTF `FUNC_PROTO` was off by one: `replaceCpumask`, for example, was described as `struct bpf_cpumask *(void)`. LLVM 22 quietly emitted the wrong BTF; LLVM 23, once `opt` marks the function `DW_CC_nocall`, reads past the end of the list and crashes.

The fix is a new tinybpf pass that adds the missing entry from the function's IR return type [[5]](#references). Now `replaceCpumask` is correctly `int (slot)`.

### Pitfall 4: the numbers look odd

At last, the scheduler loaded and started scheduling. But Gthulhu's output looked a little off:

```
"nr_running":5684743161800421, "nr_online_cpus":0, ...
uei kind=1635151433 ... message=" scheduler timer"
```

`nr_running` looks like a timestamp. Even more interesting is `kind=1635151433`: in hexadecimal it is `0x61766E49`, the ASCII for `"Inva"`, the start of `"Invalid cpu: %d"`.

It turns out Qumun's user space decodes `.bss` and `.data` from offset 0 with the C object's layout, and the Go version differed from C in two places:

- **`.bss`**: TinyGo lays out variables in Go declaration order, and drops `nr_failed_dispatches`, which no BPF program uses, so every field after it shifted.
- **`.data`**: the format strings added for pitfall 1 came before `uei`.

The fix declares the variables in the C object's order, keeps `nr_failed_dispatches`, and moves the format strings to a `.data.fmt` of their own [[6]](#references). To confirm it, the author built the original C version and compared symbol offsets one by one: the 21 variables of `.bss` match the C version exactly, and `uei` is back at the start of `.data`.

## Changes to the build environment

After the move to Go, building Gthulhu needs a few different tools:

| Tool | Version | Purpose |
|------|---------|---------|
| Go | 1.26+ | The user-space scheduler and the BPF scheduler |
| TinyGo | 0.44 | Compiles Qumun's BPF scheduler to LLVM IR |
| LLVM | 22+ | `llvm-link`, `opt`, and `llc` for tinybpf |
| Clang | 17+ | The monitoring BPF program, the C wrapper, and libbpf |

tinybpf itself needs no installation: it is a Go tool run with `go tool`. The Makefile, CI, and container image are updated too; see the [installation guide](installation.md#install-tinygo-and-llvm-22) for the steps.

## Conclusion

Looking back on the migration, the author's biggest takeaway is this: **writing eBPF in Go works, but the real challenge is not Go's syntax; it is the implicit conventions between Go and the C ecosystem.**

The verifier's requirements on memory permissions, CO-RE's rules for matching enums, LLVM's assumptions about debug info, and user space's expectations of data layout are all taken for granted in the C world. tinybpf's job is to fill in those conventions one by one.

Of course, writing BPF programs in Go still has plenty of limits: no heap allocation, no goroutines or interfaces, bounded loops only, and a 512-byte stack. In a sense, it is closer to writing C with Go's syntax. In return, Gthulhu's user space and BPF program finally share one language and toolchain, so `go vet`, `gofmt`, and Go modules all apply.

Going forward, the author hopes tinybpf will support more eBPF use cases, so that more Go developers can step into the world of eBPF more easily.

## References

1. [Gthulhu/qumun#26: rewrite Qumun's BPF scheduler in Go](https://github.com/Gthulhu/qumun/pull/26)
2. [Gthulhu/Gthulhu#162: use the Go version of Qumun](https://github.com/Gthulhu/Gthulhu/pull/162)
3. [Gthulhu/tinybpf](https://github.com/Gthulhu/tinybpf)
4. [Gthulhu/tinybpf#12: CO-RE enum types](https://github.com/Gthulhu/tinybpf/pull/12)
5. [Gthulhu/tinybpf#13: functions' return types](https://github.com/Gthulhu/tinybpf/pull/13)
6. [Gthulhu/qumun#29: lay out .bss and .data as the C version does](https://github.com/Gthulhu/qumun/pull/29)

## About the Author

Ian Chen is an open-source developer passionate about 5G and cloud-native architecture research, and the founder of the Gthulhu project. He is also a major contributor to free5GC, dedicated to promoting open-source 5G network solutions.
