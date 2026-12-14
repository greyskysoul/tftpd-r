<div align="center">
  <img src="crates/tftpd-r-gui-slint/ui/icons/app-icon.png" alt="TftpdR 图标" width="180" height="180">
  <h1>TftpdR</h1>
  <p>纯 Rust 实现的只读 TFTP（RFC 1350）服务器，提供无头 daemon 与原生 Slint 桌面面板。</p>
  <p>
    <a href="https://github.com/greyskysoul/tftpd-r/actions/workflows/ci.yml"><img src="https://github.com/greyskysoul/tftpd-r/actions/workflows/ci.yml/badge.svg" alt="CI 状态"></a>
    <a href="https://github.com/greyskysoul/tftpd-r/releases/latest"><img src="https://img.shields.io/github/v/release/greyskysoul/tftpd-r?display_name=tag&label=release" alt="最新 Release"></a>
    <a href="https://github.com/greyskysoul/tftpd-r/releases"><img src="https://img.shields.io/github/downloads/greyskysoul/tftpd-r/total?label=downloads" alt="GitHub 下载量"></a>
  </p>
</div>

> [English README](https://github.com/greyskysoul/tftpd-r/blob/main/README.md) · 本文档为中文介绍；配置示例和 CLI 参数保留英文。

TftpdR 是一个**只读** TFTP（RFC 1350）服务器，使用 Rust 编写，包含无头 daemon 和原生 [Slint](https://slint.dev/) 桌面面板。

> **当前版本：0.4.0。** 已实现并测试 RRQ 下载、选项协商、路径沙箱、daemon CLI 与嵌入式 GUI。桌面面板支持英文/简体中文（可在设置中选择跟随系统、英文或简体中文）及浅色/深色主题；设置面板按“服务端/外观”分区，并记住最近根目录。面板可在启动时自动启动 TFTP 服务（默认开启；首次启动或配置无效时不启动），运行中关闭窗口可选择关闭并退出、在后台运行或取消，后台模式通过通知区域图标恢复窗口；重复启动会先询问是否显示已有窗口、启动新实例或取消，提示为独立小窗口。WRQ 上传、daemon IPC 和 Windows Service 打包明确**不在**此版本范围内；TFTP 协议、TOML 配置和安全默认值不变。详见[功能范围](#功能范围与非目标)和 [0.4.0 发布说明](.github/release-notes/0.4.0.md)。0.4.0 之后的下一个补丁把 `block_size` 默认上限改为协议最大值 `65464`（设置页改为下拉框，首项为 `Default (65464)`），以便 UEFI/PXE 客户端协商更大的块大小；协议、TOML 字段和安全默认值仍不变，详见 [ADR 0019](docs/adr/0019-default-block-size-maximum.md)。面板启动时自动启动服务的决策见 [ADR 0020](docs/adr/0020-gui-auto-start.md)。

## 界面截图

<p align="center">
  <img src="docs/screenshots/main-window-zh-light.png" alt="主界面（简体中文、浅色主题）：服务运行中，显示监听地址、根目录、活动日志和传输列表" width="880">
  <br>
  <sub>主界面（简体中文、浅色主题）：服务运行中，显示监听地址、根目录、活动日志和传输列表</sub>
</p>

<p align="center">
  <img src="docs/screenshots/settings-zh-light.png" alt="设置面板（简体中文、浅色主题）：左侧服务端/外观导航，服务端页含绑定地址、端口、根目录历史、传输限制" width="780">
  <br>
  <sub>设置面板（简体中文、浅色主题）：左侧服务端/外观导航，服务端页含绑定地址、端口、根目录历史、传输限制</sub>
</p>

## 下载

Windows 和 Linux 的 x64、arm64 预编译压缩包可在[最新 Release](https://github.com/greyskysoul/tftpd-r/releases/latest)中获取。每个压缩包包含 `tftpd-r-server` daemon、`tftpd-r` 面板、`config.example.toml`、`README.md` 和两个许可证文件，不包含独立的 `.ico` 文件。`SHA256SUMS` 覆盖全部发布文件。

协议引擎和 daemon 可跨平台运行；桌面面板需要图形会话（Linux 下为 X11 或 Wayland）。

## 功能范围与非目标

已实现：

- 通过 UDP 提供 RFC 1350 RRQ（读取）传输；每个会话使用独立 TID socket。
- 支持 RFC 2347/2348/2349 选项协商：`blksize`、`timeout`、`tsize`，仅支持 `octet` 模式。明确拒绝 `netascii` 和 `mail`，不会静默按 `octet` 处理。
- 支持块编号回绕、整块文件的零长度终止 DATA、有限重传、重复 ACK 容错、未知 TID 的 ERROR 5，以及重复请求重发而不创建第二个会话。
- 根目录文件沙箱：拒绝路径穿越、盘符、设备路径、NTFS ADS、Windows 保留设备名和 reparse point（符号链接/联接点）。兼容旧客户端 `get /file.bin` 形式的前导 `/` 或 `\\`，映射到配置根目录，仍执行完整路径校验。
- 单端口监听一个或多个 UDP 地址（默认 `127.0.0.1:69`）；绑定全有或全无。特权端口绑定失败会提示选择非特权端口，不会自动提权或切换端口。
- 会话总数及单 peer 并发数、传输时长、文件大小和事件环均有上限。
- 无头 daemon：TOML 配置、`check-config`、`print-default-config`、结构化日志以及 Ctrl-C / Ctrl-Break / SIGTERM 优雅关闭。
- 原生 Slint GUI：服务状态、启动/停止、设置、活动日志、传输列表和最近目录选择；使用相同配置校验规则。设置面板用左侧导航把服务端设置与外观/语言设置分开；面板支持英文和简体中文（默认跟随系统，也可在“外观”页固定选择），并提供跟随系统/浅色/深色主题；GUI 默认不预设根目录，并记忆最近成功启动或保存的根目录；可在“服务端”页设置面板启动时自动启动 TFTP 服务（默认开启，首次启动和配置无效时不启动）。
- 重复启动面板时不会静默再开一个实例：检测到已有面板在运行会先询问“显示程序窗口 / 启动新实例 / 取消”。询问窗口是独立的小窗口，不会闪出完整面板；显示程序窗口通过本地状态目录中的一次性请求/应答完成，不新增网络监听；`--new-instance` 可跳过询问，`--activate-only` 只显示已有窗口后退出（[ADR 0017](docs/adr/0017-single-instance-prompt.md)、[ADR 0018](docs/adr/0018-tray-icon-and-close-choice.md)）。
- 关闭窗口时若服务端仍在运行，会提示“关闭并退出 / 在后台运行 / 取消”。选择后台运行会隐藏窗口并保留服务，通知区域出现图标，可从中恢复窗口或退出；后台实例同样能被重复启动检测和 `--activate-only` 呼出（[ADR 0018](docs/adr/0018-tray-icon-and-close-choice.md)）。
- 产品图标采用 Material `dns` 图形，用于面板与任务栏。标题栏、关于对话框、窗口/任务栏图标和两个 exe 的 PE 图标使用同一套几何（256 圆角 56、字形框 192）和同一层顶部高光；面板内标记由 Slint 向量重绘并按 75% 视窗（可见墨迹 56.25%）缩放。图标来源与许可说明见 [`ui/icons/README.md`](crates/tftpd-r-gui-slint/ui/icons/README.md)。

本版本刻意不实现（详见 `docs/adr/`）：

- **WRQ 上传**：配置 `allow_upload = true` 会被拒绝，服务端对 WRQ 返回 ERROR 2。上传需先完成单独安全评审与原子临时文件设计。
- **IPC / GUI 托管 daemon**：GUI 以嵌入模式运行服务，尚无 named-pipe 协议（[ADR 0004](docs/adr/0004-embedded-only.md)）。
- Windows Service 注册、自动更新、远程管理与用户/角色管理。通知区域图标依赖桌面环境：Windows 使用 `Shell_NotifyIcon`，Linux/BSD 使用 StatusNotifierItem（需要支持该规范的桌面或扩展，例如 GNOME 的 AppIndicator 扩展）；尚未在 Linux 桌面验证。
- `netascii` 模式（[ADR 0006](docs/adr/0006-octet-only.md)）。

默认端口 69、多地址监听及 GUI 的首次运行行为分别见 [ADR 0007](docs/adr/0007-default-port-69.md)、[ADR 0008](docs/adr/0008-multiple-bind-addresses.md)、[ADR 0009](docs/adr/0009-gui-first-run-and-auto-restart.md)。GUI 根目录记忆、日志导出、目录选择器预热、多语言/主题决策、重复启动检测以及通知区域/关闭选择分别见 [ADR 0012](docs/adr/0012-gui-root-selection-and-memory.md)、[ADR 0013](docs/adr/0013-gui-activity-log.md)、[ADR 0014](docs/adr/0014-prewarmed-folder-picker-helper.md)、[ADR 0015](docs/adr/0015-gui-language-and-theme.md)、[ADR 0017](docs/adr/0017-single-instance-prompt.md)、[ADR 0018](docs/adr/0018-tray-icon-and-close-choice.md)。

## 系统要求

- Rust **1.100.0** 是本工作区开发与验证使用的工具链；尚未声明 MSRV，未测试更旧的编译器。
- Windows 10/11 为主要目标。协议引擎跨平台，完整测试也在 CI 的 Linux 环境运行；桌面面板目前仅在 Windows 手动运行验证。
- Windows 构建需要 linker：默认 `x86_64-pc-windows-msvc` 工具链使用 MSVC Build Tools（`link.exe`），`x86_64-pc-windows-gnu` 使用 MinGW-w64。GNU 构建还需要 MinGW-w64 binutils 的 `windres`。验证记录见[测试文档](docs/testing.md)。

## 构建

```powershell
cargo build --workspace            # debug
cargo build --workspace --release  # release binaries in target\release
```

`target\release` 下生成 `tftpd-r-server`（daemon）和 `tftpd-r`（面板）；Windows 上带 `.exe` 后缀。

Release 使用优先减小体积的配置（`opt-level = "z"`、fat LTO、`panic = "abort"` 和符号剥离）。GNU x64 验证构建的 daemon 约 1.01 MiB、GUI 约 8.81 MiB。Release 中 panic 会终止进程，Debug 和测试构建仍使用默认 unwind。daemon 的日志过滤避免引入 `regex` 引擎，详见 [ADR 0010](docs/adr/0010-size-first-release-profile.md) 和 [ADR 0016](docs/adr/0016-log-filter-without-env-filter.md)。

工作区包含三个运行时 crate 和一个构建期辅助 crate：

| Crate | 用途 |
| --- | --- |
| `tftpd-r-core` | 协议、会话引擎、沙箱、配置、事件；不依赖 GUI/daemon/IPC。 |
| `tftpd-r-daemon` | 无头服务端程序：CLI、TOML 配置、日志、优雅关闭。 |
| `tftpd-r-gui-slint` | 原生 Slint 桌面面板；嵌入 `tftpd-r-core`，无需 daemon。 |
| `tftpd-r-build-support` | 构建期生成 Windows 资源，不链接进产物。 |

## 快速开始：daemon

```powershell
# 1. 准备共享目录（示例配置默认使用此目录）
New-Item -ItemType Directory -Force tftp-root | Out-Null
Set-Content tftp-root\hello.txt "hello over tftp"

# 2. 校验配置（不会绑定 socket）
Copy-Item config.example.toml config.toml
cargo run -p tftpd-r-daemon -- check-config --config config.toml

# 3. 前台启动；Ctrl-C 或 Ctrl-Break 可优雅停止
# Linux 绑定 69 端口需要 root/CAP_NET_BIND_SERVICE；Windows 通常允许普通用户绑定，除非该端口已被保留。
# 可通过高端口进行试运行：
cargo run -p tftpd-r-daemon -- serve --config config.toml --bind 127.0.0.1:6969
```

然后让 TFTP 客户端连接 `127.0.0.1:69`（使用上述覆盖参数时为 `127.0.0.1:6969`），请求 `hello.txt`。服务端只读，不接受上传。若权限不足导致端口 69 绑定失败，程序会提示可用的非特权端口；不会自动切换端口或提权。

CLI 命令概览：

```text
tftpd-r-server serve --config config.toml [--bind 0.0.0.0:6969] [--root DIR]
tftpd-r-server check-config --config config.toml
tftpd-r-server print-default-config
```

退出码：`0` 成功，`2` 配置/CLI 校验失败，`1` 启动或运行时服务失败。`--bind`、`--root` 可覆盖配置文件并会再次校验。`TFTPD_R_LOG`（或 `--log`）设置日志级别，例如 `TFTPD_R_LOG=debug`。支持级别（`off`/`error`/`warn`/`info`/`debug`/`trace` 或 `0`–`5`）以及逗号分隔的 `target=level` 指令，例如 `TFTPD_R_LOG=tftpd_r_core=debug,info`；裸 `target` 表示 `target=trace`，目标前缀匹配其下级名称。不支持 span/field 级指令。若未指定裸级别，默认级别仍为 `info`，因此仅有目标指令时会收窄对应目标，不会静默其他日志。非法指令会报告到 stderr 并忽略。详见 [ADR 0016](docs/adr/0016-log-filter-without-env-filter.md)。

兼容旧客户端的 `get /hello.txt`：请求文件名前导 `/` 或 `\\` 会映射到配置根目录，而不是被当作主机绝对路径；`/../secret` 等路径穿越仍会被拒绝。

## 快速开始：GUI

```powershell
cargo run -p tftpd-r-gui-slint
```

GUI 的可执行文件名为 `tftpd-r`。如果当前目录存在 `config.toml`，GUI 会加载但不会改写它。首次启动且没有可用配置时，设置面板会自动打开一次，供用户选择根目录和监听地址；表单默认选中“所有网络”（`0.0.0.0`）。daemon 和 `ServerConfig::default()` 仍采用更保守的回环地址默认值。

GUI **没有默认根目录**。选择目录前，状态栏显示 `No root directory` / `未指定根目录`，设置栏位保持空白；启动或保存时会要求先选择目录，而不是使用 `tftp-root` 之类占位目录。最近一次成功启动或在设置中保存的根目录，会记录到 Windows `%APPDATA%\TftpdR\last-root.txt`（其他系统使用 XDG 配置目录），下次启动时在没有有效 `config.toml` 根目录配置的情况下恢复。有效 `config.toml` 始终优先，适合部署时固定根目录。

### 自动启动

设置 → **服务端** → **面板启动时自动启动 TFTP 服务** 默认勾选。它保存为 `ui-prefs.txt` 中的 `auto-start=`，不是 `config.toml` 的一部分，也不会改变监听地址或根目录。

自动启动只在**非首次启动**且**配置有效**时发生：首次启动（`ui-state.txt` 中没有此前的启动记录）不自动启动，由用户确认设置并手动点击“启动”（没有可用配置时设置面板仍会自动打开）；启动时因缺少可用配置而打开设置面板时不自动启动，以免服务在待确认的设置面板后面抢先运行；`config.toml` 存在但无法读取或校验失败时也不会用回退配置启动；根目录未选择、目录已不存在、端口为 0 或 `ServerConfig::validate` 失败时同样跳过。开发用的 `--smoke-test` 和截图预览不触发自动启动，也不消耗“首次启动”状态。重复启动检测的询问窗口尚未关闭时不会在后台抢先启动服务。启动失败会写入活动日志，面板保持停止状态，与手动启动失败一致。

取消勾选后点击“保存设置”，下一次启动不再自动启动；该选项只影响下一次启动，不会停止当前正在运行的服务。删除 `ui-state.txt` 会重新触发首次启动判定和设置向导。详见 [ADR 0020](docs/adr/0020-gui-auto-start.md)。

### 重复启动

如果已经有一个面板在运行，再次启动会先显示一个模态询问，而不是直接开出第二个窗口：

- **显示程序窗口**（默认）：请求已运行的面板取消最小化并显示到前台，当前进程随即退出。Windows 可能只让任务栏按钮闪烁而不强制抢焦点，此时点击任务栏中的面板即可。
- **启动新实例**：仍启动第二个面板（两个面板共用当前用户的状态文件，但各自拥有独立的嵌入服务与日志）。第二次选择“启动新实例”后，该进程也会登记，后续启动仍会看到询问。
- **取消**：不启动服务，直接退出。

只有已运行面板在 15 秒内有心跳（界面每 3 秒刷新一次锁文件）才会被识别为“正在运行”；崩溃后遗留的锁文件会在之后的下一次启动中被忽略并清理。没有可写状态目录时检测会被跳过并记录 WARN，面板照常启动。

命令行参数：

```text
tftpd-r --new-instance    # 跳过“已在运行”询问，直接启动新面板
tftpd-r --activate-only   # 只请求已有面板显示窗口，然后退出（不创建窗口）
```

`--help` 会列出这两个参数。详细设计见 [ADR 0017](docs/adr/0017-single-instance-prompt.md)。

### 关闭、后台运行与通知区域

服务端处于启动中或运行中时，点击标题栏关闭按钮或按 `Alt+F4` 不会立即退出，而是显示三个选择：

- **关闭并退出**：停止服务并退出程序（仍受 `shutdown_grace_secs` 的优雅关闭时限约束）。
- **在后台运行**：隐藏主窗口但继续提供 TFTP 服务；通知区域出现程序图标。左键单击图标或选择“显示程序窗口”恢复窗口，选择“退出”结束进程。后台实例仍持有单实例心跳，因此再次启动程序、`--activate-only` 或“显示程序窗口”都能把它呼出。
- **取消**：关闭提示，窗口与服务保持原状。

服务端未运行（已停止或启动失败）时，关闭窗口直接退出。关闭提示是主窗口内的模态覆盖层；重复启动检测的提示则是独立的小窗口，两者不共用完整面板。通知区域图标使用 Slint 的 `SystemTrayIcon`：Windows 使用 `Shell_NotifyIcon`，Linux/BSD 使用 StatusNotifierItem（需要桌面支持），macOS 使用 `NSStatusItem`。桌面不支持托盘时，隐藏最后一个窗口会让进程退出，而不会留下没有恢复入口的后台进程；可通过再次启动程序呼出窗口。详见 [ADR 0018](docs/adr/0018-tray-icon-and-close-choice.md)。

### 语言

面板支持**英文和简体中文**。打开设置 → **外观** → **语言**，可选择“跟随系统”“English”或“简体中文”；默认跟随系统：简体中文 locale（`zh`、`zh-CN`、`zh_CN`、`zh-Hans*`、`zh-SG`）显示中文；其他语言（包括繁体中文 `zh-TW`、`zh-HK`、`zh-MO`、`zh-Hant*`）和无法读取 locale 时显示**英文**。

语言选择会立即写入 `ui-prefs.txt`，但当前进程保持启动时的语言——活动日志中的既有行和原生目录/保存对话框标题不会变成另一种语言——**重启面板后生效**，设置页会显示该提示。英文为 `@tr(...)` 源文案，简体中文翻译内嵌于程序，不需要在可执行文件旁部署翻译文件。关于窗口会显示当前语言、可点击的 GitHub 仓库地址（取自 Cargo 包元数据，点击后由系统默认浏览器打开）以及“欢迎提出 issue 和 PR”的提示。`TFTPD_R_GUI_LANGUAGE=en|zh-CN` 仅用于开发测试，不会显示在界面上，并优先于持久化选择。

### 外观

设置 → **外观** → **主题**提供“跟随系统”“浅色”“深色”。默认跟随系统：启动时读取 Windows `AppsUseLightTheme` 或 Linux GNOME `color-scheme` / `GTK_THEME`，跟随系统时每 30 秒重新检查并即时应用，无需重启。手动选择浅色或深色会立即生效并保存到 `ui-prefs.txt`，不受系统主题影响。主题和语言都是显示偏好，与“服务端”页分开；它们不会改变服务配置，也不会重启服务；偏好写入失败时会记录 WARN，但当前会话仍应用所选主题。

### 面板布局与行为

- **窗口与工具栏**：无边框窗口，标题栏含应用名和最小化/最大化/关闭控件。工具栏左侧显示服务状态，提供启动/停止、设置和关于按钮；运行时“启动”切换为“重启”。停止过程异步执行，不阻塞 UI。
- **主区域**：活动日志（最新事件在前）和当前传输列表（文件、客户端、进度、大小、状态）。
- **状态栏**：显示提示或错误、监听地址和当前根目录。点击根目录名可从最近目录中选择；最近目录菜单的“选择…”会立即应用选定目录，“清空”只清除历史，不影响当前根目录。
- **设置面板**：左侧导航分为“服务端”和“外观”两页，使用与 daemon 相同的 `ServerConfig::validate` 规则。服务端页提供端口、多选监听地址、根目录、块大小/超时/最大并发会话，以及“面板启动时自动启动 TFTP 服务”复选框；块大小是预设值下拉框，默认项为协议允许的最大值（65464），若 `config.toml` 里是预设之外的值会原样保留为一个额外条目。根目录输入框旁的时钟按钮会列出最近使用的目录，选中只填入表单，仍需点击保存设置才生效。浏览选择目录同样只填入表单。监听地址共用端口设置，“所有网络”与具体地址互斥。外观页提供主题和语言选择；两页的动作按钮都位于右侧内容区（服务端为“取消/保存设置”，外观为“关闭”），不再使用横跨整张卡片、随页面变化的底部分隔页脚。
- **自动重启**：服务运行且无进行中传输时，保存服务端配置或切换根目录会重启服务；若传输仍在进行，则仅保存新配置并提示手动重启，避免中断下载。切换外观或语言不会重启服务。
- **活动日志**：内存最多保留 500 条，按本地时间显示，消息会合并为单行；级别筛选只隐藏条目，不会删除数据，导出仍包含所有保留记录。导出需用户主动选择保存路径；导出文件包含本地路径和 peer 地址，请谨慎分享。

最近使用的目录最多保存 8 条，存放于 Windows `%APPDATA%\TftpdR\recent-dirs.txt` 或 Unix `$XDG_CONFIG_HOME/tftpd-r/recent-dirs.txt`（默认 `~/.config/tftpd-r/`）。根目录记忆、首次运行标记、面板偏好分别记录于 `last-root.txt`、`ui-state.txt` 和 `ui-prefs.txt`（其中包含 `theme-mode=`、`language=` 与 `auto-start=` 三个键）；`ui-state.txt` 同时记录 `launched=true` 供自动启动判定使用。若用户配置目录不可写，程序会依次回退到可执行文件旁或当前工作目录下的 `.tftpd-r`，并记录 WARN 及实际位置。关闭窗口时若服务端仍在运行会先询问“关闭并退出/在后台运行/取消”；选择关闭并退出时停止嵌入式服务，并在 `shutdown_grace_secs` 限制时间内等待活动传输退出。

## 图标

工具栏、面板和对话框图标来自 [google/material-design-icons](https://github.com/google/material-design-icons)，采用 24×24 `materialicons` 样式，许可证为 Apache-2.0。向量路径以内嵌 Slint `Path` 命令绘制，可在不同尺寸保持清晰。标题栏与关于对话框中的产品标记和 `app-icon.svg`/`.ico`/`.png`/窗口 RGBA 使用相同的圆角、字形框比例与顶部高光，因此面板内、窗口/任务栏和 exe 文件图标外观一致。产品图标与各图标的来源及完整许可证见 [`crates/tftpd-r-gui-slint/ui/icons/README.md`](crates/tftpd-r-gui-slint/ui/icons/README.md) 和 [`crates/tftpd-r-gui-slint/ui/icons/LICENSE`](crates/tftpd-r-gui-slint/ui/icons/LICENSE)。

## 配置

`config.example.toml` 是唯一权威且带注释的配置示例，也被内嵌到 daemon 中（`print-default-config` 输出与该文件完全一致）：

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `port` | `69` | 所有监听地址共用的 UDP 端口。Linux 绑定 69 需要 root / `CAP_NET_BIND_SERVICE`；Windows 通常允许普通用户绑定，除非端口已被保留。权限不足时程序会提示选择其他端口（例如 `6969`），不会自动更改。 |
| `bind_addresses` | `["127.0.0.1"]` | 1–16 个监听地址。`0.0.0.0` / `::` 表示监听该地址族的所有网卡；同族其他地址会被视为冗余。拒绝多播/广播。除非确实要向局域网提供服务，否则建议保持回环地址。 |
| `root_dir` | `tftp-root` | 必须存在且为目录。这是 TOML/daemon 示例默认值；GUI 初始状态不选择根目录。 |
| `allow_upload` | `false` | 当前版本必须为 `false`；设为 `true` 会导致校验失败。 |
| `overwrite` | `false` | 依赖上传功能；当前版本不支持，会被拒绝。 |
| `max_file_bytes` | 64 MiB | 超过限制的文件会被拒绝。 |
| `block_size` | `65464` | 协商 `blksize` 的上限（8..=65464）。默认取 RFC 2348 允许的最大值，UEFI/PXE 等会主动请求更大块大小的客户端不再被压回 512；客户端仍可协商更小的值（不请求 `blksize` 时保持 512）。链路质量差、大 UDP 报文分片严重时可降到 `1468` 等值。 |
| `timeout_secs` | `3` | 默认重传超时（1..=255）；客户端可用 `timeout` 选项覆盖。 |
| `max_retries` | `5` | 传输失败前的重传次数（1..=20）。 |
| `max_sessions` | `16` | 最大并发传输数（1..=1024）；每个 peer IP 同时最多 8 个会话。 |
| `max_transfer_duration_secs` | `3600` | 单次传输硬时限（秒）。 |
| `shutdown_grace_secs` | `5` | 关闭服务时等待传输完成的最长时间（1..=60 秒）。 |
| `event_buffer` | `1024` | 内存事件环容量（16..=65536）。 |

未知配置字段会被拒绝，避免拼写错误时静默使用默认值。0.1.0 配置中的 `bind_address = "127.0.0.1:6969"` 已被 `port` + `bind_addresses` 替代，旧字段会触发 unknown-field 错误。详见 [docs/roadmap.md](docs/roadmap.md) 和 [ADR 0008](docs/adr/0008-multiple-bind-addresses.md)。

## 端口与防火墙

- 服务在所有 `bind_addresses` 地址的 `port` 上监听 **UDP**（默认 `127.0.0.1:69`）。Linux 绑定端口 69 需要 root 或 `CAP_NET_BIND_SERVICE`；Windows 通常允许普通用户绑定，除非端口被系统保留。权限不足时会提示高端口（如 `6969`），不会自动更改配置。监听多个地址时，防火墙需为可访问的地址配置规则。
- 每个传输还会使用一个额外的**临时 UDP 端口**（TID），地址族与接收请求的监听 socket 相同。防火墙需要允许访问监听端口及临时端口返回的流量。Windows Defender Firewall 对有状态/回环流量通常会自动放行，但限制策略可能需要显式规则；本仓库未验证这一点。
- 绑定 `0.0.0.0` 或 `[::]` 会向网络开放服务。TFTP 本身没有身份验证，文件访问范围仅受共享目录与只读策略限制。指定多个具体地址不会额外开放未列出的网卡；任一地址绑定失败都会导致整体启动失败，不会仅部分监听。

## 安全默认值

- 只读，不允许上传；默认绑定回环地址；手写代码不含 `unsafe`。
- 路径沙箱拒绝穿越、盘符、设备名、NTFS ADS 和 reparse point；打开后对 canonical path 做组件级校验。旧客户端的 `/file.bin` 映射至根目录下的文件，不会被视为主机绝对路径。
- 并发数、文件大小、重传次数、传输时长与事件内存均受限。
- 发给客户端的 ERROR 文本不会包含本机路径或原始系统错误；日志文件名会清理并限制长度。
- 自动启动（默认开启）不会改变监听地址或根目录，只跳过手动点击“启动”：服务在第二次及之后的启动中按已保存配置自动监听。由于 GUI 无 `config.toml` 时表单默认为“所有网络”，首次保存后下次启动会在未再确认的情况下向局域网提供服务；状态栏和“停止”按钮始终可见，取消勾选即可恢复手动启动。首次启动、配置无效和 `config.toml` 损坏时不会自动启动。
- TFTP 无加密/认证；路径检查存在 TOCTOU 等残余风险，UDP 源地址也可伪造。请阅读[安全说明](docs/security.md)，不要将服务直接暴露到公网。

## 测试

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo build --workspace --release
```

测试覆盖协议 codec、配置和路径沙箱、30 个 loopback UDP RRQ 集成测试（包括块编号回绕、关闭取消、旧客户端 `/file` 请求、多监听同端口和全有或全无绑定）、daemon CLI/配置集成测试，以及 GUI 控制器、根目录记忆、接口地址解析、目录选择器 UTF-8 协议、地址选择模型、自动启动判定与偏好持久化、自动重启判定、多语言翻译目录、系统主题侦测、单实例锁与请求/应答协议、关闭三选一判定、独立单实例窗口与托盘菜单结构等。**不要将构建通过等同于目标机运行验证**；实际已执行检查及未覆盖项目见[测试文档](docs/testing.md)。

## 运行时依赖

两个二进制只依赖 Windows 系统 DLL 和 Rust 工具链提供的 CRT，不需要额外安装运行时或 redistributable。验证构建使用 GNU 工具链并链接 `msvcrt.dll`；MSVC 构建通常链接 Visual C++ runtime。

验证机器测得的 Release 二进制大小记录于[测试文档](docs/testing.md)，仅作参考，不是验收指标。

## 文档

- [架构说明](docs/architecture.md) — crate 边界、生命周期、数据流与线程模型。
- [安全说明](docs/security.md) — 威胁模型、沙箱和资源限制。
- [测试与验证](docs/testing.md) — 自动化/手动验证记录及未完成验证项。
- [ADR 决策记录](docs/adr/) — 已接受的设计决策。
- [开发指南](AGENTS.md) — 后续维护、开发工作流与不变量（中文）。

## 许可证

本项目依照 Apache License 2.0 或 MIT License（由使用者选择）授权，详见 [LICENSE-APACHE](LICENSE-APACHE) 与 [LICENSE-MIT](LICENSE-MIT)。内嵌 Material Design 图标路径数据使用 Apache-2.0；图标许可与来源说明见 [`crates/tftpd-r-gui-slint/ui/icons/`](crates/tftpd-r-gui-slint/ui/icons/)。
