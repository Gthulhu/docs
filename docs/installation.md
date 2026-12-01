# Installation Guide

This guide helps you install and configure Gthulhu and Qumun.

## System Requirements

### Hardware Requirements

- CPU: x86_64 architecture processor
- Memory: At least 4GB RAM
- Storage: At least 10GB free space

### Software Requirements

!!! warning "Kernel Version Requirement"
    Linux Kernel 6.12+ with sched_ext enabled is required. Please make sure your kernel meets this requirement.

#### Required Packages

| Package | Version Requirement | Purpose |
|--------|---------------------|---------|
| Go | 1.26+ | User-space scheduler, and Qumun's BPF scheduler, which is written in Go |
| TinyGo | 0.44 | Compiles Qumun's BPF scheduler (through [tinybpf](https://github.com/Gthulhu/tinybpf)) |
| LLVM | 22+ (`llvm-link`, `opt`, `llc`) | tinybpf's BPF code generation |
| Clang | 17+ | The monitoring BPF program, Qumun's C wrapper, and libbpf |
| libbpf | Latest | BPF library |
| make | - | Build tool |
| git | - | Version control |

!!! info "Qumun's BPF scheduler is written in Go"
    Qumun's BPF scheduler (`qumun/ebpf/main.go`) is written in Go and compiled to BPF by
    [tinybpf](https://github.com/Gthulhu/tinybpf), which uses TinyGo and LLVM 22+. It replaces the C version
    (`main.bpf.c`). Besides the packages for your distribution below, install
    [TinyGo and LLVM 22](#install-tinygo-and-llvm-22). tinybpf itself needs no installation: it is a Go tool that
    `make` runs with `go tool`.

## Distribution-Specific Installation

Choose your Linux distribution below for detailed installation instructions.

### Ubuntu 25.04

To save time, we skip kernel compilation/installation and use Ubuntu 25.04 which directly supports sched_ext:
https://canonical.com/blog/canonical-releases-ubuntu-25-04-plucky-puffin

#### Verify Kernel Support

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# Check kernel version
uname -r

# Check sched_ext support
grep -r "CONFIG_SCHED_CLASS_EXT" /boot/config-$(uname -r) || \
cat /proc/config.gz | gunzip | grep "CONFIG_SCHED_CLASS_EXT"

# Check BPF support
grep -r "CONFIG_BPF" /boot/config-$(uname -r) | head -5
```

</div>

#### Install Dependencies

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

#### Configure Clang

```bash
for tool in "clang" "clang-format" "llc" "llvm-strip"
do
  sudo rm -f /usr/bin/$tool
  sudo ln -s /usr/bin/$tool-17 /usr/bin/$tool
done
```

### openSUSE Tumbleweed

openSUSE Tumbleweed provides rolling updates and supports kernel 6.12+ with sched_ext.

#### Verify Kernel Support

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# Check kernel version
uname -r

# Check sched_ext support
grep -r "CONFIG_SCHED_CLASS_EXT" /boot/config-$(uname -r) || \
cat /proc/config.gz | gunzip | grep "CONFIG_SCHED_CLASS_EXT"

# Check BPF support
grep -r "CONFIG_BPF" /boot/config-$(uname -r) | head -5
```

</div>

#### Install Dependencies

```bash
# Update package repository
sudo zypper refresh

# Install build tools and compilers
sudo zypper install -y gcc make cmake meson ninja pkg-config

# Install LLVM/Clang 18+ (minimum required: 17)
sudo zypper install -y llvm18 clang18 clang18-devel

# Install development libraries
sudo zypper install -y libbpf-devel libelf-devel libzstd-devel zlib-devel

# Install additional build dependencies
sudo zypper install -y systemtap-sdt-devel libseccomp-devel jq protobuf-devel

# Install static libraries for static linking
sudo zypper install -y zlib-devel-static libzstd-devel-static
```

#### Configure Clang

```bash
for tool in "clang" "clang-format" "llc" "llvm-strip"
do
  sudo rm -f /usr/bin/$tool
  sudo ln -s /usr/bin/$tool-18 /usr/bin/$tool
done
```

### CachyOS (6.17.5-1-cachyos)

#### Verify Kernel Support

<div markdown="1" data-trial-step="verify_kernel" data-setup-method="bare_metal">

```bash
# Check kernel version (should be 6.12+)
uname -r

# Check sched_ext support
zcat /proc/config.gz | grep "CONFIG_SCHED_CLASS_EXT"

# Check BPF support
zcat /proc/config.gz | grep "CONFIG_BPF" | head -5
```

</div>

Expected output should show:
```
CONFIG_SCHED_CLASS_EXT=y
CONFIG_BPF=y
CONFIG_BPF_SYSCALL=y
CONFIG_BPF_JIT=y
CONFIG_BPF_JIT_ALWAYS_ON=y
CONFIG_BPF_JIT_DEFAULT_ON=y
```

#### Install Dependencies

```bash
# Update system
sudo pacman -Syu

# Install base development tools
sudo pacman -S --needed base-devel

# Install LLVM/Clang toolchain (minimum required: 17)
sudo pacman -S --needed llvm clang

# Install BPF and development libraries
sudo pacman -S --needed libbpf libelf zstd

# Install build tools
sudo pacman -S --needed pkgconf meson cmake ninja

# Install additional dependencies
sudo pacman -S --needed systemtap python python-pip jq libseccomp protobuf
```

#### Install Static Libraries

CachyOS packages only include dynamic libraries by default. Static libraries are required for Gthulhu's static linking:

**zstd static library:**
```bash
cd /tmp
wget https://github.com/facebook/zstd/releases/download/v1.5.7/zstd-1.5.7.tar.gz
tar xf zstd-1.5.7.tar.gz
cd zstd-1.5.7
make lib-release
sudo cp lib/libzstd.a /usr/lib/
```

**zlib static library:**
```bash
cd /tmp
wget https://zlib.net/zlib-1.3.1.tar.gz
tar xf zlib-1.3.1.tar.gz
cd zlib-1.3.1
./configure --static
make
sudo cp libz.a /usr/lib/
```

## Install Go

Before building Gthulhu, install Golang (required version: 1.26+):

```bash
wget https://go.dev/dl/go1.26.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.0.linux-amd64.tar.gz
```

Add the following to `~/.profile`:

```bash
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOROOT/bin:$GOPATH/bin:$PATH
```

After adding, run `source ~/.profile` to apply the changes.

## Install TinyGo and LLVM 22

Qumun's BPF scheduler is built by tinybpf, which needs TinyGo 0.44 and the `llvm-link`, `opt`, and `llc` of LLVM 22
or newer. Clang 17+ from the steps above is still needed for the rest of the build.

**TinyGo 0.44:**

```bash
# Ubuntu/Debian
wget https://github.com/tinygo-org/tinygo/releases/download/v0.44.0/tinygo_0.44.0_amd64.deb
sudo dpkg -i tinygo_0.44.0_amd64.deb

# Other distributions
wget https://github.com/tinygo-org/tinygo/releases/download/v0.44.0/tinygo0.44.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf tinygo0.44.0.linux-amd64.tar.gz
export PATH=/usr/local/tinygo/bin:$PATH   # also add this to ~/.profile
```

**LLVM 22 (Ubuntu/Debian):** install it from [apt.llvm.org](https://apt.llvm.org), alongside the distribution's LLVM:

```bash
sudo apt-get install --yes lsb-release wget software-properties-common gnupg
wget https://apt.llvm.org/llvm.sh
sudo bash llvm.sh 22
```

If apt.llvm.org has no packages for your Ubuntu release, use the packages of the LTS release:
`sudo bash llvm.sh 22 -n noble`. LLVM 22 is installed in `/usr/lib/llvm-22/bin`, where Gthulhu's Makefile finds it.

**LLVM 22 on other distributions:** if the distribution's LLVM is 22 or newer, pass the directory of its `llvm-link`,
`opt`, and `llc` to `make` as `LLVM_DIR`, for example `make LLVM_DIR=/usr/bin`.

Check the installation:

```bash
tinygo version
/usr/lib/llvm-22/bin/llc --version | head -2
```

## Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

## Build Gthulhu

After the prerequisites are installed, clone and build Gthulhu:

<div markdown="1" data-trial-step="build_gthulhu" data-setup-method="bare_metal">

```bash
# Clone repository
git clone https://github.com/Gthulhu/Gthulhu.git
cd Gthulhu

# Clone libbpf dependency
make dep

# Initialize and update submodules
git submodule init
git submodule sync
git submodule update

# Build sched_ext framework
cd scx
cargo build --release -p scx_rustland
cd ..

# Build libbpfgo
cd libbpfgo
make
cd ..

# Build Gthulhu, including Qumun's BPF scheduler (qumun/ebpf/main.bpf.o), which tinybpf builds from Go
make
```

</div>

`make bpf` builds only Qumun's BPF object. The Makefile takes these variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `LLVM_DIR` | `/usr/lib/llvm-22/bin` (or `llvm-23`) | Directory of LLVM 22+'s `llvm-link`, `opt`, and `llc` |
| `TINYGO` | `tinygo` | The TinyGo command |
| `KERNEL_BTF` | Qumun's bundled `sched_ext.btf` | Kernel BTF to take sched_ext kfunc prototypes from, such as a copy of a sched_ext kernel's `/sys/kernel/btf/vmlinux` |

After compilation, Gthulhu should run successfully on your system:

![image](https://hackmd.io/_uploads/Sy0reSVige.png)

You can observe Gthulhu’s output to see how many tasks are currently being scheduled by Gthulhu.

## Troubleshooting

### Issue 1: `ERROR: Program 'clang' not found or not executable`

If you see this when running meson setup build --prefix ~, try:
```sh
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-17 100
sudo update-alternatives --install /usr/bin/llvm-strip llvm-strip /usr/bin/llvm-strip-17 100
```

### Issue 2: `go: go.mod requires go >= 1.26.0`

Qumun's BPF scheduler module needs Go 1.26 or newer. Install Go as in [Install Go](#install-go) and check that
`go version` reports 1.26 or newer.

### Issue 3: The `go tool tinybpf build` step fails to find TinyGo or LLVM

`make` builds Qumun's BPF object with `go tool tinybpf build`, which runs `tinygo` and LLVM's `llvm-link`, `opt`, and
`llc`. Check that `tinygo version` reports 0.44 and that LLVM 22+ is installed (see
[Install TinyGo and LLVM 22](#install-tinygo-and-llvm-22)). If LLVM 22 is not in `/usr/lib/llvm-22/bin`, set
`LLVM_DIR` to the directory of its tools, such as `make LLVM_DIR=/usr/bin`.

## Next Steps

After installation, you can:

- 📖 Read How It Works (how-it-works.md) to understand the scheduler’s mechanisms
- 🎯 See Project Goals (project-goals.md) for design principles
- 🔧 Refer to the API Reference (api-reference.md) for custom development

---

!!! success "Installation Complete"
    Congratulations! You have successfully installed the Gthulhu scheduler. If you encounter any issues, check the FAQ (faq.md) or open an issue on GitHub.


## Share your trial results

[View releases](https://github.com/Gthulhu/Gthulhu/releases){ data-trial-resource="scheduler_releases" data-resource-type="release" }

[Share your test results or setup questions](https://github.com/Gthulhu/Gthulhu/discussions){ data-trial-feedback="installation" }. Tell us how you found Gthulhu, which workload you want to improve, and whether it ran successfully or where setup failed.
