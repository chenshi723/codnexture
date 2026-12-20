# 隐私与安全架构说明 / Privacy & Security Architecture

> **语言导航**：[简体中文](#简体中文) · [English Summary](#english-summary) · [返回首页 (README)](README.md)

---

## 简体中文

Codnexture（包名 `ha.chi.codnexture`）是一款闭源发布的 Android 本地 AI 编程工作站。因为应用集成了本地 Linux 工具链与可选设备协作能力，我们将**“敏感数据不出本机、激活校验最小化、更新产物强验签”**作为不可妥协的工程底线。

### 1. 核心隐私承诺

- **零对话 / 代码 / 密钥中转**：你的所有对话内容、提示词、项目源码、本机文件、终端输出、OAuth 凭据与 API Key 均**严格保存在设备本机**，推理请求由本机直连官方 OpenAI 或你自行配置的兼容端点，**绝不经过作者服务器中转或记录**。
- **零遥测、零广告与零第三方统计 SDK**：不集成 Google Play Services、Firebase、Sentry、穿山甲或任何广告/统计追踪 SDK，不采集广告标识符（AAID），不静默上报崩溃日志或使用行为。
- **严格沙盒隔离与防云备份**：清单声明 `android:allowBackup="false"`，会话记录、凭据与用户自定义字体仅存放在本机应用沙盒目录中，不随系统自动上传至第三方云备份。
- **本机双回环鉴权**：本机网关仅监听回环地址（不对外网或局域网暴露），采用安装期随机 256 位密钥、Host/Origin 校验与单次防重放 HMAC 签名，防止同机其他应用或网页未授权调用。

### 2. 免费内测激活校验边界

为了防止内测版本被恶意二次打包、篡改或倒卖，Codnexture 在内测阶段启用了免费的激活码核验机制。我们明确公开其采集与拒绝边界：

| 类别 | 具体内容 |
|---|---|
| **仅核验的最小信息** | 你输入的内测激活码与本机激活租约状态（用于确认激活码有效与防滥用复用）。 |
| **绝不采集或上传的内容** | 任何提示词、聊天记录、项目源码、本地文件、文件系统路径清单、OAuth 令牌、OpenAI/自定义 API Key、自定义端点地址、终端输出、剪贴板内容、屏幕画面或无障碍文本。 |

### 3. 出站网络请求全量清单

除你在对话或终端中主动让模型/命令访问的网络地址外，应用自身仅存在以下明确用途的出站请求：

| 用途 | 触发时机 | 目标地址 | 完整性与安全保障 |
|---|---|---|---|
| **模型推理与官方登录** | 你发消息或登录账号时 | 官方 OpenAI 接口（经 `codex-app-server`）或你自行填写的兼容端点（Responses / Chat Completions） | 设备直连目标服务商，零作者中转；本地代理支持防 SSRF 与 DNS Pinning |
| **内测激活校验** | 首次激活或周期性租约复核 | 内测激活校验接口 | HTTPS 加密传输；仅核验激活码/租约状态，零业务数据上传 |
| **应用内自动检查更新** | 打开「设置 → 更新」或按周期静默检查（可在设置中关闭） | `api.github.com`（`chenshi723/codnexture` Releases）及限流时的静态发布清单兜底 | 强制核验**官方 APK 签名证书锁定（Certificate Pinning）** + **SHA-256**；静态兜底清单强制核验内置 **Ed25519** 公钥签名 |
| **工具链与可选组件下载** | 首次初始化或在「扩展」中手动安装模块/组件时 | GitHub Releases（含 [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)）、官方 Termux 仓库及镜像 | 下载产物全部强制校验钉死 SHA-256、Termux PGP 或 Ed25519 索引签名 |

### 4. 设备权限边界与本地纵深防御

- **绝不申请的高敏权限**：不申请相机（`CAMERA`）、麦克风（`RECORD_AUDIO`）、定位（`ACCESS_*_LOCATION`）、通讯录、短信、通话记录、日历（`READ_CALENDAR`）、应用使用统计（`PACKAGE_USAGE_STATS`）、通知监听（`NotificationListenerService`）或实时录屏投影（`MediaProjection`）。
- **可选设备协作默认全关**：Shizuku 与 DroidHand 设备协作能力默认关闭，需你显式授权启用。
- **敏感金融与口令界面硬拦截**：无障碍/协作通道遇到密码输入框自动脱敏；当前台窗口为手机银行、支付宝、云闪付、密码管理器、2FA 动态口令应用或系统权限弹窗时，在代码层强制硬拦截，禁止读屏与模拟操作。
- **本地开发安全护栏**：内置恶意仓库配置预检、路径防软链逃逸检查、流式输出敏感密钥自动脱敏；无人值守的定时任务自动拒绝所有需要人工确认的高危操作。
- **诊断包本地脱敏**：主动导出诊断排障包时，应用先在本地抹除密钥、令牌、邮箱与消息正文（且不含完整会话记录），并交由系统分享面板由你亲自确认后再发。

### 5. 官方安装包签名指纹独立核验

为了确保你下载到的 `codnexture.apk` 或 `codnexture-36.apk` 是未经第三方篡改的官方原版，请在安装前核对 APK 签名证书的 **SHA-256 指纹**：

```text
官方发布签名证书 SHA-256 指纹：
851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6
```

你可以在电脑或本机终端使用以下命令之一进行核验：

```bash
# 方式一：使用 Android SDK apksigner（推荐）
apksigner verify --print-certs codnexture.apk

# 方式二：使用 JDK keytool
keytool -printcert -jarfile codnexture.apk
```

核验结果中的 `SHA-256`（忽略大小写与冒号分隔）必须与上方指纹逐字一致。若不一致，说明安装包已被第三方重新签名或篡改，请立即停止安装并仅从 [`chenshi723/codnexture` Releases](https://github.com/chenshi723/codnexture/releases) 获取。

### 6. 开源基础组件透明度

虽然 Codnexture 主分发包当前闭源，但其核心底层组件保持公开可审计：

- [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)：Android 16KB 页对齐静态 Codex 二进制的构建脚本、安卓适配补丁（Apache-2.0）与官方校验和。
- [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)：同作者姐妹开源项目（Antigravity 本地工作站），公开同源架构设计文档与 Lean 4 形式化验证模型。

### 7. 第三方模型端点风险提示

当你通过官方 OpenAI 或自行填写的第三方兼容接口发送提示词、代码片段或工具输出时，相关数据由对应服务商处理并受其隐私政策约束。请勿向不可信的第三方中转端点发送机密代码或敏感凭据。

---

## English Summary

Codnexture (`ha.chi.codnexture`) is a closed-source Android local AI coding workstation built with strict local-only boundaries for sensitive user data.

### Key Commitments
- **Zero Relay of User Data**: All chats, prompts, source code, local files, OAuth tokens, and API keys stay strictly in local app-scoped sandbox storage (`android:allowBackup="false"`) and connect directly from your device to official OpenAI or your user-configured compatible endpoints. Author servers never relay or log your chats, code, or credentials.
- **Zero Telemetry & No Ad/Analytics SDKs**: No Google Play Services, Firebase, Sentry, advertising IDs, or background usage tracking.
- **Minimal Beta Activation Scope**: Activation verification checks only your free closed-beta activation code and lease status (to prevent unauthorized repackaging/reselling). It never collects prompts, code, files, API keys, endpoints, or screen content.
- **Verified In-App Updates**: In-app updates from `chenshi723/codnexture` Releases (and Ed25519-signed static manifest fallback on API rate-limit) enforce **APK signing certificate pinning** and **SHA-256 verification** before installation.
- **Strict Permission Guardrails**: Never requests Camera, Microphone, Location, Contacts, SMS, Call Logs, Calendar, Usage Stats, Notification Listener, or MediaProjection. Optional Shizuku / DroidHand device tools are OFF by default and hard-block banking, payment, password manager, 2FA authenticator, and OS permission screens.

### Official Release APK Certificate Fingerprint (SHA-256)

Verify every downloaded `codnexture.apk` or `codnexture-36.apk` against our pinned signing certificate before installing:

```text
851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6
```

Run `apksigner verify --print-certs codnexture.apk` or `keytool -printcert -jarfile codnexture.apk` and confirm the SHA-256 digest matches (case- and colon-insensitive). If it does not match, do not install the file.

### Open-Source Transparency
- [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k) — Open Apache-2.0 Android 16KB page-aligned Codex binary build pipeline, patches, and checksums.
- [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) — Sister open-source Antigravity workstation with shared engineering documentation and Lean 4 formal verification models.

### Security Vulnerability Reporting
If you discover a security or privacy issue, please report it confidentially via [GitHub Security Advisories](https://github.com/chenshi723/codnexture/security/advisories/new) rather than opening a public issue.
