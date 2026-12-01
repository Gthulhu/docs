# 安裝指南

本指南將協助您完成 Gthulhu 和 Qumun 的安裝與設定。

## 系統需求

### 硬體需求

- **CPU**: x86_64 架構處理器
- **記憶體**: 至少 4GB RAM
- **儲存空間**: 至少 10GB 可用空間

### 軟體需求

!!! warning "核心版本需求"
    **Linux 核心 6.12+ 且支援 sched_ext** 是必要條件。請確認您的核心版本符合需求。

#### 必要套件

| 套件 | 版本需求 | 用途 |
|------|----------|------|
| Go | 1.26+ | 使用者空間調度器，以及以 Go 撰寫的 Qumun BPF 調度器 |
| TinyGo | 0.44 | 編譯 Qumun 的 BPF 調度器（透過 [tinybpf](https://github.com/Gthulhu/tinybpf)） |
| LLVM | 22+（`llvm-link`、`opt`、`llc`） | tinybpf 產生 BPF 程式碼 |
| Clang | 17+ | 監控用 BPF 程式、Qumun 的 C wrapper 與 libbpf |
| libbpf | 最新版本 | BPF 程式庫 |
| make | - | 建置工具 |
| git | - | 版本控制 |

!!! info "Qumun 的 BPF 調度器以 Go 撰寫"
    Qumun 的 BPF 調度器（`qumun/ebpf/main.go`）以 Go 撰寫，並由 [tinybpf](https://github.com/Gthulhu/tinybpf)
    透過 TinyGo 與 LLVM 22+ 編譯成 BPF，取代原本的 C 版本（`main.bpf.c`）。除了下方各發行版的套件之外，也請安裝
    [TinyGo 與 LLVM 22](#tinygo-llvm-22)。tinybpf 本身不需要安裝：它是 `make` 透過 `go tool` 執行的 Go 工具。

## 針對不同發行版的安裝方式

請根據您的 Linux 發行版選擇以下詳細安裝說明。

### Ubuntu 25.04

為了節省各位的時間，我們直接跳過編譯 kernel 與安裝 kernel 的過程，使用[直接支援 sched_ext 的 Ubuntu 25.04](https://canonical.com/blog/canonical-releases-ubuntu-25-04-plucky-puffin)。

#### 驗證核心支援

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# 檢查核心版本
uname -r

# 檢查 sched_ext 支援
grep -r "CONFIG_SCHED_CLASS_EXT" /boot/config-$(uname -r) || \
cat /proc/config.gz | gunzip | grep "CONFIG_SCHED_CLASS_EXT"

# 檢查 BPF 支援
grep -r "CONFIG_BPF" /boot/config-$(uname -r) | head -5
```

</div>

#### 安裝相依套件

```bash
sudo apt-get update
sudo apt-get install --yes bsdutils
sudo apt-get install --yes build-essential
sudo apt-get install --yes pkgconf
sudo apt-get install --yes llvm-17 clang-17 clang-format-17
sudo apt-get install --yes libbpf-dev libelf-dev libzstd-dev zlib1g-dev
sudo apt-get install --yes virtme-ng
sudo apt-get install --yes gcc-multilib
sudo apt-get install --yes systemtap-sdt-dev
sudo apt-get install --yes python3 python3-pip ninja-build
sudo apt-get install --yes libseccomp-dev protobuf-compiler
sudo apt-get install --yes meson cmake
```

#### 設定 Clang

```bash
for tool in "clang" "clang-format" "llc" "llvm-strip"
do
  sudo rm -f /usr/bin/$tool
  sudo ln -s /usr/bin/$tool-17 /usr/bin/$tool
done
```

### openSUSE Tumbleweed

openSUSE Tumbleweed 提供滾動更新，並支援 kernel 6.12+ 及 sched_ext。

#### 驗證核心支援

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# 檢查核心版本
uname -r

# 檢查 sched_ext 支援
grep -r "CONFIG_SCHED_CLASS_EXT" /boot/config-$(uname -r) || \
cat /proc/config.gz | gunzip | grep "CONFIG_SCHED_CLASS_EXT"

# 檢查 BPF 支援
grep -r "CONFIG_BPF" /boot/config-$(uname -r) | head -5
```

</div>

#### 安裝相依套件

```bash
# 更新套件庫
sudo zypper refresh

# 安裝建置工具與編譯器
sudo zypper install -y gcc make cmake meson ninja pkg-config

# 安裝 LLVM/Clang 18+（最低需求：17）
sudo zypper install -y llvm18 clang18 clang18-devel

# 安裝開發函式庫
sudo zypper install -y libbpf-devel libelf-devel libzstd-devel zlib-devel

# 安裝額外的建置相依套件
sudo zypper install -y systemtap-sdt-devel libseccomp-devel jq protobuf-devel

# 安裝靜態函式庫以進行靜態連結
sudo zypper install -y zlib-devel-static libzstd-devel-static
```

#### 設定 Clang

```bash
for tool in "clang" "clang-format" "llc" "llvm-strip"
do
  sudo rm -f /usr/bin/$tool
  sudo ln -s /usr/bin/$tool-18 /usr/bin/$tool
done
```

### CachyOS (kernel 6.17.5-1-cachyos)

#### 驗證核心支援

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# 檢查核心版本（應為 6.12+）
uname -r

# 檢查 sched_ext 支援
zcat /proc/config.gz | grep "CONFIG_SCHED_CLASS_EXT"

# 檢查 BPF 支援
zcat /proc/config.gz | grep "CONFIG_BPF" | head -5
```

</div>

預期輸出應顯示：
```
CONFIG_SCHED_CLASS_EXT=y
CONFIG_BPF=y
CONFIG_BPF_SYSCALL=y
CONFIG_BPF_JIT=y
CONFIG_BPF_JIT_ALWAYS_ON=y
CONFIG_BPF_JIT_DEFAULT_ON=y
```

#### 安裝相依套件

```bash
# 更新系統
sudo pacman -Syu

# 安裝基礎開發工具
sudo pacman -S --needed base-devel

# 安裝 LLVM/Clang 工具鏈（最低需求：17）
sudo pacman -S --needed llvm clang

# 安裝 BPF 與開發函式庫
sudo pacman -S --needed libbpf libelf zstd

# 安裝建置工具
sudo pacman -S --needed pkgconf meson cmake ninja

# 安裝額外相依套件
sudo pacman -S --needed systemtap python python-pip jq libseccomp protobuf
```

#### 安裝靜態函式庫

CachyOS 套件預設僅包含動態函式庫。Gthulhu 的靜態連結需要靜態函式庫：

**zstd 靜態函式庫：**
```bash
cd /tmp
wget https://github.com/facebook/zstd/releases/download/v1.5.7/zstd-1.5.7.tar.gz
tar xf zstd-1.5.7.tar.gz
cd zstd-1.5.7
make lib-release
sudo cp lib/libzstd.a /usr/lib/
```

**zlib 靜態函式庫：**
```bash
cd /tmp
wget https://zlib.net/zlib-1.3.1.tar.gz
tar xf zlib-1.3.1.tar.gz
cd zlib-1.3.1
./configure --static
make
sudo cp libz.a /usr/lib/
```

## 安裝 Go

在編譯 Gthulhu 之前，請先安裝 Golang（需求版本：1.26+）：

```bash
wget https://go.dev/dl/go1.26.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.0.linux-amd64.tar.gz
```
​
新增以下內容至 `~/.profile`：

```bash
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOROOT/bin:$GOPATH/bin:$PATH
```
​
新增後，記得使用 `source ~/.profile` 讓變更的內容生效。

## 安裝 TinyGo 與 LLVM 22

Qumun 的 BPF 調度器由 tinybpf 編譯，需要 TinyGo 0.44，以及 LLVM 22 以上版本的 `llvm-link`、`opt` 與 `llc`。
其餘部分的編譯仍需要前面步驟安裝的 Clang 17+。

**TinyGo 0.44：**

```bash
# Ubuntu/Debian
wget https://github.com/tinygo-org/tinygo/releases/download/v0.44.0/tinygo_0.44.0_amd64.deb
sudo dpkg -i tinygo_0.44.0_amd64.deb

# 其他發行版
wget https://github.com/tinygo-org/tinygo/releases/download/v0.44.0/tinygo0.44.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf tinygo0.44.0.linux-amd64.tar.gz
export PATH=/usr/local/tinygo/bin:$PATH   # 也請加入 ~/.profile
```

**LLVM 22（Ubuntu/Debian）：** 從 [apt.llvm.org](https://apt.llvm.org) 安裝，可與發行版內建的 LLVM 並存：

```bash
sudo apt-get install --yes lsb-release wget software-properties-common gnupg
wget https://apt.llvm.org/llvm.sh
sudo bash llvm.sh 22
```

如果 apt.llvm.org 沒有你的 Ubuntu 版本的套件，請改用 LTS 版本的套件：`sudo bash llvm.sh 22 -n noble`。
LLVM 22 會安裝在 `/usr/lib/llvm-22/bin`，Gthulhu 的 Makefile 會自動找到它。

**其他發行版的 LLVM 22：** 如果發行版的 LLVM 為 22 以上版本，請以 `LLVM_DIR` 告訴 `make` 其 `llvm-link`、`opt`
與 `llc` 所在的目錄，例如 `make LLVM_DIR=/usr/bin`。

確認安裝：

```bash
tinygo version
/usr/lib/llvm-22/bin/llc --version | head -2
```

## 安裝 Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

## 編譯 Gthulhu

安裝完必要套件後，複製並編譯 Gthulhu：

<div markdown="1" data-trial-step="build_gthulhu" data-setup-method="bare_metal">

```bash
git clone https://github.com/Gthulhu/Gthulhu.git
cd Gthulhu
make dep
git submodule init
git submodule sync
git submodule update
cd scx
cargo build --release -p scx_rustland
cd ..
cd libbpfgo
make
cd ..
# 編譯 Gthulhu，包含由 tinybpf 從 Go 編譯的 Qumun BPF 調度器（qumun/ebpf/main.bpf.o）
make
```

</div>

`make bpf` 只編譯 Qumun 的 BPF 物件檔。Makefile 接受以下變數：

| 變數 | 預設值 | 用途 |
|------|--------|------|
| `LLVM_DIR` | `/usr/lib/llvm-22/bin`（或 `llvm-23`） | LLVM 22+ 的 `llvm-link`、`opt`、`llc` 所在目錄 |
| `TINYGO` | `tinygo` | TinyGo 指令 |
| `KERNEL_BTF` | Qumun 內附的 `sched_ext.btf` | 取得 sched_ext kfunc 原型的 kernel BTF，例如 sched_ext kernel 的 `/sys/kernel/btf/vmlinux` 複本 |
​
編譯完成後，Gthulhu 理應能順利執行在你的系統上：
​
![image](https://hackmd.io/_uploads/Sy0reSVige.png)
​
我們可以觀察 Gthulhu 的輸出得知目前已有多少任務是透過 Gthulhu 進行調度的。

## 常見問題排解
​
### 問題一：`ERROR: Program 'clang' not found or not executable`
​
如果你在執行 `meson setup build --prefix ~` 命令時遇到該問題，可以嘗試以下命令：
```sh
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-17 100
sudo update-alternatives --install /usr/bin/llvm-strip llvm-strip /usr/bin/llvm-strip-17 100
```

### 問題二：`go: go.mod requires go >= 1.26.0`

Qumun 的 BPF 調度器模組需要 Go 1.26 以上版本。請依照[安裝 Go](#go) 安裝，並確認 `go version` 顯示 1.26 以上。

### 問題三：`go tool tinybpf build` 步驟找不到 TinyGo 或 LLVM

`make` 以 `go tool tinybpf build` 編譯 Qumun 的 BPF 物件檔，過程中會執行 `tinygo` 以及 LLVM 的 `llvm-link`、`opt`、
`llc`。請確認 `tinygo version` 顯示 0.44，且已安裝 LLVM 22+（見[安裝 TinyGo 與 LLVM 22](#tinygo-llvm-22)）。
如果 LLVM 22 不在 `/usr/lib/llvm-22/bin`，請將 `LLVM_DIR` 設為其工具所在目錄，例如 `make LLVM_DIR=/usr/bin`。

## 下一步

安裝完成後，您可以：

- 📖 閱讀 [工作原理](how-it-works.md) 了解調度器運作機制
- 🎯 查看 [專案目標](project-goals.md) 了解設計理念
- 🔧 參考 [API 文檔](api-reference.md) 進行客製化開發

---

!!! success "安裝完成"
    恭喜！您已成功安裝 Gthulhu 調度器。如果遇到任何問題，請查看 [常見問題](faq.md) 或在 GitHub 提交 Issue。


## 分享試用結果

[查看 Release](https://github.com/Gthulhu/Gthulhu/releases){ data-trial-resource="scheduler_releases" data-resource-type="release" }

[分享你的測試結果或安裝問題](https://github.com/Gthulhu/Gthulhu/discussions){ data-trial-feedback="installation" }：歡迎說明從哪裡得知 Gthulhu、想改善的 workload，以及是否成功執行或卡在哪一步。
