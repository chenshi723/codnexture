# Codnexture <img src="assets/icon.png" width="40" align="absmiddle" alt="Codnexture icon" />

**简体中文** · [English](README.en.md) · [隐私与安全](PRIVACY.md) · [Releases](https://github.com/chenshi723/codnexture/releases) · [Issues](https://github.com/chenshi723/codnexture/issues)

**面向 Android 8.0+ arm64 的免 Root 纯原生本地 AI 编程工作站：内置官方 Codex（`codex-app-server`）+ 本机 Termux/Linux 工具链 + OpenAI Responses / Chat Completions 双协议兼容 + Shizuku / DroidHand 设备协作——把真正流畅、低噪、数据留在本机的旗舰级 Codex 开发体验装进手机与平板。**

[![Release](https://img.shields.io/github/v/release/chenshi723/codnexture?color=38bdf8&label=release)](https://github.com/chenshi723/codnexture/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/chenshi723/codnexture/total?color=38bdf8)](https://github.com/chenshi723/codnexture/releases)
![Android 8.0+ arm64](https://img.shields.io/badge/Android-8.0%2B_arm64-3ddc84)
[![Obtainium](https://img.shields.io/badge/Obtainium-Track_Updates-7A6AF5)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D)
[![免费内测](https://img.shields.io/badge/%E5%85%8D%E8%B4%B9%E5%86%85%E6%B5%8B-QQ_552933101-f97316)](#安装与选包)
[![License](https://img.shields.io/badge/License-Proprietary-64748b)](LICENSE)

<p align="center">
  <a href="https://github.com/chenshi723/codnexture/releases/latest"><b>下载安装包</b></a>
  &nbsp;·&nbsp; <a href="#核心能力">核心能力</a>
  &nbsp;·&nbsp; <a href="#隐私与安全">隐私与安全</a>
  &nbsp;·&nbsp; <a href="#安装与选包">安装与选包</a>
  &nbsp;·&nbsp; <a href="#常见问题">常见问题</a>
  &nbsp;·&nbsp; <a href="https://github.com/chenshi723/codnexture/issues">反馈问题</a>
</p>

> [!IMPORTANT]
> **免费内测说明**：Codnexture 当前处于**免费内测**阶段，不收费、无广告、无内购。请加入 **QQ 群 `552933101`** 免费领取激活码。启用免费激活码**仅用于防止未经授权的二次打包、篡改与倒卖，并让早期内测反馈可控**，绝非收费门槛。
>
> **核心隐私承诺**：你的所有对话内容、项目代码、本机文件、OAuth 凭据与 API Key 均**严格留在你的手机本地**，由设备直连官方 OpenAI 或你自行配置的兼容端点——**零聊天、零代码、零密钥经过作者服务器中转**。激活校验仅核验激活码与租约状态，完整说明与官方签名指纹核验方式见 [PRIVACY.md](PRIVACY.md)。

<p align="center">
  <img src="assets/hero.jpg" alt="Codnexture 纯原生安卓 OpenAI Codex 开发工作站四大核心优势" width="760" />
</p>

## 核心能力

| 核心维度 | 你在手机与平板上获得的真实体验 |
|---|---|
| **免 Root 原生 Linux 工作站** | 免 Root、免 proot，本机直跑 19 个按需模块共 329+ 个官方 Termux/Linux 工具包（`clang`、Python、Node.js、Go、Rust、OpenJDK/`aapt2`/`apksigner`、`git`、`ffmpeg`、可选无头 Chromium / Blender / LibreOffice 等），手机原地写代码、跑编译、打签名 APK；内置多标签真实终端，原生图形对话与 `codex` TUI 双形态随心切换。 |
| **144Hz 纯原生零套壳界面 & 平板分屏** | 100% 纯 Java 原生界面，冷启动零常驻 WebView 套壳，暖滚动实测 `p50 3.67 ms` / `0%` 掉帧，跑满 144Hz 旗舰高刷；平板与折叠屏解锁三栏分屏工作台（对话并行终端、Git Diff、离线 PDF / Office 与实时 HTML 预览，内置离线 Eruda 点选页面元素直接发给 AI 修改），配备 4 套莫奈动态皮肤与 10 国语言（含阿拉伯语 RTL 镜像）。 |
| **官方 Codex 登录 + 多自定义兼容接口** | 基于官方 Codex（`codex-app-server`）并搭载自研 16KB 页对齐静态编译安卓内核（原生兼容 Android 15–17）。支持 ChatGPT 订阅账号、OpenAI 官方 API Key 及多路自定义兼容端点自由切换；原生直通 **Responses API**，同时内置双向无损 **Chat Completions** 本地代理，完整保留工具 Schema、`apply_patch` 与思考链。 |
| **大上下文防断连与压缩治理** | 告别开局数万 Token 冗余噪音，Codex 极简底座配静态短宿主说明大幅提升 Prompt Cache 命中率与首轮聚焦度；内置长任务防断连保护、上下文占比实时可视、`/compact` 原生压缩与自动压缩水位治理，多轮长程开发稳健闭环。 |
| **Shizuku & DroidHand 设备协作 + 定时任务** | 可选集成 Shizuku（无线调试免电脑一键激活、`priv` 命令）与 DroidHand 设备协作能力，支持系统闹钟定时唤醒执行任务（无人值守自动拒绝高危操作），并原生点亮 Android 16/17 全厂商工作岛；代码层内置恶意仓库预检、流式密钥脱敏及银行 / 支付 / 密码管理器 / 2FA 界面硬拦截。 |
| **内置签名校验自动更新 + Obtainium 支持** | 首次从 Releases 安装后，后续新版直接在 App「**设置 → 更新**」一键检查并覆盖更新；全程强制官方签名证书锁定（Certificate Pinning）与 SHA-256 完整性核验，并在 GitHub API 限流时自动回退至 Ed25519 签名静态清单兜底；同时支持 Obtainium 追踪。 |
| **双旗舰同机共存** | 独立包名 `ha.chi.codnexture`，可与姐妹项目 [HachiNeo](https://github.com/chenshi723/hachineo) 同机安装、并行运行、互不干扰；免费无广告，不含任何第三方统计或广告 SDK。 |

<p align="center">
  <img src="assets/protocol.jpg" alt="OpenAI 双协议无损传输与安卓 Codex 补丁" width="49%" />
  <img src="assets/features.jpg" alt="Codnexture 全能口袋工作站八大硬核特性全景" width="49%" />
</p>

## 安装与选包

**运行要求**：Android 8.0 及以上、arm64（64 位）设备、建议预留约 4 GB 可用存储空间，**无需 Root**。

### 选择合适的安装包

| 安装包 | Target SDK | 适用设备与推荐场景 |
|---|---|---|
| [`codnexture.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 28` | **默认推荐**。适用于 Android 8.0–13 及绝大多数机型，兼容更多本地命令行工具直接执行场景。 |
| [`codnexture-36.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 36` | 适用于严格限制低 `targetSdk` 安装的系统（部分 Android 14–17 严格管控机型或系统提示不兼容时选用），功能与常规版完全一致。 |

### 快速上手

1. **下载安装**：前往 [Releases](https://github.com/chenshi723/codnexture/releases/latest) 下载 `codnexture.apk` 并安装（若系统拦截低目标版本安装，改装同一发布页的 `codnexture-36.apk`）。
2. **免费领码激活**：加入 **QQ 群 `552933101`** 免费领取内测激活码，打开 App 完成激活与首次工具链按需安装。
3. **配置模型接入**：在设置中按需登录官方账号、填写 OpenAI API Key，或添加你自己的合规自定义兼容端点（原生支持 Responses 与 Chat Completions）。
4. **后续一键自动更新**：安装一次之后，日常升级直接在 App 内「**设置 → 更新**」即可自动检测并覆盖安装（保留所有数据与工具链，自动校验官方签名证书与 SHA-256，支持 Ed25519 签名静态清单兜底应对国内限流），也可一键添加到 [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D) 追踪新版。

## 隐私与安全

我们完全理解：对于一款拥有本地终端与可选设备协作能力的闭源 Android 应用，**信任必须建立在清晰边界与可独立核验的事实之上**。

- **为什么选择闭源发布**：仅用于保护内测阶段的完整分发秩序，防止未经授权的套皮换名、恶意改包与二次倒卖；应用本体保持免费无广告。
- **严格本机数据边界**：所有聊天记录、代码仓库、本地文件、OAuth 凭据与 API Key 均仅存放在手机的应用沙盒目录内（声明 `android:allowBackup="false"`），由本机直连你选择的模型服务商，**绝不经作者服务器中转或采集**。
- **官方签名独立核验**：所有官方 Release 安装包均使用同一签名证书发布，你随时可以通过 `apksigner` / `keytool` 核对证书 SHA-256 指纹。完整数据流清单、权限边界与验签命令请查阅 **[PRIVACY.md](PRIVACY.md)**。
- **开源基础组件透明支撑**：
  - [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)：公开可审计的 Android 16KB 页对齐静态 Codex 编译脚本、4 项安卓适配补丁（Apache-2.0）与构建校验和。
  - [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)：同作者姐妹开源 Antigravity 编程工作站，包含共享底层工程架构说明与 Lean 4 形式化验证模型。

## 常见问题

<details>
<summary><b>1. 内测激活码怎么领？需要收费吗？</b></summary>

**完全免费，不收费。** 加入 **QQ 群 `552933101`** 按群内说明领取即可。设置免费激活码只是为了防止盗版二次打包倒卖，并让早期内测问题能被及时跟进修复。
</details>

<details>
<summary><b>2. 换手机、刷机或重装了怎么办？</b></summary>

正常的换机或重装迁移不会影响使用；如果遇到激活状态需要解绑或协助，直接在 QQ 群 `552933101` 联系管理员处理即可。
</details>

<details>
<summary><b>3. 为什么有两个 APK（<code>codnexture.apk</code> 和 <code>codnexture-36.apk</code>）？</b></summary>

两者功能完全一致。优先推荐 `codnexture.apk`（`targetSdk 28`），在绝大多数机型上兼容性最好；如果你的 Android 14–17 系统弹窗阻止安装低 `targetSdk` 应用，下载同一版本的 `codnexture-36.apk`（`targetSdk 36`）即可。后续在「设置 → 更新」升级时，应用会自动匹配你当前安装的对应变体。
</details>

<details>
<summary><b>4. 支持哪些手机和平板？需要 Root 吗？</b></summary>

支持 **Android 8.0 及以上**、**arm64（64 位）** 架构的手机、折叠屏与平板（建议预留约 4 GB 存储空间），**完全免 Root**。不支持 32 位 ARM（armeabi-v7a）或纯 x86 模拟器。
</details>

<details>
<summary><b>5. 闭源版本会不会上传我的 API Key、聊天记录或本地代码？</b></summary>

**绝对不会。** 你的提示词、代码、文件、OAuth 凭据与 API Key 只留在设备本地，直连官方 OpenAI 或你填写的兼容端点，不经过作者服务器；激活服务仅检查激活码与租约有效性。详细网络出站表与签名核验方法请见 [PRIVACY.md](PRIVACY.md)。
</details>

<details>
<summary><b>6. 发现 Bug 或想提功能建议去哪里？</b></summary>

请优先前往 [GitHub Issues](https://github.com/chenshi723/codnexture/issues) 按模板提交（请勿粘贴个人 API Key 或凭据）；日常交流与领取激活码请直接加 **QQ 群 `552933101`**（请勿在 Issues 中申请激活码）。
</details>

## 免责声明

- Codnexture 是独立开发的第三方 Android 客户端项目，与 **OpenAI** 无任何隶属、赞助或官方合作关系。
- 本项目不提供、不代付、不转售任何模型账号或 API 额度；用户需自行准备合法的官方账号、API Key 或合规的自定义兼容端点，并遵守对应服务商的使用条款与法律法规。
- 本仓库仅用于官方二进制发布、更新托管、隐私说明与问题反馈，软件使用条款见 [LICENSE](LICENSE)。
