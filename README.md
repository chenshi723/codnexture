# Codnexture <img src="assets/icon.png" width="40" align="absmiddle" alt="Codnexture icon" />

**简体中文** · [English](README.en.md) · [开源源码 (`chenshi723/hachineo`)](https://github.com/chenshi723/hachineo) · [文档导航](docs/README.md) · [双旗舰交互官网](https://chenshi723.github.io/codnexture/) · [隐私说明](PRIVACY.md) · [安全策略](SECURITY.md#中文) · [Releases](https://github.com/chenshi723/codnexture/releases) · [Issues](https://github.com/chenshi723/codnexture/issues)

**面向 Android 8.0+ arm64 的免 Root 纯原生本地 AI 编程工作站：内置官方 OpenAI Codex（`codex-app-server` 16KB 页对齐内核）+ 本机 329+ Termux/Linux 工具链 + 原生 Responses / 无损 Chat Completions 双协议兼容 + Shizuku / DroidHand 设备协作 + Android 16+ 原生工作岛——把真正流畅、低噪、数据留在本机的旗舰级 Codex 开发体验装进手机与平板。**

[![Release](https://img.shields.io/github/v/release/chenshi723/codnexture?color=38bdf8&label=release)](https://github.com/chenshi723/codnexture/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/chenshi723/codnexture/total?color=38bdf8)](https://github.com/chenshi723/codnexture/releases)
![Android 8.0+ arm64](https://img.shields.io/badge/Android-8.0%2B_arm64-3ddc84)
[![Obtainium](https://img.shields.io/badge/Obtainium-Track_Updates-7A6AF5)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D)
[![Source](https://img.shields.io/badge/Source-chenshi723%2Fhachineo-16a34a)](https://github.com/chenshi723/hachineo)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

<p align="center">
  <a href="https://github.com/chenshi723/codnexture/releases/latest"><b>下载安装包</b></a>
  &nbsp;·&nbsp; <a href="https://chenshi723.github.io/codnexture/"><b>双旗舰官网 &amp; 30 秒选型</b></a>
  &nbsp;·&nbsp; <a href="#核心能力">核心能力</a>
  &nbsp;·&nbsp; <a href="#双旗舰共存">双旗舰共存</a>
  &nbsp;·&nbsp; <a href="#隐私与安全">隐私与安全</a>
  &nbsp;·&nbsp; <a href="#安装与选包">安装与选包</a>
  &nbsp;·&nbsp; <a href="docs/README.md">文档中心</a>
  &nbsp;·&nbsp; <a href="#常见问题">常见问题</a>
</p>

> [!IMPORTANT]
> **GNU AGPL-3.0 全面开源（无需激活码）**：Codnexture 已正式结束闭源内测，以 **GNU AGPL-3.0** 协议与姐妹工作站 HachiNeo 同源全面开源！完整源码统一托管于 [**`chenshi723/hachineo`**](https://github.com/chenshi723/hachineo)（使用 `ENGINE=codex sh scripts/build.sh` 构建），从 `v0.4.2` 起彻底移除内测激活门禁，下载即用、无广告、无收费墙。本仓库（`chenshi723/codnexture`）继续负责 Codnexture 的官方 Releases、签名更新清单、文档中心与问题反馈；日常交流欢迎加入 **QQ 群 `552933101`**。
>
> **核心隐私承诺**：你的所有对话内容、项目代码、本机文件、OAuth 凭据与 API Key 均**严格留在你的手机本地**，由设备直连官方 OpenAI 或你自行配置的兼容端点——**零聊天、零代码、零密钥经过作者服务器中转**。开源版仅内置一项可随时关闭的**零隐私匿名日活计数**（仅传应用本地随机 UUID、版本号与 Android API 等级，每天最多 1 次，可在「设置 → 通用」一键关闭并清除本地 ID，服务端不存 IP；客户端与服务端源码均在 `chenshi723/hachineo` 公开可审计）。详见 [PRIVACY.md](PRIVACY.md) 与 [SECURITY.md](SECURITY.md#中文)。

<p align="center">
  <img src="assets/hero.jpg" alt="Codnexture 纯原生安卓 OpenAI Codex 开发工作站四大核心优势" width="760" />
</p>

## 核心能力

| 核心维度 | 你在手机与平板上获得的真实体验 | 详细指南 |
|---|---|---|
| **免 Root 原生 Linux 工作站** | 免 Root、免 proot，本机直跑 19 个按需模块共 329 个官方 Termux/Linux 工具包（整包 273 包：`clang 21`、Python 3.14、Node 26、Go 1.27、Rust、OpenJDK 21/`aapt2`/`apksigner`、`git`、`ffmpeg 9` 硬件编码提速 3 倍以上，可选无头 Chromium / Blender / Godot / LibreOffice / `llama.cpp` 等），手机原地写代码、跑编译、打签名 APK；内置多标签真实终端。 | [工具链与内存管家](docs/toolchain-and-memory.zh-CN.md) |
| **144Hz 纯原生界面 & 平板分屏工作岛** | 100% 纯 Java 原生界面，冷启动零常驻 WebView 套壳，暖滚动实测 `p50 3.67 ms` / `0%` 掉帧，跑满 144Hz 高刷；平板与折叠屏解锁三栏分屏工作台（对话并行终端、Git Diff、离线 PDF / Office 与实时 HTML 预览 + 离线 Eruda 点选元素），4 套莫奈动态皮肤 + 10 国语言（含阿拉伯语 RTL 镜像），原生点亮 Android 16/17 全厂商工作岛。 | [大屏分屏与原生工作岛](docs/large-screen.zh-CN.md) |
| **官方 Codex + 16KB 内核与双协议桥** | 基于官方 Codex（`codex-app-server`）与自研 16KB 页对齐静态安卓内核（[`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)，4 项 Apache-2.0 安卓补丁）。支持 ChatGPT 订阅账号（OAuth / DeviceCode）、OpenAI API Key 及多路自定义兼容端点；原生直通 **Responses API**，同时内置本机双向无损 **Chat Completions** 代理（覆盖 18 种 `ResponseItem`、严格 Tool Schema、`apply_patch` 与思考链）。 | [模型接入与双协议桥](docs/providers-and-protocols.zh-CN.md) |
| **大上下文防断连与压缩治理** | 精简静态宿主指令（约 2K 启动上下文开销），避免数万 Token 冗余套壳噪音，大幅提升 Prompt Cache 命中率；内置长任务防断连保护、上下文占比实时可视、`/compact` 与自动压缩水位治理。 | [模型接入与双协议桥](docs/providers-and-protocols.zh-CN.md) |
| **Shizuku & DroidHand + 定时任务** | 可选集成 Shizuku（无线调试免电脑一键激活、`priv` 命令）与 DroidHand 设备协作（默认关闭），支持系统闹钟定时任务（无人值守自动拒绝高危操作）；代码层内置恶意仓库预检、流式密钥脱敏及银行 / 支付宝 / 密码管理器 / 2FA 界面硬拦截。 | [权限说明与安全边界](docs/permissions.zh-CN.md) |
| **内置签名校验自动更新 + Obtainium** | 安装后日常直接在 App「**设置 → 更新**」一键覆盖升级；全程强制官方签名证书锁定（Certificate Pinning）与 SHA-256 完整性核验，并在 GitHub API 限流时自动回退至 Ed25519 签名静态清单兜底；同时支持 Obtainium 追踪。 | [快速上手与选包验签](docs/quick-start.zh-CN.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-light.svg" />
  <img alt="Codnexture 本机沙盒、回环网关与直连模型服务商架构图" src="docs/assets/architecture-light.svg" width="100%" />
</picture>

<p align="center">
  <img src="assets/protocol.jpg" alt="OpenAI 双协议无损传输与安卓 Codex 补丁" width="49%" />
  <img src="assets/features.jpg" alt="Codnexture 全能口袋工作站八大硬核特性全景" width="49%" />
</p>

## 双旗舰共存

Codnexture（`ha.chi.codnexture`）与姐妹工作站 [**HachiNeo**](https://github.com/chenshi723/hachineo)（`ha.chi.neo`）由同一作者维护，共享 144Hz 纯原生底座、329+ 免 Root 工具链与 Android 16+ 原生工作岛，各自专注不同 AI 生态并支持同机双开共存：

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dual-flagship-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/dual-flagship-light.svg" />
  <img alt="HachiNeo 与 Codnexture 双旗舰对比与共存架构" src="docs/assets/dual-flagship-light.svg" width="100%" />
</picture>

- **交互式双旗舰官网（30 秒选型 + 验签命令生成）**：[**chenshi723.github.io/codnexture**](https://chenshi723.github.io/codnexture/)
- **详细对比与双开工作流**：[双旗舰共存与选型指南](docs/dual-flagship.zh-CN.md) · [HachiNeo 文档导航](https://github.com/chenshi723/hachineo/blob/main/docs/README.md)

<p align="center">
  <img src="docs/assets/dual-flagship-banner.png" alt="HachiNeo × Codnexture 双旗舰宣传横幅" width="100%" />
</p>

## 安装与选包

**运行要求**：Android 8.0 及以上、`arm64-v8a`（64 位）设备、建议预留约 4 GB 可用存储空间，**无需 Root**。

### 选择合适的安装包

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/apk-selector-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/apk-selector-light.svg" />
  <img alt="Codnexture targetSdk 28 与 targetSdk 36 选包决策图" src="docs/assets/apk-selector-light.svg" width="100%" />
</picture>

| 安装包 | Target SDK | 适用设备与推荐场景 |
|---|---|---|
| [`codnexture.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 28` | **默认推荐**。适用于 Android 8.0–13 及绝大多数机型，兼容更多本地命令行工具直接执行场景。 |
| [`codnexture-36.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 36` | 适用于严格限制低 `targetSdk` 安装的系统（部分 Android 14–17 严格管控机型或系统提示不兼容时选用），功能完全一致。 |

> 每个官方 Release 均附带完整 `SHA256SUMS.txt` 与签名更新清单，下载前请按 [PRIVACY.md](PRIVACY.md) 核对 SHA-256 与官方签名证书指纹 `851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6`。

### 快速上手

1. **下载与验签**：前往 [Releases (最新版)](https://github.com/chenshi723/codnexture/releases/latest) 下载 `codnexture.apk`（若系统拦截低目标版本安装，改装 `codnexture-36.apk`），或从开源仓库 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) 执行 `ENGINE=codex sh scripts/build.sh` 自行编译。
2. **开箱即用（无需激活码）**：从开源版（`v0.4.2` 及源码自建版）起已彻底移除激活门禁，打开 App 直接按需选择模块化 Linux 工具链即可完成初始化。
3. **配置模型接入**：按需登录 ChatGPT 账号、填写 OpenAI API Key，或添加自定义兼容端点（原生支持 Responses 与无损 Chat Completions）。
4. **后续一键自动更新**：安装后日常升级直接在 App 内「**设置 → 更新**」一键更新（保留所有数据与工具链，自动校验官方签名证书与 SHA-256，支持 Ed25519 签名静态清单兜底），也可添加到 [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D) 追踪新版。

<p align="center">
  <img src="docs/assets/codnexture-beta-card.png" alt="Codnexture 特性总览卡" width="400" />
</p>

## 文档中心与隐私合规

完整文档索引见 **[文档导航 (`docs/README.md`)](docs/README.md)**：

- [快速上手、选包与验签](docs/quick-start.zh-CN.md) · [模型接入、双协议桥与 16KB 内核](docs/providers-and-protocols.zh-CN.md)
- [权限说明与安全边界](docs/permissions.zh-CN.md) · [大屏分屏、折叠屏与原生工作岛](docs/large-screen.zh-CN.md)
- [模块化工具链与内存管家 (`cc-mem`)](docs/toolchain-and-memory.zh-CN.md) · [已知问题与机型兼容](docs/known-issues.zh-CN.md)
- [双旗舰共存与选型指南](docs/dual-flagship.zh-CN.md)

## 隐私与安全

Codnexture 现已以 **GNU AGPL-3.0** 全面开源，**每一行客户端代码、工具链脚本与匿名统计服务端均接受公开审计**：

- **全仓开源可独立复现**：主应用源码托管于 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)（`ENGINE=codex`），零 Gradle 即可直接复现编译；开源同时彻底移除旧内测激活门禁。
- **严格本机数据边界**：所有聊天记录、代码仓库、本地文件、OAuth 凭据与 API Key 均仅存放在手机应用沙盒目录内（声明 `android:allowBackup="false"`），由本机直连你选择的模型服务商，**绝不经作者服务器中转或采集**。
- **可随时关闭的零隐私匿名日活**：为统计开源后的日活规模与版本占比，Codnexture 默认每天最多发送 1 次仅含「本地随机 UUID + 版本号 + Android API 等级」的轻量请求；可在 **设置 → 通用 → 允许发送匿名日活统计** 随时一键关闭并立即删除本地 ID。客户端（[`CodexAnonStats.java`](https://github.com/chenshi723/hachineo/blob/main/android/java/ha/chi/neo/CodexAnonStats.java)）与服务端（[`server/codnexture-stats/server.py`](https://github.com/chenshi723/hachineo/blob/main/server/codnexture-stats/server.py)，不存 IP、每日临时盐零点自动销毁）全部开源可审计。
- **官方签名独立核验**：所有官方 Release 安装包均使用同一签名证书发布（SHA-256 `851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6`），完整数据流清单与验签命令见 **[PRIVACY.md](PRIVACY.md)**；安全策略与私密漏洞报告见 **[SECURITY.md](SECURITY.md#中文)**。
- **开源源码与同源基础组件**：
  - [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)：HachiNeo 与 Codnexture 的统一 **GNU AGPL-3.0** 开源源码仓，完整保留 Apache-2.0 历史基线（`LICENSE-APACHE-2.0` / `NOTICE`）与 7 个 Lean 4.36.0 形式化安全模型（304 条公开定理）。
  - [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)：公开可审计的 Android 16KB 页对齐静态 Codex 编译脚本、4 项安卓适配补丁（Apache-2.0）与构建校验和。

## 常见问题

<details>
<summary><b>1. 还需要领取内测激活码吗？</b></summary>

**不再需要！** Codnexture 已正式以 **GNU AGPL-3.0** 全面开源，从 `v0.4.2`（及开源仓库自建版本）起彻底移除了激活码门禁，下载安装即可直接使用，永久免费无广告。欢迎继续加入 **QQ 群 `552933101`** 交流使用心得与反馈问题。
</details>

<details>
<summary><b>2. 换手机、刷机或重装了怎么办？</b></summary>

已无任何设备激活绑定，换机直接安装即可使用；可通过应用内**端到端加密私有备份**或会话 zip 导出/导入平滑迁移本地数据。
</details>

<details>
<summary><b>3. 为什么有两个 APK（<code>codnexture.apk</code> 和 <code>codnexture-36.apk</code>）？</b></summary>

两者功能完全一致。优先推荐 `codnexture.apk`（`targetSdk 28`），在绝大多数机型上兼容性最好；如果你的 Android 14–17 系统弹窗阻止安装低 `targetSdk` 应用，下载同一版本的 `codnexture-36.apk`（`targetSdk 36`）即可。后续在「设置 → 更新」升级时，应用会自动匹配你当前安装的对应变体。
</details>

<details>
<summary><b>4. 支持哪些手机和平板？需要 Root 吗？</b></summary>

支持 **Android 8.0 及以上**、**arm64（64 位）** 架构的手机、折叠屏与平板（建议预留约 4 GB 存储空间），**完全免 Root**。不支持 32 位 ARM（`armeabi-v7a`）或纯 x86 模拟器。
</details>

<details>
<summary><b>5. 会不会上传我的 API Key、聊天记录或本地代码？</b></summary>

**绝对不会，且全部源码已在 `chenshi723/hachineo` 开源可逐行审查。** 你的提示词、代码、文件、OAuth 凭据与 API Key 只留在设备本地，直连官方 OpenAI 或你填写的兼容端点，不经过作者服务器；可选的匿名日活仅传本地随机 UUID、版本号与 Android API 等级，服务端不存 IP，且随时可在设置中一键关闭。详见 [PRIVACY.md](PRIVACY.md)。
</details>

<details>
<summary><b>6. 发现 Bug、想提建议或提交 PR 去哪里？</b></summary>

使用问题与建议请前往本仓库 [GitHub Issues](https://github.com/chenshi723/codnexture/issues)（请勿粘贴个人 API Key 或凭据）；源码审阅与 Pull Request 请提交至统一开源源码仓 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)；日常交流欢迎加入 **QQ 群 `552933101`**。
</details>

## 许可与开源组件声明

- **GNU AGPL-3.0 开源许可（[LICENSE](LICENSE)）**：Codnexture 与 HachiNeo 统一以 **GNU Affero General Public License v3.0（AGPL-3.0）** 在 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) 开源发布，同时完整保留历史 Apache-2.0 基线（[LICENSE-APACHE-2.0](LICENSE-APACHE-2.0) / [NOTICE](NOTICE)）。
- **核心开源与可审计组件**：
  - [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)（**GNU AGPL-3.0**）：双引擎完整 Android 客户端、本地网关、Lean 4 形式化模型与匿名日活服务端源码。
  - [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)（**Apache-2.0**）：16KB 页对齐静态 Android Codex 构建脚本与 4 项补丁。
  - **OpenAI Codex CLI**（`codex` / `codex-app-server`，**Apache-2.0**）。
  - **第三方组件**：Termux 模块化 Linux 包（MIT / BSD / Apache-2.0 / GPL / LGPL）、AndroidX（Apache-2.0）、Shizuku API（MIT）、Mozilla `pdf.js`（Apache-2.0）、Eruda（MIT）、GNU C Library 动态加载器（LGPL-2.1-or-later）与 7-Zip（LGPL-2.1-or-later / BSD）。

## 免责声明

- Codnexture 是独立开发的第三方开源 Android 客户端项目，与 **OpenAI** 无任何隶属、赞助或官方合作关系。
- 本项目不提供、不代付、不转售任何模型账号或 API 额度；用户需自行准备合法的官方账号、API Key 或合规的自定义兼容端点，并遵守对应服务商的使用条款与法律法规。
- 本仓库（`chenshi723/codnexture`）托管官方 Releases、签名更新清单、文档中心与问题反馈，完整源码位于 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)，开源许可条款见 [LICENSE](LICENSE)。
