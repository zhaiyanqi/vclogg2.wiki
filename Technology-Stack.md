# 技术栈

## 工作区与依赖

| 层 / 技术 | 在项目中的作用 |
| --- | --- |
| Rust stable、Edition 2024、Cargo workspace | 原生程序、三层 crate、统一依赖与构建 |
| GPUI、gpui_platform | 窗口、事件、实体、布局、文本与 GPU 呈现 |
| GPUI Component、gpui-base、组件资源 | 菜单、输入、对话框、设置和主题等桌面组件 |
| Rayon | CPU 搜索并行和文件准备工作 |
| Aho-Corasick、regex、memchr | 多字面量匹配、正则与字节扫描 |
| chardetng、encoding_rs | 自动编码检测与传统编码转码 |
| roaring / RoaringTreemap | 压缩源行集合、命中和选择集合 |
| rusqlite（bundled SQLite） | SQLite/WAL、会话和设置事务、schema 迁移 |
| notify | 当前活动日志的原生目录变化通知 |
| SHA-256 | 内容/缓存校验及稳定摘要 |
| serde、serde_json、UUID | 配置与过滤器交换、稳定身份 |
| reqwest、Rustls、url | 可选云端过滤器 HTTP 接口 |
| async-channel、GPUI Task | 后台工作与前台发布协调 |
| log、chrono | 有界应用日志、日期和构建信息展示 |
| windows-sys、objc2、x11rb、raw-window-handle | Windows/macOS/Linux 原生集成 |
| Bash、PowerShell、Inno Setup、GitHub Actions | 本地构建、打包、签名和发布 |

## 三层组织

```text
crates/vclogg-app     Cargo 包名和可执行文件名：vclogg2
    ├── vclogg-core  文件、索引、解码、搜索、压缩结果集
    └── vclogg-data  SQLite、缓存生命周期、路径编码、状态记录
```

core 不依赖 app/data，data 不依赖 app，core/data 不依赖 GPUI。`vclogg-app` 是目录名称，执行 Cargo 包选择时应使用 `-p vclogg2`。

## 版本策略

`rust-toolchain.toml` 选择 stable，并安装 rustfmt 与 Clippy。`Cargo.lock` 保存可复现依赖；GPUI 来自 Zed Git 仓库，组件来自 GPUI Component 的指定 revision。查阅锁文件可以取得实际解析的提交和版本，不应把 workspace 中的范围声明当成精确锁定版本。

当前代码直接依赖 GPUI、gpui-base、gpui-component 等分层包；没有依赖名为 `gpui-kit` 的统一 facade crate。文档以 Cargo manifest 为准。

## 本地上游补丁

- `vendor/block`：修正 block 0.1.6 外部静态声明的未来兼容性问题，通过 `[patch.crates-io]` 使用。
- `vendor/gpui-base`：固定单行输入框的纵向滚动偏移，避免绘制时的文字跳动；横向滚动与多行编辑保留。
- vendored 源码随附的 README 和第三方许可证保留在原处。升级依赖前，应核对补丁是否已被上游覆盖。

技术选型对应的运行时责任见[架构](https://github.com/zhaiyanqi/vclogg2/wiki/Architecture)，构建环境见[源码构建](https://github.com/zhaiyanqi/vclogg2/wiki/Building)。


源码依据：[Cargo.toml](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/Cargo.toml) · [Cargo.lock](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/Cargo.lock) · [rust-toolchain.toml](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/rust-toolchain.toml) · [README.vclogg.md](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/vendor/gpui-base/README.vclogg.md)。
