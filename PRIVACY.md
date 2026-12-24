# 隐私与安全架构说明 / Privacy & Security Architecture

> **导航**：**简体中文** · [English](PRIVACY.en.md) · [安全策略](SECURITY.md#中文) · [文档导航](docs/README.md) · [返回首页](README.md)

Codnexture（包名 `ha.chi.codnexture`）是一款以 **GNU AGPL-3.0** 协议开源的 Android 本地 AI 编程工作站（完整源码托管于 [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)）。因为应用集成了本地 Linux 工具链与可选设备协作能力，我们将**“敏感数据不出本机、可选日活零隐私且可一键关停、更新产物强验签”**作为不可妥协的工程底线。

---

## 1. 核心隐私承诺

- **零对话 / 代码 / 密钥中转**：你的所有对话内容、提示词、项目源码、本机文件、终端输出、OAuth 凭据与 API Key 均**严格保存在设备本机**，推理请求由本机直连官方 OpenAI 或你自行配置的兼容端点，**绝不经过作者服务器中转或记录**。
- **零广告与零第三方闭源统计 SDK**：不集成 Google Play Services、Firebase、Sentry、穿山甲或任何第三方广告/统计追踪 SDK，不采集广告标识符（AAID），不静默上报崩溃日志或聊天行为；唯一可选的匿名日活计数客户端与服务端源码均全量开源且可随时关闭（见第 2 节）。
- **严格沙盒隔离与防云备份**：清单声明 `android:allowBackup="false"`，会话记录、凭据与用户自定义字体仅存放在本机应用沙盒目录中，不随系统自动上传至第三方云备份。
- **本机双回环鉴权**：本机网关仅监听回环地址（不对外网或局域网暴露），采用安装期随机 256 位密钥、Host/Origin 校验与单次防重放 HMAC 签名，防止同机其他应用或网页未授权调用。

---

## 2. 可选零隐私匿名日活统计边界（可随时一键关闭）

Codnexture 开源后已彻底移除旧版内测激活码门禁；为在零隐私前提下了解活跃规模与版本/系统占比，仅内置一项可随时关闭的轻量匿名日活计数：

| 类别 | 具体内容 |
|---|---|
| **发送地址与频次** | `POST https://117.72.43.36/cnx-stats/v1/ping`（系统默认 CA 校验 TLS）；按北京时间（UTC+8）每天首次启动最多发 1 次（当日升级版本补记 1 次）；后台守护线程异步发送、4 秒超时、失败静默跳过，绝不阻塞启动或界面。 |
| **仅发送的 3 个字段（≤ 512 B）** | `anon_id`（本机应用私有目录随机生成的 UUID v4，不绑定 IMEI / Android ID / OAID / 账号）、`app_version`（应用版本号）、`os_api`（Android API 等级数字）。 |
| **随时一键关闭** | 在 **设置 → 通用 → 允许发送匿名日活统计** 关闭；关闭瞬间立即清除本地保存的 `anon_id`、日期与版本记录，日后再开启时重新生成全新随机 UUID。 |
| **服务端零 IP 留存与自动销毁** | 服务端不记录也不存储客户端 IP；仅用当日临时随机盐对 `anon_id` 做 `HMAC-SHA256` 当日去重，过北京时间零点自动删除旧盐值与去重明细，仅保留聚合计数（当日 DAU、版本分布、系统分布）。 |
| **开源可审计源码** | 客户端：[`CodexAnonStats.java`](https://github.com/chenshi723/hachineo/blob/main/android/java/ha/chi/neo/CodexAnonStats.java)；服务端：[`server/codnexture-stats/server.py`](https://github.com/chenshi723/hachineo/blob/main/server/codnexture-stats/server.py)。 |
| **绝不采集或上传的内容** | 任何提示词、聊天记录、项目源码、本地文件、路径清单、OAuth 令牌、OpenAI / 自定义 API Key、自定义端点地址、终端输出、剪贴板内容、屏幕画面、硬件序列号或 IP 地址。 |

> **姐妹应用对比**：同源开源的 **HachiNeo**（`ha.chi.neo`）不包含该匿名日活计数，始终保持绝对零第一方遥测。

---

## 3. 出站网络请求全量清单

除你在对话或终端中主动让模型/命令访问的网络地址外，应用自身仅存在以下明确用途的出站请求：

| 用途 | 触发时机 | 目标地址 | 完整性与安全保障 |
|---|---|---|---|
| **模型推理与官方登录** | 你发消息或登录账号时 | 官方 OpenAI 接口（经 `codex-app-server`）或你自行填写的兼容端点（Responses / Chat Completions） | 设备直连目标服务商，零作者中转；本地代理支持防 SSRF 与 DNS Pinning |
| **可选匿名日活计数（可一键关闭）** | 北京时间每日首次启动最多 1 次；可在「设置 → 通用」关闭 | `https://117.72.43.36/cnx-stats/v1/ping` | 仅发本地随机 UUID + 版本号 + API 等级（≤ 512 B），服务端不存 IP、零点销毁日盐；客户端与服务端全量开源可审计 |
| **应用内自动检查更新** | 打开「设置 → 更新」或按周期静默检查（可在设置中关闭） | `api.github.com`（`chenshi723/codnexture` Releases）及限流时的静态发布清单兜底 | 强制核验**官方 APK 签名证书锁定（Certificate Pinning）** + **SHA-256**；静态兜底清单强制核验内置 **Ed25519** 公钥签名 |
| **工具链与可选组件下载** | 首次初始化或在「扩展」中手动安装模块/组件时 | GitHub Releases（含 [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)）、官方 Termux 仓库及镜像 | 下载产物全部强制校验钉死 SHA-256、Termux PGP 或 Ed25519 索引签名 |

---

## 4. 设备权限边界与本地纵深防御

完整权限清单见 [权限说明](docs/permissions.zh-CN.md)：

- **绝不申请的高敏权限**：不申请相机（`CAMERA`）、麦克风（`RECORD_AUDIO`）、定位（`ACCESS_*_LOCATION`）、通讯录、短信、通话记录、日历（`READ_CALENDAR`）、应用使用统计（`PACKAGE_USAGE_STATS`）、通知监听（`NotificationListenerService`）或实时录屏投影（`MediaProjection`）。
- **可选设备协作默认全关**：Shizuku 与 DroidHand 设备协作能力默认关闭，需你显式授权启用。
- **敏感金融与口令界面硬拦截**：无障碍/协作通道遇到密码输入框自动脱敏；当前台窗口为手机银行、支付宝、云闪付、密码管理器、2FA 动态口令应用或系统权限弹窗时，在代码层强制硬拦截，禁止读屏与模拟操作。
- **本地开发安全护栏**：内置恶意仓库配置预检、路径防软链逃逸检查、流式输出敏感密钥自动脱敏；无人值守的定时任务自动拒绝所有需要人工确认的高危操作。
- **诊断包本地脱敏**：主动导出诊断排障包时，应用先在本地抹除密钥、令牌、邮箱与消息正文（且不含完整会话记录），并交由系统分享面板由你亲自确认后再发。

---

## 5. 官方安装包签名指纹独立核验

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

---

## 6. 全量开源源码与可审计基础组件

Codnexture 与 HachiNeo 均已以 **GNU AGPL-3.0** 协议（[LICENSE](LICENSE)）全面开源，客户端、网关、工具链脚本与匿名统计服务端全部公开可审计：

- [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)：HachiNeo（`ENGINE=agy`）与 Codnexture（`ENGINE=codex`）的统一 GNU AGPL-3.0 开源源码仓，完整保留 Apache-2.0 历史基线（`LICENSE-APACHE-2.0` / `NOTICE`）、7 个 Lean 4.36.0 形式化安全模型（304 条公开定理）与匿名日活服务端源码（`server/codnexture-stats/server.py`）。
- [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)：公开可审计的 Android 16KB 页对齐静态 Codex 编译脚本、4 项安卓适配补丁（Apache-2.0）与构建校验和。

---

## 7. 第三方模型端点风险提示

当你通过官方 OpenAI 或自行填写的第三方兼容接口发送提示词、代码片段或工具输出时，相关数据由对应服务商处理并受其隐私政策约束。请勿向不可信的第三方中转端点发送机密代码或敏感凭据。

---

## 8. 安全漏洞私密报告

如果你发现了安全或隐私问题，请勿发在公开 Issue 或 QQ 群中，请通过 [GitHub Security Advisories](https://github.com/chenshi723/codnexture/security/advisories/new) 保密提交。详见 [SECURITY.md](SECURITY.md#中文)。

> English version: see [PRIVACY.en.md](PRIVACY.en.md).
