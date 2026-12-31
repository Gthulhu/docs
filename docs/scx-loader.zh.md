# 載入 sched_ext 排程器

從 v1.2.0 起，您可以在 Web GUI 的 **Scheduler Runtime Config** 面板載入 Linux `sched_ext` 排程器，無須重新部署叢集。

`scx_layered` 策略導引、`scx_lavd` 統計資料與 `scheduler.scx.*` 設定需要 Gthulhu **v2.1.0 以上版本**。

- **`scx_layered`** — 將 Decision Maker 的排程策略轉換為 BPF task hints，實現粗粒度的搶佔式（preemptive）導引，並蒐集各 layer 的 `scx_stats`。
- **`scx_lavd`** — 以純觀測模式（observe-only）執行，並持續蒐集即時 `scx_stats` 指標（如 `nr_sched`、`nr_preempt`、`power_mode` 與延遲關鍵性指標）。
- **其他允許清單中的 `scx_*` 排程器**（例如 `scx_bpfland`、`scx_rustland`、`scx_rusty`、`scx_cake`、`scx_tickless`、`scx_timely`、`scx_wd40`）— 由 Gthulhu runtime loader 統一管理啟停，同時維持節點健康與監控回報。

## 選擇適合的排程器

當您需要完整的正數優先權範圍或單一執行緒自訂 time slice 時，請使用 Gthulhu kernel mode；當兩段優先權分層即可滿足需求時，可使用 `scx_layered`；若想保留上游排程器自主決策並同步觀測其運作指標，請使用 `scx_lavd`。

| 排程器 | Decision Maker 策略處理方式 | 驗證方式 |
|--------|-----------------------------|----------|
| `gthulhu`（`kernel_mode: true`） | 優先權 1–9 可搶佔；10–20 依序遞減 virtual-time discount；正數策略可為個別執行緒設定 time slice。 | Priority map 回讀驗證與審計日誌 |
| `scx_layered` | 優先權 1–9 對應可搶佔的 `latency` layer（`hint=1`）；10–20 對應 `baseline`（`hint=2`）；所有 layer 共用 `slice_ns_default`。 | Task hint 回讀驗證與各 layer `scx_stats` |
| `scx_lavd` | 純觀測模式：不套用單一執行緒策略。可透過 `scheduler.scx.extra_args` 傳入全域啟動參數。 | `scx_stats` 指標（`nr_sched`、`nr_preempt`、`nr_queued_task`、`power_mode`） |
| 其他允許的 `scx_*` 排程器 | Runner 負責啟動與停止執行檔，不傳送執行緒 hints。 | 檢查 `/sys/kernel/sched_ext/root/ops` |

## 先決條件

| 元件 | 需求 |
|------|------|
| Linux 核心 | 6.12+ 且啟用 `CONFIG_SCHED_CLASS_EXT=y` |
| Gthulhu Manager | 正在執行，且 Web GUI 可以連線（透過 Web GUI 管理時） |
| Gthulhu Scheduler | 已部署到每個目標節點，通常以 DaemonSet 執行 |
| `sched_ext` 執行檔 | 所選 `scx_*` 執行檔須位於 `scheduler.scx.bin_dir`（或與 Gthulhu 執行檔同目錄） |
| `scx_layered` 額外需求 | 支援 `--task-hint-map` 與 `HintEquals` 的 `scx_layered` 執行檔、可寫入的 `bpffs` 掛載（`/sys/fs/bpf`）、唯讀 `/boot`、開啟執行緒 `pidfd` 的權限，以及 scheduler 與 Decision Maker 之間一致的主機 TID 視角 |

!!! note "Kubernetes DaemonSet 掛載設定"
    Gthulhu Helm chart 已將主機的 `/sys/fs/bpf`（可寫入）與 `/boot`（唯讀）掛載至 `gthulhu-scheduler` 容器，以供 `scx_layered` 固定 task hint map 與讀取核心設定。

## 使用 `scx_layered` 進行策略導引

!!! note "原型功能"
    目前僅在虛擬機器上測量過策略導引的效果。實體主機的測試尚未完成，進度請見 [#223](https://github.com/Gthulhu/Gthulhu/issues/223)。

當 `scheduler.mode` 設為 `scx` 且 `scheduler.scheduler_name` 為 `scx_layered` 時，Gthulhu 會自動產生三層靜態設定（`latency`、`baseline` 與 `default`）並管理固定的 BPF task hint map。來自 [Kubernetes 排程策略](gui.zh.md)與 [Node-level 排程策略](node-policies.zh.md)的 Decision Maker 策略會自動對應為 task hints：

| Decision Maker 策略 | 目標 Layer | Hint 值 | 行為說明 |
|---------------------|------------|---------|----------|
| 優先權 `1`–`9` | `latency` | `1` | 可搶佔 layer，使用 `scheduler.slice_ns_default` |
| 優先權 `10`–`20` | `baseline` | `2` | 不可搶佔 layer，設定與未標記的 `default` 相同 |
| 優先權 `0` 或策略移除 | `baseline` | `2` | 只有原本有生效中 hint 的執行緒才會收到中性 hint。從未收到 hint 的執行緒會留在 `default`。 |

兩個優先權區間都會觸發降級警告，因為每個區間內的多個優先權等級都對應到同一個 layer。

- **共用 time slice**：自動產生的三個 layer 共用 `scheduler.slice_ns_default`（最小 `1000` µs）。單一執行緒的 `execution_time` 設定會改由 layer slice 取代，且 runner 會在警告日誌中記錄請求值與實際套用值。
- **身分綁定與新執行緒**：Hints 綁定至 `(TID, start_time)` 以避免 TID 重用造成誤套用。新建立的執行緒不會自動繼承 hints，可能需要等待下一次 Decision Maker 輪詢（預設 5 秒）、任務掃描與重新排隊後才會生效。
- **中性撤回與安全降級**：在 `scx_layered` 中僅刪除 hint 並不會將任務移出原 layer，因此 Gthulhu 會寫入並回讀驗證中性 hint `2`。若中性寫入持續失敗超過 10 秒，或回讀失敗且任務持續處於可執行狀態，Gthulhu 會停止 `scx_layered`、記錄 `forced_eevdf_fallback`，並將排程安全交回 Linux 預設的 EEVDF 排程器，直到設定變更或服務關閉。
- **目前原型限制**：`baseline` 與未標記的 `default` layer 設定完全相同（優先權 10–20 不提供細粒度的 virtual-time discount）。回讀目前僅確認 BPF hint map 數值，尚未啟用即時 layer observer 來偵測卡在舊 layer 的可執行任務。

!!! warning "請勿覆寫由 Gthulhu 管理的 layer 參數"
    在 Gthulhu 下執行 `scx_layered` 時，請勿在 `scheduler.scx.extra_args` 中傳入 `--task-hint-map`、`--run-example` / `--example` / `-e`、`--monitor` 或自訂 layer 規格（`f:...`、`file:...`、JSON 規格）。這些參數由 Gthulhu 統一產生，以確保 layer ID 與 hint 值與 reconciler 一致。

## 使用 `scx_lavd` 進行純觀測模式

當 `scheduler.scheduler_name` 為 `scx_lavd` 時，Gthulhu 會啟動 `scx_lavd` 並由其自行執行延遲關鍵性排程決策：

- **不會**套用單一執行緒的 Decision Maker 策略；若 `api.enabled` 為 `true`，runner 會記錄 `scx_lavd` 正以 observe-only 模式執行。
- 可透過 `scheduler.scx.extra_args` 傳入全域啟動旗標（例如 `--performance` 或 `--autopower`）。
- Gthulhu 會獨立於 Decision Maker API 輪詢，持續讀取 `scx_stats` UNIX socket（預設 `/var/run/scx/root/stats`），並在日誌中記錄即時指標（`mseq`、`nr_queued_task`、`nr_active`、`nr_sched`、`nr_preempt`、`pc_lc`、`power_mode`）。

## 透過 YAML 設定 `mode: scx`

若使用 Helm 安裝 Gthulhu，請在 Web GUI 選擇排程器。Helm chart 未提供 `scheduler_name` 設定。

在獨立主機上，請將下列設定合併至 `config.yaml`。

```yaml
scheduler:
  mode: scx
  scheduler_name: scx_layered   # 或 scx_lavd、scx_bpfland、scx_rustland 等
  slice_ns_default: 20000000
  scx:
    bin_dir: /usr/local/bin     # 選填；預設搜尋 gthulhu 執行檔所在目錄
    hint_map_dir: /sys/fs/bpf/gthulhu/scx_layered
    stats_socket: /var/run/scx/root/stats
    # extra_args: []            # 選填的全域參數（例如給 scx_lavd 使用）

api:
  enabled: true
  url: http://127.0.0.1:8080
  interval: 5
  auth_enabled: true
  public_key_path: /path/to/jwt_public_key.pem
```

- 請在 `bpffs` 上為 `hint_map_dir` 保留專屬且由 root 擁有的目錄（支援 sticky、root 擁有的 `bpffs` 掛載）。Runner 啟動時會自動清理殘留的舊 pin。
- 使用 `scx_layered` 時，請設定 `api.enabled: true` 與 `api.url`（啟用認證時一併設定 `api.public_key_path`）以拉取 Decision Maker 策略；未啟用 API 輪詢時，`scx_layered` 仍可掛載並回報 `scx_stats`，但不會套用策略 hints。
- 使用 `scx_lavd` 時，將 `scheduler_name` 改為 `scx_lavd` 即可；即使 `api.enabled` 為 `false`，`scx_stats` 輪詢仍會正常運作。

## 透過 Web GUI 載入排程器

若您使用 Kubernetes，請先轉發 manager service：

```bash
kubectl port-forward svc/gthulhu-manager 8080:8080
```

接著開啟 `http://localhost:8080` 並登入。

### 開啟 Runtime Config 面板

1. 在側邊欄中開啟 **Nodes & Health**。
2. 檢查頁面上方的摘要卡片：
	- **Total Nodes**：Gthulhu 已知的節點總數。
	- **Ready Nodes**：目前回報 Ready 狀態的節點數。
	- **API Health**：manager API 健康檢查結果。
	- **Uptime**：近期健康檢查歷史。
3. 在 **Cluster Nodes** 中，點擊 **View Details** 可檢視節點資訊，或點擊 **Edit Config** 調整該節點的排程器執行時期設定。
4. 使用 **Scheduler Runtime Config** 卡片將共用設定套用到所有節點，或檢視每個節點的套用狀態。

**About scx schedulers** 連結會開啟外部文件，說明不同 `sched_ext` 排程器的特性與適用情境。

### 執行時期設定欄位

![](./assets/scx-loader.png)

**Scheduler Runtime Config** 卡片提供以下設定：

| 欄位 | 說明 |
|------|------|
| **Scheduler Enabled** | 啟用目標節點上的 scheduler runtime。停用後將停止套用自訂排程行為。 |
| **Monitoring Enabled** | 保持執行時期指標與節點狀態回報。 |
| **Kernel Mode** | 當所選排程器支援時，允許使用 kernel-side `sched_ext` 執行路徑。 |
| **Max-Time Watchdog** | 啟用 watchdog，避免排程器停滯或執行時間過長影響系統。 |
| **Early Processing** | 當所選排程器支援時，提前處理排程事件。 |
| **Built-in Idle** | 使用排程器內建的 idle 處理路徑。 |
| **Mode** | 選擇執行時期模式。若要載入上游 `sched_ext` 排程器，請使用 `scx`。 |
| **Scheduler** | 當 **Mode** 設為 `scx` 時顯示。可選擇 `scx_layered`、`scx_lavd`、`scx_bpfland`、`scx_rustland`、`scx_rusty`、`scx_cake`、`scx_tickless`、`scx_timely` 與 `scx_wd40` 等上游排程器。 |
| **Default Slice (ns)** | 預設 CPU time slice，單位為奈秒（在 `scx_layered` 中同時作為共用 layer `slice_us`）。 |
| **Min Slice (ns)** | 最小 CPU time slice，單位為奈秒。 |

#### Runtime Modes

| 模式 | 說明 |
|------|------|
| `none` | 停用自訂排程器載入，讓節點維持 Linux 預設排程器行為。 |
| `gthulhu` | 使用 Gthulhu 以 policy 驅動的排程路徑。 |
| `simple` | 使用簡化排程模式，適合輕量測試或 fallback 情境。 |
| `scx` | 透過 runtime loader 載入上游 `sched_ext` 排程器（例如 `scx_layered`、`scx_lavd`、`scx_rustland`）。 |

### 套用排程器到所有節點

若要將相同的執行時期設定套用到整個叢集：

1. 開啟 **Nodes & Health**。
2. 在 **Scheduler Runtime Config** 中啟用需要的開關。
3. 將 **Mode** 設為 `scx`，並選擇目標 **Scheduler**（例如 `scx_layered` 或 `scx_lavd`）。
4. 設定 slice 數值，例如：
	- **Default Slice (ns)**：`20000000`
	- **Min Slice (ns)**：`1000000`
5. 點擊 **Apply to All Nodes**。
6. 等待 **Node Config Status** 列表重新整理。

當設定成功套用後，每個節點應顯示 **OK** badge，並顯示目標 mode/scheduler 組合，例如 `scx / scx_layered` 或 `scx / scx_lavd`。

!!! warning "叢集層級變更"
	將 runtime configuration 套用到所有節點會改變整個叢集的排程行為。建議先在非生產節點測試所選排程器。

### 單節點狀態

**Node Config Status** 區塊可展開每個節點，查看目前已套用的執行時期設定。

| 欄位 | 說明 |
|------|------|
| **Mode** | 節點目前回報的 runtime mode。 |
| **Scheduler** | 已載入的排程器名稱，例如 `scx_layered`、`scx_lavd` 或 `scx_rustland`。 |
| **Scheduler Enabled** | 該節點是否啟用 scheduler runtime control。 |
| **Monitoring Enabled** | 該節點是否回報監控資料。 |
| **Default Slice (ns)** | 已套用的預設 CPU time slice。 |
| **Min Slice (ns)** | 已套用的最小 CPU time slice。 |
| **Kernel Mode** | 是否啟用 kernel mode。 |
| **Max-Time Watchdog** | 是否啟用 watchdog。 |
| **Early Processing** | 是否啟用 early processing。 |
| **Built-in Idle** | 是否啟用 built-in idle handling。 |
| **Applied** | 節點接受設定的時間。 |
| **Desired** | manager 要求的目標 mode 與 scheduler。 |

您可以使用 **View Full Node Details** 檢視節點層級健康資訊，或使用 **Edit this Node's Config** 覆寫單一節點的設定。

## 驗證已載入的排程器

在目標節點上確認 `sched_ext` 已掛載並執行預期的排程器：

```bash
cat /sys/kernel/sched_ext/state
cat /sys/kernel/sched_ext/root/ops
```

狀態應為 `enabled`。這兩種排程器在 `root/ops` 中的名稱分別以 `layered` 或 `lavd` 開頭，後面可能接著版本號。

請將 `<release-namespace>` 換成安裝 Helm release 時使用的命名空間，並查看排程器容器日誌中的 hints 與 `scx_stats`。

```bash
kubectl logs -n <release-namespace> -l app.kubernetes.io/component=scheduler -c gthulhu-scheduler --tail=100
```

- 使用 `scx_layered` 時，可檢查日誌中的 `layer=latency`、`hint=1`、`applied_slice_us`、中性撤回（`hint=2`），以及包含各 layer 指標的定期 `scx_stats` 紀錄。
- 使用 `scx_lavd` 時，可檢查 observe-only 啟動訊息（若 `api.enabled` 為 `true`）以及定期回報 `nr_sched`、`nr_preempt`、`nr_queued_task`、`pc_lc` 與 `power_mode` 的 `scx_stats` 紀錄。

## 建議操作流程

1. 先啟用 **Monitoring Enabled**，並確認每個節點都回報 **Ready**。
2. 先將 `scx` 模式套用到單一測試節點（例如先以 `scx_lavd` 觀測，或以測試策略驗證 `scx_layered`）。
3. 確認 **Node Config Status** 顯示 **OK** 與預期的排程器名稱，並驗證 `/sys/kernel/sched_ext/root/ops` 與 `scx_stats` 日誌。
4. 搭配 **Pod Metrics** 與節點健康指標觀察 workload 行為。
5. 驗證完成後，再使用 **Apply to All Nodes** 推廣到整個叢集。

## 疑難排解

**OK** 表示節點已接受設定。若要查看套用後的執行狀態，請在 Manager 的 `GET /api/v1/scheduler/runtime-config/status` 回應中找到該節點。

- 若 `forcedEEVDFFallback` 為 `true`，Linux 已接手排程。daemon 會等待設定變更，不會自動重試。
- 若排程器崩潰或核心 watchdog 將其卸載，Linux 會在 daemon 重試期間接手排程。請查看 `lastError` 中的結束原因與重試間隔。預設間隔為 2 秒，若排程器連續在啟動後不久結束，間隔會逐次加倍，最長為 60 秒。連續正常執行一分鐘後，重試間隔會重設，重新啟動的錯誤訊息也會清除。

| 症狀 | 檢查項目 |
|------|----------|
| 節點未顯示 **OK** | 確認 scheduler pod 正在該節點執行，且可連線到 manager API。 |
| `scx` 模式套用失敗 | 確認核心支援 `sched_ext`，且所選 `scx_*` 執行檔存在於 `bin_dir`（或 Gthulhu 執行檔旁）並具執行權限。 |
| `scx_layered` 無法啟動或固定 hints | 確認 `scx_layered` 支援 `--task-hint-map` 與 `HintEquals`、`/sys/fs/bpf` 已以可寫入掛載且 `hint_map_dir` 為 root 擁有的專屬目錄、`/boot` 可讀取，且 `extra_args` 未傳入衝突的 layer 或 `--task-hint-map` 參數。 |
| 排程器已掛載但無 `scx_stats` 日誌 | 確認 `scheduler.scx.stats_socket` 與實際 `scx_stats` UNIX socket 路徑相符（預設 `/var/run/scx/root/stats`）。缺少 stats socket 只會影響觀測，不會導致排程器卸載。 |
| 日誌出現 `forced_eevdf_fallback` | `scx_layered` 在逾時內無法驗證中性 hint 撤回，已主動卸載並交回 Linux EEVDF 排程器。請檢查先前的 hint 寫入／回讀錯誤，修正後再更新設定或重啟排程器。 |
| 節點停止回報狀態 | 檢查網路連線、manager logs 與 scheduler logs 中的狀態更新錯誤。 |
| workload 行為異常 | 先切回 `gthulhu`、`simple` 或 `none`，檢查 Pod Metrics 後再嘗試其他排程器。 |
