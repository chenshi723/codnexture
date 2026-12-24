# Dual-Flagship Guide: HachiNeo × Codnexture

**English** · [简体中文](dual-flagship.zh-CN.md) · [Docs Hub](README.md) · [Interactive Dual-Flagship Website](https://chenshi723.github.io/codnexture/) · [HachiNeo Docs Hub](https://github.com/chenshi723/hachineo/blob/main/docs/README.md)

**HachiNeo** (`ha.chi.neo`) and **Codnexture** (`ha.chi.codnexture`) are sister native Android AI coding workstations authored by **chenshi723**. Built on the same 144Hz pure-Java UI engine, non-root modular Linux toolchain, and Android 16+ Work Island foundation, they serve distinct AI ecosystems — and install cleanly **side-by-side** on the same phone or tablet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dual-flagship-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/dual-flagship-light.svg" />
  <img alt="HachiNeo and Codnexture Dual-Flagship Architecture and Comparison" src="assets/dual-flagship-light.svg" width="100%" />
</picture>

---

## 1. Side-by-Side Comparison

| Dimension | HachiNeo (`ha.chi.neo`) | Codnexture (`ha.chi.codnexture`) |
|---|---|---|
| **AI Engine & Kernel** | Official unmodified Google **Antigravity CLI (`agy`)** via ACP (JSON-RPC) | Official **OpenAI Codex (`codex-app-server`)** built on 16KB page-aligned static ARM64 (`chenshi723/codex-android-16k`, Apache-2.0) |
| **Supported Providers** | Google OAuth (Free/Pro/Ultra/Enterprise), Gemini API Key, custom Gemini-compatible endpoints (`gemini-custom`) | ChatGPT subscription (OAuth / DeviceCode), OpenAI API Key, multiple custom OpenAI-compatible endpoints |
| **Protocol Layer** | ACP / Gemini native | Native **Responses API** + built-in local **lossless bidirectional Chat Completions bridge** (18 `ResponseItem` types, `apply_patch`, reasoning traces) |
| **Signature Specialties** | Up to 16 parallel chats, `/teamwork` & `/boost`, Send-now mid-turn interjection, built-in PDF Toolbox, 7 Lean 4.36.0 models (304 public theorems indexed in `README.md`/`SECURITY.md`) | Native 16KB Android 15–17 compatibility (4 auditable patches), lean ~2K startup instructions for high prompt cache hit rate, dual-protocol bridge |
| **Shared Foundation** | 144Hz pure-Java zero-WebView-shell UI (`p50 3.67 ms`, 0% jank) · 19 modules / 329 Termux packages · Android 16+ Native Work Island · 3-pane studio + offline Eruda · Shizuku / DroidHand with banking & 2FA hard blocks | **100% identical shared native foundation** |
| **Telemetry Boundary** | Strictly **zero first-party telemetry** | Optional opt-out **zero-privacy anonymous DAU** (local random UUID + version + API level, toggle off in Settings, zero IP stored; open-source server) |
| **Open-Source License & Access** | **GNU AGPL-3.0** (`chenshi723/hachineo`, preserved Apache-2.0 baseline) · No activation code | **GNU AGPL-3.0** (unified source at `chenshi723/hachineo`, `ENGINE=codex`, Apache-2.0 `codex-android-16k` & Codex CLI) · No activation code starting `v0.4.2` |
| **Community** | GitHub Discussions `#1`/`#2` · QQ Group `1137344968` | GitHub Issues · QQ Group `552933101` |

---

## 2. Which One Should You Choose?

- **Choose HachiNeo (`ha.chi.neo`)** if your primary stack revolves around **Google OAuth / Gemini**, multi-session `/teamwork` & `/boost` orchestration, built-in PDF Toolbox, or Lean 4 formal-verification assurance.
- **Choose Codnexture (`ha.chi.codnexture`)** if your primary stack revolves around **OpenAI Codex / ChatGPT subscription**, OpenAI API Keys, or **custom OpenAI-compatible endpoints** (Responses or Chat Completions) backed by the 16KB ARM64 static kernel.
- **Run Both Side-by-Side**: Because `ha.chi.neo` and `ha.chi.codnexture` have completely independent package IDs, signing certificates, and private sandboxes, you can keep both installed — even open them side-by-side in tablet split-screen to cross-check implementations or run separate model ecosystems simultaneously.

---

## 3. Interactive Dual-Flagship Website & Banner

Use the [**Interactive Dual-Flagship Website**](https://chenshi723.github.io/codnexture/) for a 30-second guided selector, filterable feature comparison, interactive local privacy data-flow sandbox, and copyable SHA-256 / certificate verification commands.

<p align="center">
  <img src="assets/dual-flagship-banner.png" alt="HachiNeo × Codnexture Dual-Flagship Banner" width="100%" />
</p>
