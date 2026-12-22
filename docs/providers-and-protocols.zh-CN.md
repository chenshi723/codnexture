# 模型接入、双协议桥与 16KB Codex 内核

[English](providers-and-protocols.md) · **简体中文** · [文档导航](README.md) · [首页](../README.md)

Codnexture 在 Android（`arm64-v8a`）本机直接运行官方 OpenAI Codex（`codex-app-server`），并通过本机回环网关同时支持原生 **Responses API** 与双向无损 **Chat Completions** 本地桥接——全程由设备直连服务商，零作者服务器中转。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
  <img alt="Codnexture 本机沙盒、回环网关与直连模型服务商架构图" src="assets/architecture-light.svg" width="100%" />
</picture>

---

## 1. 支持的模型接入方式

在设置中你可以同时管理多个接入配置，并在不同会话间按需切换：

| 接入方式 | 认证方式 | 协议通道 | 说明 |
|---|---|---|---|
| **ChatGPT 订阅账号** | 官方 OAuth / DeviceCode 登录 | 原生 Responses（`codex-app-server`） | 凭据严格保存在本机应用私有目录（`allowBackup="false"`）。 |
| **OpenAI 官方 API Key** | 官方 `sk-...` 密钥 | 原生 Responses（`POST /v1/responses`、`/compact`） | 由手机直连 OpenAI 官方接口，无任何中间商中转。 |
| **自定义 OpenAI 兼容端点** | API Key + Base URL | 原生 Responses **或** 无损 Chat Completions 桥（`POST /v1/chat/completions`） | 支持在端点仅实现 Chat Completions 时自动触发 404 兼容回退。 |

---

## 2. 原生 Responses API 与双向无损 Chat Completions 桥

许多第三方 OpenAI 兼容网关或自建模型服务仅提供 `/v1/chat/completions`，尚未实现 `/v1/responses`。Codnexture 内置**本机回环（`127.0.0.1`）双向无损协议桥**，让 Codex 工具调用与代码编辑在兼容端点上同样完整可靠：

| 能力项 | 原生 Responses API | 无损 Chat Completions 桥 |
|---|---|---|
| **接口路径** | `POST /v1/responses`（含 `/compact`） | `POST /v1/chat/completions` |
| **结构化消息保真** | 原生 SSE 直通 | 覆盖 **18 种 `ResponseItem` 类型** 的双向无损映射 |
| **工具 Schema 与补丁** | 原生严格 Schema 与 `apply_patch` | 保留严格工具 Schema、UTF-8 边界安全校验与完整 `apply_patch` 还原 |
| **思考链与推理档位** | 原生多档推理强度 | 完整保留 `reasoning_content` / 思考链，支持 `xhigh` / `max` 推理档位渐进回退 |
| **兼容回退** | — | 当自定义端点对 `/responses` 返回 404 时自动回退兼容模式 |
| **回环安全** | 本机网关鉴权 | 安装期 256 位令牌 + Host/Origin + 单次 HMAC + 防 SSRF / DNS Pinning 校验 |

---

## 3. 16KB 页对齐安卓 Codex 内核（`codex-android-16k`）

Android 15–17 新机型普遍启用 **16KB 内存页**，传统 4KB 对齐的静态 Linux 程序会直接崩溃，严格的 SELinux W^X 策略也会拦截非常规内存映射。Codnexture 搭载基于公开 Apache-2.0 仓库 [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k) 编译的 `aarch64-unknown-linux-musl`（`LG_PAGE=14`）静态二进制，内置 **4 项公开可审计补丁**：

| 补丁编号 | 解决的问题 |
|---|---|
| **Patch 0001** | 在 Android SELinux 对 `link(2)` 返回 `EACCES` 时自动改用安全的 `rename(2)` 持久化回退。 |
| **Patch 0002 & 0004** | 修复 `musl` 环境下 `/etc/passwd` / `/bin/sh` Shell 探测回退与 `web.run` Schema / 告警问题。 |
| **Patch 0003** | 在受限运行环境中将 `CodeModeOnly` 无损直接回退为常规 Direct 工具路径。 |

---

## 4. 上下文治理、Prompt Cache 与常见排障

- **精简静态宿主指令**：Codnexture 拒绝每轮注入数万 Token 的冗余提示词套壳，仅使用约 2K 启动开销的精简静态 Codex 宿主说明，显著提升 Prompt Cache 命中率与首轮响应聚焦度。
- **长程开发防断连**：提供实时上下文占用进度条、手动 `/compact`、可调自动压缩水位线与长任务断连恢复机制。
- **兼容端点常见排障**：
  - **报 `404 Not Found`**：将端点协议模式切为 **Chat Completions**，或开启自动 404 兼容回退。
  - **推理强度参数被拒（`400 Bad Request`）**：启用 `xhigh`/`max` 渐进回退，或在自定义端点中下调默认推理档位。
  - **流式输出卡顿或断流**：检查上游中转是否缓冲了 SSE 分块，并对照 [known-issues.zh-CN.md](known-issues.zh-CN.md) 检查厂商后台冻结设置。
