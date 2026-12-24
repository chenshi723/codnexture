# Security Policy / 安全策略

**English** · [中文](#中文) · [Privacy](PRIVACY.en.md) · [隐私说明](PRIVACY.md) · [Docs Hub](docs/README.md)

## Maintainer

- Security maintainer: `chenshi723/codnexture` maintainers
- To report a security problem, use the private channel under [Reporting a vulnerability](#reporting-a-vulnerability) below.

## Reporting a vulnerability

**Please don't report security problems in public issues or the QQ group.** Report them privately instead:

- **[Report a vulnerability](https://github.com/chenshi723/codnexture/security/advisories/new)** (GitHub private vulnerability reporting). Only you and the maintainer can see it.

Include what you found, how to reproduce it, which version and APK variant (`codnexture.apk` `targetSdk 28` or `codnexture-36.apk` `targetSdk 36`) you tested, and what an attacker would need (for example, another app on the same phone, or local loopback access). A rough report is fine; you don't need a polished write-up.

What happens next:

- You'll get a reply within a few days. The project is maintained by one person, so please be patient.
- Once confirmed, the fix goes into the next release, usually within days.
- After the release, the advisory is published. You'll be credited in the advisory and the release notes, unless you'd rather not be.

## Supported versions

Only the latest release is supported. Fixes are not backported to older builds.

## What counts

Codnexture runs official OpenAI Codex (`codex-app-server`, built from [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k) with 16KB page alignment) on the phone alongside a local loopback gateway and lossless Chat Completions bridge (`127.0.0.1`). Other apps on the same phone can reach loopback ports, so the gateway requires a per-install 256-bit token alongside Host, Origin, and per-request single-use HMAC checks. Things we especially want to hear about:

- getting past the token, Host, Origin, or HMAC checks, or reaching the local gateway / lossless protocol bridge from a web page or another app;
- code in an HTML preview, a downloaded file, a web page, or an isolated on-demand tool container escaping its CSP / `WebMessagePort` / loopback restrictions to reach disallowed gateway routes, gateway cookies, or the app's native bridge;
- path checks that can be escaped (deleting, reading, or sharing outside the intended folder, or symlink traversal);
- SSRF or DNS-pinning bypasses in the local OpenAI-compatible protocol bridge;
- anything that undermines download verification for `codex-app-server`, the modular Termux toolchain, optional components, or in-app APK updates (certificate pinning + SHA-256 + Ed25519 manifest fallback);
- crashing the gateway or wiping data with crafted input.

What the app's permissions are for, and what Codex commands can reach because of them, is explained in [docs/permissions.md](docs/permissions.md).

Not in scope: anything that already requires running arbitrary code as the app (Codex itself can run commands; that's the point of the app), upstream model or CLI bugs in OpenAI Codex itself (report those to OpenAI), and issues that need a rooted or already-compromised phone.

## What protects you, and when it stops

Codnexture has no relay server for your engineering data. It never relays, stores, or sees your conversations, code, or model keys; inference traffic goes directly from your device to OpenAI or your configured compatible endpoint. The optional anonymous daily active counter (opt-out in Settings) transmits only a local random UUID, app version, and Android API level with zero IP storage; full client and server source are open under GNU AGPL-3.0 at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo). What can be protected depends on the state of the phone:

**Ordinary phone, Shizuku only granted to apps you trust.** All of the following hold:

- Other apps can't use the local gateway or protocol bridge: every request requires the per-install token, and Host, Origin, and single-use HMAC checks keep web pages and local squatters out.
- `codex-app-server`, the modular Termux toolkit, optional components, and APK updates are installed only after pinned SHA-256, Termux PGP, Ed25519, or signing-certificate checks pass.
- App data (keys, OAuth tokens, sessions, settings) sits in the app's private storage with `android:allowBackup="false"`.

**One thing to know even then: Codex is you.** Codex and every command it runs execute as the app itself, so they can read anything the app can, including locally stored credentials. That's what makes local execution useful here, and it means a prompt injection (instructions hidden in a web page, repo, or file that Codex reads) can in the worst case reach everything in the app's data. Built-in guardrails pre-check untrusted repositories, redact secrets in streaming output, block banking / wallet / password manager / 2FA / system permission screens in device tools, and auto-deny high-risk approvals in unattended scheduled tasks — but those guardrails are a backstop, not an impenetrable wall. Review commands that touch sensitive files or accounts.

**You've granted Shizuku to an app you don't trust.** Shizuku gives shell-level (`uid 2000`) access. A malicious app with it can turn on accessibility to read your screen, read shared storage, and install apps. Codnexture's checks don't help against that; only grant Shizuku to apps you trust.

**The phone is rooted, or someone has root on it.** Assume anything on the phone can be read, including your keys. Codnexture doesn't try to detect root or hide from it; that only gives a false sense of safety. What still protects you is outside the phone:

- In your API provider's console, set a daily spending limit and a balance alert.
- If you suspect a key has leaked, revoke it there immediately and rotate to a new one.

## Instructions, isolation & binary verification

- **Lean static host instructions**: Codnexture passes fixed, compact host instructions (~2K startup overhead rather than bloated 30K+ shells) to `codex-app-server` so prompt caches remain effective and no hidden free-text prompt injection setting exists.
- **On-demand isolated tool containers**: Core chat, session drawer, settings, and file management are 100% pure-Java native views with zero persistent WebViews. Only on-demand document/terminal/HTML preview tools instantiate hardened WebViews inside isolated virtual origins with zero gateway cookies, strict CSP, and blocked local gateway loopback access.
- **Official release certificate pinning**: Verify every APK (`codnexture.apk` or `codnexture-36.apk`) against our pinned certificate SHA-256 fingerprint:
  `851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6`
  (colon-separated: `85:1C:B7:1C:65:97:5E:23:0B:31:5F:64:C3:F5:36:84:10:09:B7:81:FC:45:56:37:5A:3A:F2:5F:15:53:0F:E6`).
- **Auditable 16KB Codex kernel**: The static `aarch64-unknown-linux-musl` `codex-app-server` binary and its 4 Android compatibility patches are built from the open Apache-2.0 repository [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k).

Testing tip: use a spare install or test workspace, never production repositories or live keys you cannot rotate.

---

## 中文

## 维护者

- 安全维护者：`chenshi723/codnexture` 维护团队
- 报告安全问题：请走下方[怎么报告](#怎么报告)里的私密渠道。

## 怎么报告

**安全问题请不要发在公开 Issue 或 QQ 群里**，请私下提交：

- **[私密报告漏洞](https://github.com/chenshi723/codnexture/security/advisories/new)**（GitHub 私密漏洞报告，仅你与维护者可见）。

请写清楚发现了什么、怎么复现、测试版本号及 APK 变体（`codnexture.apk` `targetSdk 28` 或 `codnexture-36.apk` `targetSdk 36`），以及利用前提（例如同机其他应用或回环访问）。写得简洁一些也可以。

之后的流程：

- 通常几天内回复；项目由单人维护，请耐心等待。
- 确认后会放进下一个版本修复，一般几天内发布。
- 发版后公开安全公告，并按你的意愿署名致谢。

## 支持的版本

仅支持最新公开发布版本，不向旧版本回溯补丁。

## 哪些算安全问题

Codnexture 在手机上运行基于 [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)（16KB 页对齐静态编译）的官方 OpenAI Codex（`codex-app-server`），并通过本机回环网关与无损 Chat Completions 桥（`127.0.0.1`）提供服务。同机其他应用可访问回环端口，因此网关强制要求每次安装随机生成的 256 位令牌，并校验 Host、Origin 与单次防重放 HMAC 签名。重点关注以下问题：

- 绕过令牌、Host、Origin 或 HMAC 签名校验，或从网页、同机其他应用触达本机网关或无损协议桥；
- HTML 预览、下载文件、网页或按需隔离工具容器中的脚本突破 CSP / `WebMessagePort` / 回环封锁，触达未授权网关路由、网关 Cookie 或应用原生桥；
- 路径检查绕过（在预期工作区之外删除、读取或分享文件，或软链逃逸）；
- 本机 OpenAI 兼容协议桥中的 SSRF 或 DNS Pinning 绕过；
- 绕过 `codex-app-server`、模块化 Termux 工具链、可选组件或应用内 APK 更新的验签逻辑（证书锁定 + SHA-256 + Ed25519 兜底清单）；
- 构造输入导致网关崩溃或误删数据。

应用各项权限用途与边界见 [docs/permissions.zh-CN.md](docs/permissions.zh-CN.md)。

不在受理范围：本来就需要以应用身份执行任意代码才能触发的场景（Codex 本身就要执行本地命令）、OpenAI Codex 上游模型或 CLI 本身的缺陷（请向 OpenAI 反馈）、以及需要手机已 Root 或已被攻破的前提条件。

## 什么情况下哪些防线还成立

Codnexture 不设业务中转服务器，不中转、不保存也看不到你的对话、代码或模型密钥，推理流量由设备直连 OpenAI 或你配置的兼容端点。可选的零隐私匿名日活计数（设置可随时关闭）仅发送本地随机 UUID、版本号与 Android API 等级且服务端不存 IP，客户端与服务端完整源码已以 GNU AGPL-3.0 开源于 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)。因此实际防线取决于设备状态：

**手机未 Root，且 Shizuku 仅授权给可信应用。** 以下防线均成立：

- 其他应用无法调用本机网关与协议桥：每次请求都需核验安装期随机令牌、Host、Origin 与单次防重放 HMAC。
- `codex-app-server`、模块化 Termux 工具链、可选组件与 APK 更新均在固定 SHA-256、Termux PGP、Ed25519 或签名证书校验通过后才会安装。
- 会话记录、OAuth 凭据、API Key 与设置均保存在应用私有目录，且声明了 `android:allowBackup="false"`。

**即便如此也要知道：Codex 就是你。** Codex 和它执行的每条命令都以本应用身份运行，应用能读到的本地文件与凭据它都能访问。这也是本地 AI 编程工作站发挥作用的前提，同时意味着网页、仓库或文件中的恶意提示注入（Prompt Injection）最坏情况下可触及应用沙盒数据。应用内置了恶意仓库预检、流式输出敏感密钥脱敏、设备工具对银行/钱包/密码管理器/2FA/系统权限弹窗硬拦截，以及定时任务无人值守高危操作自动拒绝——但这些是兜底防线而不是绝对隔离墙，涉及重要文件或账号时请留意审查待执行命令。

**给不可信应用授予了 Shizuku 权限。** Shizuku 具备 `uid 2000` Shell 权限，恶意应用拿到后可开启无障碍、读取共享存储或静默安装应用。Codnexture 的自身防线无法阻挡这种情况，请务必只将 Shizuku 授权给可信应用。

**手机已 Root 或他人拥有 Root 权限。** 默认本机上的所有数据与密钥都可能被读取。Codnexture 不做 Root 检测或隐藏，那只会制造虚假的安全感。真正有效的保护在手机外部：

- 在模型服务商控制台设置每日消费上限与余额预警。
- 一旦怀疑密钥泄露，立即在控制台吊销并更换新密钥。

## 宿主指令、容器隔离与二进制核验

- **精简静态宿主指令**：Codnexture 向 `codex-app-server` 传递固定精简的宿主说明（约 2K 启动上下文开销，拒绝数万 Token 冗余套壳），既保持高 Prompt Cache 命中率，也没有可悄悄追加自由文本系统提示的隐藏入口。
- **按需隔离工具容器**：核心对话、会话列表、设置与文件管理均为 100% 纯 Java 原生界面，常驻零 WebView。仅按需打开文档、终端或 HTML 预览工具时创建加固 WebView，运行在零网关 Cookie、严格 CSP 且封死本机网关回环访问的隔离虚拟源中。
- **官方发布签名证书锁定**：安装前请核验 `codnexture.apk` 或 `codnexture-36.apk` 的官方签名证书 SHA-256 指纹：
  `851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6`
  （冒号格式：`85:1C:B7:1C:65:97:5E:23:0B:31:5F:64:C3:F5:36:84:10:09:B7:81:FC:45:56:37:5A:3A:F2:5F:15:53:0F:E6`）。
- **可审计的 16KB Codex 内核**：静态 `aarch64-unknown-linux-musl` 版 `codex-app-server` 与 4 项安卓适配补丁均来自公开 Apache-2.0 仓库 [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)。

安全测试提示：请务必使用测试目录或可随时吊销的测试密钥，不要拿主力开发仓库与生产凭据直接做边界实验。
