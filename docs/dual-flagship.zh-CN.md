# 双旗舰指南：HachiNeo × Codnexture 共存与选型

[English](dual-flagship.md) · **简体中文** · [文档导航](README.md) · [交互式双旗舰官网](https://chenshi723.github.io/codnexture/) · [HachiNeo 文档导航](https://github.com/chenshi723/hachineo/blob/main/docs/README.md)

**HachiNeo**（`ha.chi.neo`）与 **Codnexture**（`ha.chi.codnexture`）是同作者 **chenshi723** 打造的姐妹本地 Android AI 编程工作站。两者共享同一套 144Hz 纯 Java 原生 UI、免 Root 模块化 Linux 工具链与 Android 16+ 原生工作岛底座，分别面向不同的 AI 生态——且支持在同一台手机或平板上**双开共存、互不干扰**。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dual-flagship-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/dual-flagship-light.svg" />
  <img alt="HachiNeo 与 Codnexture 双旗舰架构与能力对比" src="assets/dual-flagship-light.svg" width="100%" />
</picture>

---

## 1. 核心差异与共同底座对比

| 对比维度 | HachiNeo（`ha.chi.neo`） | Codnexture（`ha.chi.codnexture`） |
|---|---|---|
| **AI 引擎与内核** | 官方原版 Google **Antigravity CLI（`agy`）**（ACP JSON-RPC） | 官方 **OpenAI Codex（`codex-app-server`）**，搭载 16KB 页对齐静态 ARM64 内核（[`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)，Apache-2.0） |
| **模型接入生态** | Google OAuth（Free/Pro/Ultra/企业号）、Gemini API Key、自定义 Gemini 兼容端点（`gemini-custom`） | ChatGPT 订阅账号（OAuth / DeviceCode）、OpenAI API Key、多路自定义 OpenAI 兼容端点 |
| **协议桥接能力** | ACP / Gemini 原生协议 | 原生 **Responses API** + 内置本机**双向无损 Chat Completions 桥**（18 种 `ResponseItem`、`apply_patch`、思考链保留） |
| **各自招牌特性** | 最多 16 路并发、原生 `/teamwork` 与 `/boost`、运行中「立即发送」插话、内置 PDF 工具箱、7 个 Lean 4.36.0 形式化模型（304 条公开定理索引见其 `README.md`/`SECURITY.md`） | Android 15–17 16KB 内存页原生稳定运行（4 项公开补丁）、约 2K 精简静态宿主指令高 Cache 命中、双协议无损兼容 |
| **共享原生底座** | 144Hz 纯 Java 零常驻 WebView 界面（`p50 3.67 ms`、`0%` 掉帧）· 19 模块 329 个 Termux 包 · Android 16+ 原生工作岛 · 三栏工作台 + 离线 Eruda · Shizuku / DroidHand 金融与 2FA 硬拦截 | **100% 同源共享原生底座** |
| **遥测隐私边界** | 绝对**零第一方遥测** | 可选可关的**零隐私匿名日活计数**（仅本地随机 UUID + 版本号 + API 等级，设置一键关停，服务端不存 IP 且全量开源） |
| **开源协议与获取** | **GNU AGPL-3.0** 全面开源（[`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)，保留 Apache-2.0 基线）· 无需激活码 | **GNU AGPL-3.0** 同源开源（[`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) `ENGINE=codex`，底层 `codex-android-16k` 与 Codex CLI 为 Apache-2.0）· `v0.4.2` 起无需激活码 |
| **社区交流** | GitHub Discussions `#1`/`#2` · QQ 群 `1137344968` | GitHub Issues · QQ 群 `552933101` |

---

## 2. 应该选哪一个，还是两个都装？

- **首选 HachiNeo（`ha.chi.neo`）**：如果你的主力模型是 **Google / Gemini 生态**，常用 16 路并行 `/teamwork`、`/boost` 协作或内置 PDF 工具箱，并看重 Lean 4 形式化模型校验。
- **首选 Codnexture（`ha.chi.codnexture`）**：如果你的主力模型是 **OpenAI Codex / ChatGPT 订阅**、OpenAI API Key 或各类 **OpenAI 兼容自定义端点**（Responses / Chat Completions），需要在 Android 15–17 上原生稳定跑通 16KB ARM64 Codex。
- **双旗舰同机共存（最推荐）**：两款应用包名（`ha.chi.neo` vs `ha.chi.codnexture`）、签名证书与沙盒存储完全隔离。你可以在平板或手机分屏下同时打开两款工作站，一边跑 Antigravity、一边跑 Codex 交叉对比代码或分担不同工程任务。

---

## 3. 交互式双旗舰官网

访问 [**交互式双旗舰官网**](https://chenshi723.github.io/codnexture/) 可直接使用 **30 秒智能选型器**、可筛选能力对比台、交互式本地隐私沙盘，以及一键生成带 SHA-256 的官方签名核验命令。

<p align="center">
  <img src="assets/dual-flagship-banner.png" alt="HachiNeo × Codnexture 双旗舰宣传横幅" width="100%" />
</p>
