# 模块化 Linux 工具链与内存管家（`cc-mem`）

[English](toolchain-and-memory.md) · **简体中文** · [文档导航](README.md) · [首页](../README.md)

Codnexture 在应用私有空间中直接运行一套真正在本机执行的 Linux 工具链——**免 Root、免 proot**——并配合 `cc-mem` 内存管家，防止大工程编译、媒体转码或渲染任务中途被系统内存回收连坐杀掉。

---

## 1. 免 Root 19 模块 Linux 工具链（共 329 个官方包）

所有工具包均来自官方 Termux 仓库及高校镜像（经 Termux PGP 公钥与钉死 SHA-256 核验），通过等长前缀重定位直接在 ARM64 Android 上原生运行：

| 模块覆盖 | 代表工具 |
|---|---|
| **基础与 CLI** | `bash`、`git`、`git-lfs`、`tmux`、`ripgrep`、`fd`、`jq`、`curl`、`openssh` |
| **编译与安卓打包** | `clang 21`、`cmake`、`ninja`、`OpenJDK 21`、`aapt2`、`d8`、`apksigner`（直接在手机原地编出签名 APK） |
| **多语言运行时** | Python 3.14（`uv`、`ruff`）、Node 26（`bun`、`deno`、`pnpm`）、Go 1.27、Rust、Kotlin/Scala/Maven、PHP 8.5、Erlang/Elixir、Lisp/Scheme、Nim/Crystal/D、Haskell |
| **音视频与图形** | 支持 `h264_mediacodec` 硬件编码的 `ffmpeg 9`（相比软编提速 3 倍以上）、GPU 辅助工具 |
| **Ed25519 验签可选大组件** | 无头 Chromium、GitHub CLI（`gh`）、Blender 3D、Godot、LibreOffice、Pandoc、中英 OCR、LaTeX（Tectonic）、本地 `llama.cpp`、OpenSCAD、Octave、科学计算 Python 与 GPU 驱动 |
| **硬件调试** | 插上 OTG 线即可用 `usb-adb` 调试另一台安卓设备 |

- **下载信任链**：支持分片断点续传，并分别校验钉死 SHA-256、Termux `Release.gpg` PGP 签名与内置 Ed25519 公钥签名的组件索引（`components.json.sig`）。

---

## 2. 纯原生界面的内存表现

- **冷启动零常驻 WebView**：打开 Codnexture 并在会话抽屉、对话时间线、输入栏和文件树中使用时，**不会拉起任何 Chromium 渲染进程**。
- **D 类工具按需创建与自动回收**：仅在你主动打开文档查看器、终端或实时 HTML/Eruda 预览等 D 类工具时，才在隔离虚拟源中按需创建加固 WebView，并在闲置或内存紧张时自动释放。
- **首次滚动的 HWUI/Skia 预热**：冷启动后首次滚动超长对话时，`PSS` 会一次性上升（其中 **95% 以上**属于 Android HWUI/Skia 字形缓存与 GPU 纹理，并非内存泄漏），预热完成后曲线平直稳定，保持 `p50 3.67 ms` / `0%` 掉帧。

---

## 3. 正确看内存：`MemAvailable` 与 `lmkd` 排查

不要被 `free` 命令里偏高的“已用内存”吓到——Linux 会把空闲内存当作可随时回收的文件缓存。判断真正可用余量应看 `/proc/meminfo` 中的 **`MemAvailable`**（开启 Shizuku 后也可运行 `priv 'dumpsys meminfo'`）。

如果重任务中途被系统强杀，可查看 Android 低内存杀手（`lmkd`）事件（需开启 Shizuku）：

```sh
priv 'logcat -d -b events' | grep -E 'killinfo|am_mem_factor|am_kill'
```

---

## 4. 在重任务中使用 `cc-mem`

`cc-mem` 默认关闭，可在设置中配合 Shizuku 启用，避免后台闲杂应用自启抢光内存：

- `cc-mem status`：查看当前内存占用大户、系统受保护角色与可清理后台包。
- `cc-mem clear`：停止白名单之外的后台应用（`am stop-app`），并自动基于 `packageDependencies` 与 `ContentProvider` 依赖图保护前台/分屏应用、桌面、输入法、无障碍、VPN 与 WebView 提供方。
- `cc-mem run -- <命令>`：开跑前先清场，运行期间每 2 秒巡检并强停（`am force-stop`）偷跑复活的后台应用。
- `cc-mem tame <包名>`：将顽固自启应用设为 `restricted` 后台限制（`cc-mem untame <包名>` 还原）。

> **提示**：对于需要实时收消息的聊天或邮箱应用，运行 `cc-mem clear` / `run` 前请先加入白名单。
