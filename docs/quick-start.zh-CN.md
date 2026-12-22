# 快速上手、选包与签名核验

[English](quick-start.md) · **简体中文** · [文档导航](README.md) · [首页](../README.md)

本指南介绍如何在 `codnexture.apk` 与 `codnexture-36.apk` 之间选包、核对文件校验和与官方签名证书、免费领取内测激活码、初始化模块化 Linux 工具链，以及日常自动更新方式。

---

## 1. 设备运行要求

- **系统版本**：Android `8.0+`（API 26 及以上）
- **CPU 架构**：仅支持 `arm64-v8a`（64 位 ARM；不支持 32 位 `armeabi-v7a` 或纯 x86 模拟器）
- **可用存储**：建议预留约 4 GB（用于存放 Linux 工具链与本地项目工作区）
- **Root / proot**：**完全不需要**

---

## 2. 如何选择 `codnexture.apk` 与 `codnexture-36.apk`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/apk-selector-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/apk-selector-light.svg" />
  <img alt="Codnexture targetSdk 28 与 targetSdk 36 选包决策图" src="assets/apk-selector-light.svg" width="100%" />
</picture>

| 对比项 | `codnexture.apk`（`targetSdk 28`） | `codnexture-36.apk`（`targetSdk 36`） |
|---|---|---|
| **推荐设备** | **默认首选**，适用于 Android 8.0–13 及绝大多数机型 | 严格拦截低 `targetSdk` 应用安装的 Android 14–17 管控系统 |
| **功能差异** | 界面、Codex 内核、双协议桥与包名（`ha.chi.codnexture`）完全一致 | 界面、Codex 内核、双协议桥与包名（`ha.chi.codnexture`）完全一致 |
| **执行与存储** | 本地 CLI 直接执行的系统兼容性最广 | 通过随包 `exec-shim` 与 glibc 加载器适配 Android 16 W^X 规则；如需访问共享存储，会引导去系统设置授予「所有文件访问」（`MANAGE_EXTERNAL_STORAGE`） |
| **应用内更新** | 自动追踪 `28` 变体 | 自动追踪 `36` 变体（强制 36 的 ROM 会拦截降级回装 `28`） |

### 官方 `v0.3.7` 安装包校验和与直链

| 安装包 | 字节大小 | 文件 SHA-256 | 官方下载 |
|---|---|---|---|
| `codnexture.apk` | `29,462,951` 字节（约 28.1 MB） | `d55ab14117f5251c0d617c9790284ce2b757232719009b8a658fcfdcbc678de9` | [下载 `v0.3.7`](https://github.com/chenshi723/codnexture/releases/download/v0.3.7/codnexture.apk) |
| `codnexture-36.apk` | `29,462,950` 字节（约 28.1 MB） | `27ddceb2e6d919dd4c2cf82fd0bb6979d6517dd1528178d12a92aa24327121f9` | [下载 `v0.3.7`](https://github.com/chenshi723/codnexture/releases/download/v0.3.7/codnexture-36.apk) |

---

## 3. 核验文件 SHA-256 与官方签名证书

安装前建议同时核对**安装包文件 SHA-256** 与 **APK 签名证书 SHA-256 指纹**：

```text
官方发布签名证书 SHA-256 指纹：
851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6
```

- **核验文件 SHA-256**：
  ```bash
  # Linux / Termux
  sha256sum codnexture.apk

  # macOS
  shasum -a 256 codnexture.apk
  ```
  ```powershell
  # Windows PowerShell
  Get-FileHash codnexture.apk -Algorithm SHA256
  ```
- **核验 APK 签名证书**：
  ```bash
  # 方式一：Android SDK apksigner（推荐）
  apksigner verify --print-certs codnexture.apk

  # 方式二：JDK keytool
  keytool -printcert -jarfile codnexture.apk
  ```

若证书指纹不一致（忽略大小写与冒号分隔），说明文件已被第三方修改或重签名，请立即停止安装。

---

## 4. 免费领码激活与首次配置

1. **免费领取激活码**：加入 **QQ 群 `552933101`** 按群公告免费领取。Codnexture 在内测阶段**完全免费、无广告、无付费墙**；启用免费激活码仅用于防止未经授权的二次打包、篡改与倒卖。
2. **输入激活码**：首次打开应用完成激活。激活过程仅通过 HTTPS 核验激活码与本地租约状态，绝不上传任何代码、对话或密钥（见 [PRIVACY.md](../PRIVACY.md)）。
3. **初始化模块化工具链**：按需选择基础组合或 19 模块完整 Linux 工具包（支持断点续传与固定 SHA-256 校验，详见 [toolchain-and-memory.zh-CN.md](toolchain-and-memory.zh-CN.md)）。
4. **配置模型接入**：登录 ChatGPT 订阅账号（OAuth / DeviceCode）、填写 OpenAI API Key，或添加自定义 OpenAI 兼容端点。详见 [providers-and-protocols.zh-CN.md](providers-and-protocols.zh-CN.md)。

---

## 5. 后续自动更新（应用内 + Obtainium）

- **应用内「设置 → 更新」**：从 `chenshi723/codnexture` Releases 自动拉取新版；当 GitHub API 遭遇限流时自动切换至 **Ed25519 签名静态清单**兜底。更新全程强制执行**签名证书锁定**与 **SHA-256 校验**，并自动跟随你当前安装的 `28` 或 `36` 轨道。
- **Obtainium 追踪**：点击 [Obtainium 一键添加链接](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D) 追踪发布页。

<p align="center">
  <img src="assets/codnexture-beta-card.png" alt="Codnexture v0.3.7 免费内测特性总览卡" width="400" />
</p>
