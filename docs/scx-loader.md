# Loading sched_ext Schedulers

Since v1.2.0, you can load a Linux `sched_ext` scheduler from **Scheduler Runtime Config** in the Web GUI without redeploying the cluster.

`scx_layered` policy steering, `scx_lavd` statistics, and the `scheduler.scx.*` settings require Gthulhu **v2.1.0 or later**.

- **`scx_layered`** — translates Decision Maker scheduling policies into BPF task hints for coarse-grained preemptive steering and collects per-layer `scx_stats`.
- **`scx_lavd`** — runs in observe-only mode while collecting live `scx_stats` counters (`nr_sched`, `nr_preempt`, `power_mode`, and latency-criticality metrics).
- **Other allowed `scx_*` schedulers** (such as `scx_bpfland`, `scx_rustland`, `scx_rusty`, `scx_cake`, `scx_tickless`, `scx_timely`, `scx_wd40`) — managed by the Gthulhu runtime loader while node health and monitoring stay active.

## Choosing a Scheduler

Use Gthulhu kernel mode when you need the full range of positive priorities or a per-thread time slice. Use `scx_layered` when two priority bands are enough. Use `scx_lavd` to observe the upstream scheduler while it makes its own scheduling decisions.

| Scheduler | Treatment of a Decision Maker strategy | Verification |
|-----------|----------------------------------------|--------------|
| `gthulhu` (`kernel_mode: true`) | Priorities 1–9 can preempt; levels 10–20 apply decreasing virtual-time discounts; positive strategies can set a per-thread time slice. | Priority map readback and audit logs |
| `scx_layered` | Priorities 1–9 select the preemptive `latency` layer (`hint=1`). Priorities 10–20 select `baseline` (`hint=2`). All layers share `slice_ns_default`. | Task hint readback and per-layer `scx_stats` |
| `scx_lavd` | Observe-only: no per-thread policy is applied. Startup flags via `scheduler.scx.extra_args` apply globally. | `scx_stats` counters (`nr_sched`, `nr_preempt`, `nr_queued_task`, `power_mode`) |
| Other allowed `scx_*` schedulers | The runner starts and stops the binary without sending thread hints. | Check `/sys/kernel/sched_ext/root/ops` |

## Prerequisites

| Component | Requirement |
|-----------|-------------|
| Linux Kernel | 6.12+ with `CONFIG_SCHED_CLASS_EXT=y` enabled |
| Gthulhu Manager | Running and reachable from the Web GUI (when managing nodes through the GUI) |
| Gthulhu Scheduler | Deployed on every target node, typically as a DaemonSet |
| `sched_ext` binary | The selected `scx_*` executable must be present in `scheduler.scx.bin_dir` (or alongside the Gthulhu binary) |
| `scx_layered` extras | Binary with `--task-hint-map` and `HintEquals` support, writable `bpffs` mount (`/sys/fs/bpf`), read-only `/boot`, permission to open thread `pidfd`s, and shared host TIDs between scheduler and Decision Maker |

!!! note "Kubernetes DaemonSet mounts"
    The Gthulhu Helm chart mounts host `/sys/fs/bpf` (writable) and `/boot` (read-only) into the `gthulhu-scheduler` container so `scx_layered` can pin its task hint map and inspect kernel configuration.

## Policy Steering with `scx_layered`

!!! note "Prototype"
    We have measured policy steering only in virtual machines. [Issue #223](https://github.com/Gthulhu/Gthulhu/issues/223) tracks the pending bare-metal tests.

When `scheduler.mode` is `scx` and `scheduler.scheduler_name` is `scx_layered`, Gthulhu generates a three-layer configuration (`latency`, `baseline`, and `default`) and owns the pinned BPF task hint map. Decision Maker strategies—from both [Kubernetes scheduling policies](gui.md) and [Node-level scheduling policies](node-policies.md)—are reconciled into task hints:

| Decision Maker Strategy | Target Layer | Hint Value | Behavior |
|-------------------------|--------------|------------|----------|
| Priority `1`–`9` | `latency` | `1` | Preemptive layer using `scheduler.slice_ns_default` |
| Priority `10`–`20` | `baseline` | `2` | Non-preemptive layer with the same settings as unhinted `default` |
| Priority `0` or strategy removed | `baseline` | `2` | Gthulhu writes a neutral hint only if the thread had an active hint. Threads that never had a hint stay in `default`. |

The runner logs a degradation warning for both priority bands because each band maps several priority levels to a single layer.

- **Shared time slice**: All three generated layers use `scheduler.slice_ns_default` (minimum `1000` µs). Per-thread `execution_time` overrides are replaced by the layer slice, and the runner logs a warning showing both the requested and applied values.
- **Identity binding & new threads**: Hints are bound to `(TID, start_time)` to protect against TID reuse. Newly spawned threads do not inherit hints automatically; a thread may wait for the next Decision Maker poll (default 5 s), task scan, and enqueue before a hint takes effect.
- **Neutral withdrawal & safety fallback**: Deleting a hint in `scx_layered` does not by itself evict a task from its old layer, so Gthulhu writes and verifies the neutral hint `2`. If neutral writes keep failing for more than 10 seconds or if a readback fails with sustained evidence that the task is runnable, Gthulhu stops `scx_layered`, logs `forced_eevdf_fallback`, and hands scheduling back to Linux's default EEVDF scheduler until configuration changes or shutdown.
- **Current prototype scope**: `baseline` and unhinted `default` layers have identical settings (no fine-grained virtual-time discount for priorities 10–20). The runner checks the pinned hint map value on readback and does not yet run a live layer observer to detect a runnable task stuck in its previous layer.

!!! warning "Do not override managed layer flags"
    When running `scx_layered` under Gthulhu, do not pass `--task-hint-map`, `--run-example` / `--example` / `-e`, `--monitor`, or custom layer specs (`f:...`, `file:...`, JSON specs) in `scheduler.scx.extra_args`. Gthulhu manages those flags so layer IDs and hint values stay aligned with the reconciler.

## Observe-Only Mode with `scx_lavd`

When `scheduler.scheduler_name` is `scx_lavd`, Gthulhu starts `scx_lavd` and lets it make its own latency-criticality scheduling decisions:

- Per-thread Decision Maker policies are **not** applied. If `api.enabled` is `true`, the runner logs that `scx_lavd` runs in observe-only mode.
- You can pass global startup options (such as `--performance` or `--autopower`) through `scheduler.scx.extra_args`.
- Gthulhu polls the `scx_stats` UNIX socket (default `/var/run/scx/root/stats`) independently of Decision Maker API polling and logs live counters (`mseq`, `nr_queued_task`, `nr_active`, `nr_sched`, `nr_preempt`, `pc_lc`, `power_mode`).

## Configuring `mode: scx` in YAML

If you installed Gthulhu with Helm, select the scheduler in the Web GUI. The chart has no `scheduler_name` value.

On a standalone host, merge these settings into `config.yaml`.

```yaml
scheduler:
  mode: scx
  scheduler_name: scx_layered   # or scx_lavd, scx_bpfland, scx_rustland, ...
  slice_ns_default: 20000000
  scx:
    bin_dir: /usr/local/bin     # optional; defaults to the gthulhu binary directory
    hint_map_dir: /sys/fs/bpf/gthulhu/scx_layered
    stats_socket: /var/run/scx/root/stats
    # extra_args: []            # optional global flags (e.g. for scx_lavd)

api:
  enabled: true
  url: http://127.0.0.1:8080
  interval: 5
  auth_enabled: true
  public_key_path: /path/to/jwt_public_key.pem
```

- Reserve a private, root-owned directory on `bpffs` for `hint_map_dir` (a sticky, root-owned `bpffs` mount is accepted). The runner cleans up stale pins on startup.
- For `scx_layered`, set `api.enabled: true` and `api.url` (plus `api.public_key_path` when `auth_enabled: true`) so the runner can fetch Decision Maker strategies. Without API polling, `scx_layered` still attaches and reports `scx_stats`, but applies no hints.
- For `scx_lavd`, change `scheduler_name` to `scx_lavd`. `scx_stats` polling works even when `api.enabled` is `false`.

## Loading Schedulers from the Web GUI

If you are using Kubernetes, forward the manager service before opening the GUI:

```bash
kubectl port-forward svc/gthulhu-manager 8080:8080
```

Then open `http://localhost:8080` and log in.

### Opening the Runtime Config Panel

1. In the sidebar, open **Nodes & Health**.
2. Review the summary cards at the top of the page:
	- **Total Nodes**: total nodes known by Gthulhu.
	- **Ready Nodes**: nodes currently reporting ready status.
	- **API Health**: manager API health result.
	- **Uptime**: recent health-check history.
3. In **Cluster Nodes**, click **View Details** to inspect a node or **Edit Config** to adjust that node's scheduler runtime configuration.
4. Use the **Scheduler Runtime Config** card to apply a shared configuration to all nodes or inspect per-node status.

The **About scx schedulers** link opens external documentation about `sched_ext` scheduler choices and their expected workload characteristics.

### Runtime Configuration Fields

![](./assets/scx-loader.png)

The **Scheduler Runtime Config** card exposes the following settings:

| Field | Description |
|-------|-------------|
| **Scheduler Enabled** | Enables the scheduler runtime on target nodes. Disable it to stop applying custom scheduling behavior. |
| **Monitoring Enabled** | Keeps runtime metrics and node status reporting active. |
| **Kernel Mode** | Allows the scheduler to use kernel-side `sched_ext` execution when supported by the selected scheduler. |
| **Max-Time Watchdog** | Enables the watchdog that protects the system from scheduler stalls or excessive execution time. |
| **Early Processing** | Enables earlier processing of scheduling events when the selected scheduler supports it. |
| **Built-in Idle** | Uses the scheduler's built-in idle handling path when available. |
| **Mode** | Selects the runtime mode. Use `scx` to load an upstream `sched_ext` scheduler. |
| **Scheduler** | Shown when **Mode** is `scx`. Choose from upstream schedulers including `scx_layered`, `scx_lavd`, `scx_bpfland`, `scx_rustland`, `scx_rusty`, `scx_cake`, `scx_tickless`, `scx_timely`, and `scx_wd40`. |
| **Default Slice (ns)** | Default CPU time slice in nanoseconds (also sets the shared layer `slice_us` for `scx_layered`). |
| **Min Slice (ns)** | Minimum CPU time slice in nanoseconds. |

#### Runtime Modes

| Mode | Description |
|------|-------------|
| `none` | Disables custom scheduler loading and keeps the node on the default Linux scheduler. |
| `gthulhu` | Uses Gthulhu's policy-driven scheduler path. |
| `simple` | Uses a simplified scheduler mode for lightweight testing or fallback scenarios. |
| `scx` | Loads an upstream `sched_ext` scheduler (`scx_layered`, `scx_lavd`, `scx_rustland`, etc.) through the runtime loader. |

### Applying a Scheduler to All Nodes

To apply the same runtime configuration across the cluster:

1. Open **Nodes & Health**.
2. In **Scheduler Runtime Config**, enable the desired toggles.
3. Set **Mode** to `scx` and choose the target **Scheduler** (for example, `scx_layered` or `scx_lavd`).
4. Set the slice values, for example:
	- **Default Slice (ns)**: `20000000`
	- **Min Slice (ns)**: `1000000`
5. Click **Apply to All Nodes**.
6. Wait for the **Node Config Status** list to refresh.

When the configuration is accepted, each node should show an **OK** badge and the desired mode/scheduler pair, for example `scx / scx_layered` or `scx / scx_lavd`.

!!! warning "Cluster-wide changes"
	Applying a runtime configuration to all nodes changes scheduling behavior cluster-wide. Test the selected scheduler on a non-production node first when possible.

### Per-Node Status

The **Node Config Status** section expands each node and shows the currently applied runtime configuration.

| Field | Description |
|-------|-------------|
| **Mode** | Runtime mode currently reported by the node. |
| **Scheduler** | Loaded scheduler name, such as `scx_layered`, `scx_lavd`, or `scx_rustland`. |
| **Scheduler Enabled** | Whether scheduler runtime control is enabled on the node. |
| **Monitoring Enabled** | Whether the node is reporting monitoring data. |
| **Default Slice (ns)** | Applied default CPU time slice. |
| **Min Slice (ns)** | Applied minimum CPU time slice. |
| **Kernel Mode** | Whether kernel mode is enabled. |
| **Max-Time Watchdog** | Whether the watchdog is enabled. |
| **Early Processing** | Whether early processing is enabled. |
| **Built-in Idle** | Whether built-in idle handling is enabled. |
| **Applied** | Time when the node accepted the configuration. |
| **Desired** | Desired mode and scheduler requested by the manager. |

Use **View Full Node Details** for node-level health information, or **Edit this Node's Config** to override settings for a single node.

## Verifying the Active Scheduler

On the target node, check that `sched_ext` is attached and running the expected scheduler:

```bash
cat /sys/kernel/sched_ext/state
cat /sys/kernel/sched_ext/root/ops
```

The state should be `enabled`. The name in `root/ops` starts with `layered` or `lavd` for these two schedulers and can include a version suffix.

Replace `<release-namespace>` with the namespace where you installed the Helm release. Check the scheduler container logs for hints and `scx_stats`.

```bash
kubectl logs -n <release-namespace> -l app.kubernetes.io/component=scheduler -c gthulhu-scheduler --tail=100
```

- For `scx_layered`, look for `layer=latency`, `hint=1`, `applied_slice_us`, neutral withdrawals (`hint=2`), and periodic `scx_stats` entries with per-layer metrics.
- For `scx_lavd`, look for the observe-only startup notice (if `api.enabled` is `true`) and periodic `scx_stats` entries reporting `nr_sched`, `nr_preempt`, `nr_queued_task`, `pc_lc`, and `power_mode`.

## Recommended Workflow

1. Start with **Monitoring Enabled** and verify that every node reports **Ready**.
2. Apply `scx` mode to a single test node first (for example, `scx_lavd` to observe or `scx_layered` with a test policy).
3. Confirm that **Node Config Status** shows **OK** and the expected scheduler name, and verify `/sys/kernel/sched_ext/root/ops` and `scx_stats` logs.
4. Watch workload behavior with **Pod Metrics** and node health indicators.
5. Roll the same configuration out with **Apply to All Nodes** after validation.

## Troubleshooting

An **OK** badge confirms that the node accepted the configuration. To check what happened after that, inspect the node in the Manager response to `GET /api/v1/scheduler/runtime-config/status`.

- If `forcedEEVDFFallback` is `true`, Linux has taken over. The daemon waits for a configuration change and does not retry automatically.
- If the scheduler crashes or the kernel watchdog ejects it, Linux takes over while the daemon retries. Check `lastError` for the exit reason and retry delay. With the default settings, the delay starts at 2 seconds and doubles after repeated short runs up to 60 seconds. A minute of uninterrupted operation resets the delay and clears the restart error.

| Symptom | What to Check |
|---------|---------------|
| Node does not show **OK** | Confirm the scheduler pod is running on the node and can reach the manager API. |
| `scx` mode fails to apply | Verify the kernel supports `sched_ext` and the selected `scx_*` binary is executable in `bin_dir` (or beside the Gthulhu binary). |
| `scx_layered` fails to start or pin hints | Check that `scx_layered` supports `--task-hint-map` and `HintEquals`, `/sys/fs/bpf` is mounted writable with a root-owned private `hint_map_dir`, `/boot` is readable, and `extra_args` does not pass conflicting layer or `--task-hint-map` flags. |
| Scheduler attaches, but no `scx_stats` logs appear | Check that `scheduler.scx.stats_socket` matches the active `scx_stats` UNIX socket (default `/var/run/scx/root/stats`). A missing stats socket stops stats collection without detaching the scheduler. |
| Logs report `forced_eevdf_fallback` | `scx_layered` could not verify neutral hint withdrawal within the timeout and was detached so Linux EEVDF could take over safely. Inspect preceding hint-write/readback errors, then update configuration or restart the scheduler once resolved. |
| Node stops reporting status | Check network connectivity, manager logs, and scheduler logs for failed status updates. |
| Workloads behave unexpectedly | Revert to `gthulhu`, `simple`, or `none`, then inspect Pod Metrics before trying another scheduler. |
