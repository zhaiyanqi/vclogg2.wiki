# 从源码构建

下面的命令是给开发者手动执行的完整路径；本次文档整理没有执行编译、测试或启动应用。除发行包安装命令外，均在主项目仓库根目录运行，不能在 Wiki checkout 里执行 Cargo 构建。

## 获取源码和 Rust

先安装 Git，并从 [Rust 官方安装页](https://www.rust-lang.org/tools/install)安装 rustup。Windows 使用 MSVC 工具链；macOS/Linux 使用本机原生工具链。

```bash
git clone https://github.com/zhaiyanqi/vclogg2.git
cd vclogg2
rustup toolchain install stable --profile minimal --component rustfmt --component clippy
rustc --version
cargo --version
```

仓库 `rust-toolchain.toml` 自动选择 stable；初次解析 Git 依赖需要可访问 GitHub。三平台共用 `Cargo.lock`，不要为普通构建删除锁文件或运行无关的依赖升级。

## Windows

安装 Visual Studio 2022 Build Tools，选中“使用 C++ 的桌面开发”和 Windows SDK。使用 Rust 官方 `rustup-init.exe` 安装适合本机的工具链；当前发布目标为 x86_64 MSVC。

```powershell
rustup toolchain install stable-x86_64-pc-windows-msvc --profile minimal --component rustfmt --component clippy
powershell -ExecutionPolicy Bypass -File scripts/build-debug.ps1
.\target\debug\vclogg2.exe
```

也可使用 `powershell -ExecutionPolicy Bypass -File scripts/run-debug.ps1`，该脚本执行 `cargo run -p vclogg2 --locked`。Release：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/build-release.ps1
```

生成安装包还需要 Inno Setup 6.3 或更新的 6.x 版本，详见[构建与发布](https://github.com/zhaiyanqi/vclogg2/wiki/Build-and-Release)。

## macOS

安装 Xcode 与 Command Line Tools。以下配置示例假定 Xcode 位于标准位置：

```bash
xcode-select --install
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
xcodebuild -version
./scripts/build-debug.sh
./target/debug/vclogg2
```

已安装 Command Line Tools 时无需重复安装。若 Xcode 首次启动仍有组件或许可待处理，先在 Xcode 中完成。当前 Actions 使用 macOS 15 ARM64；其他系统版本需自行验证。

Release 构建：

```bash
./scripts/build-release.sh
```

## Linux（Ubuntu / Debian）

先安装与 Ubuntu 22.04 Actions 一致的原生依赖：

```bash
sudo apt-get update
sudo apt-get install --yes --no-install-recommends \
  build-essential clang cmake libfontconfig-dev libglib2.0-dev libssl-dev \
  libvulkan1 libwayland-dev libx11-dev libx11-xcb-dev libxcb1-dev \
  libxkbcommon-x11-dev pkg-config
./scripts/build-debug.sh
./target/debug/vclogg2
```

Release 使用 `./scripts/build-release.sh`。运行需要可用的图形桌面和兼容的渲染驱动；编译成功本身不证明虚拟机或远程桌面的 GPU 路径正常。

## 脚本对应关系

| 脚本（.sh / .ps1） | 实际工作 |
| --- | --- |
| build-debug | `cargo build --workspace --locked` |
| build-release | `cargo build --workspace --release --locked` |
| check | fmt 检查 + `cargo check --workspace --all-targets --locked` + 严格 Clippy |
| check-architecture.sh | 检查 crate 依赖方向与模块结构，不编译 |

Debug 二进制在 `target/debug/`，Release 在 `target/release/`，文件名为 `vclogg2`（Windows 带 `.exe`）。Bash 构建脚本会定位仓库；PowerShell 脚本依赖当前目录，因此统一建议从仓库根运行。

## 验证层级

仅检查格式与结构：

```bash
cargo fmt --all -- --check
git diff --check
bash scripts/check-architecture.sh
```

编译分析与 Clippy：

```bash
./scripts/check.sh
```

Windows 使用 `powershell -ExecutionPolicy Bypass -File scripts/check.ps1`。这些检查会编译分析代码，可能构建依赖，不等于“仅文本检查”。显式运行自动测试：

```bash
cargo test --workspace --locked
```

测试、Clippy、二进制构建、实际窗口验收及目标平台打包验证是不同层级，记录结果时分别说明。打包、标签与 Release 发布见[构建与发布](https://github.com/zhaiyanqi/vclogg2/wiki/Build-and-Release)。


源码依据：[rust-toolchain.toml](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/rust-toolchain.toml) · [build-debug.sh](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/scripts/build-debug.sh) · [build-release.sh](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/scripts/build-release.sh) · [check.sh](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/scripts/check.sh) · [ci.yml](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/.github/workflows/ci.yml)。
