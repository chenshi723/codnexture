# Providers, Dual-Protocol Bridge & 16KB Codex Kernel

**English** · [简体中文](providers-and-protocols.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

Codnexture runs official OpenAI Codex (`codex-app-server`) directly on Android (`arm64-v8a`), backed by a local loopback gateway that supports both native **Responses API** and a lossless bidirectional **Chat Completions** bridge — with zero author relay.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg" />
  <img alt="Codnexture Local Sandbox, Loopback Gateway, and Direct Provider Architecture" src="assets/architecture-light.svg" width="100%" />
</picture>

---

## 1. Supported Connections & Multi-Provider Switching

Inside Settings, you can sign in or configure multiple providers and switch cleanly across conversations:

| Connection Type | Auth Method | Protocol Path | Notes |
|---|---|---|---|
| **ChatGPT Subscription** | Official OAuth / DeviceCode login | Native Responses (`codex-app-server`) | Credentials remain strictly inside local app-private storage (`allowBackup="false"`). |
| **OpenAI API Key** | Official `sk-...` key | Native Responses (`POST /v1/responses`, `/compact`) | Direct TLS from your phone to OpenAI with zero middleman proxy. |
| **Custom OpenAI-Compatible Endpoints** | API Key + Base URL | Native Responses **or** Lossless Chat Completions Bridge (`POST /v1/chat/completions`) | Supports automatic 404 compatibility fallback when an endpoint only implements Chat Completions. |

---

## 2. Native Responses API vs. Lossless Chat Completions Bridge

Many third-party OpenAI-compatible gateways and local/self-hosted model servers expose `/v1/chat/completions` instead of `/v1/responses`. Codnexture includes a built-in **local loopback (`127.0.0.1`) lossless bidirectional protocol bridge** so Codex tool execution works reliably without dropping structured fields:

| Capability | Native Responses API | Lossless Chat Completions Bridge |
|---|---|---|
| **Endpoint** | `POST /v1/responses` (+ `/compact`) | `POST /v1/chat/completions` |
| **Structured Item Fidelity** | Direct SSE pass-through | Bidirectional lossless mapping across **18 `ResponseItem` types** |
| **Tool Schemas & Patching** | Native strict schemas & `apply_patch` | Strict tool schema preservation with UTF-8 bounds checking and full `apply_patch` restoration |
| **Reasoning Traces** | Native multi-reasoning effort | Preserves `reasoning_content` / reasoning chains with progressive `xhigh` / `max` effort fallback |
| **Compatibility Fallback** | — | Automatic 404 compatibility fallback from Responses to Chat Completions when configured |
| **Loopback Security** | Local gateway auth | Per-install 256-bit token + Host/Origin + single-use HMAC + anti-SSRF / DNS pinning checks |

---

## 3. 16KB Page-Aligned Android Codex Kernel (`codex-android-16k`)

Android 15–17 devices shipping with **16KB memory pages** crash standard 4KB-aligned native Linux binaries or block JIT/writable-executable maps under strict SELinux W^X policies. Codnexture bundles a self-compiled static `aarch64-unknown-linux-musl` binary built with `LG_PAGE=14` from the open Apache-2.0 repository [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k), carrying **4 auditable Android patches**:

| Patch | Purpose |
|---|---|
| **Patch 0001** | Safe persistence fallback (`rename(2)`) when Android SELinux blocks `link(2)` with `EACCES`. |
| **Patch 0002 & 0004** | `musl` shell-detection fallback (`/etc/passwd` / `/bin/sh`) and `web.run` schema / warning fixes for Android non-root sandboxes. |
| **Patch 0003** | Lossless direct fallback from `CodeModeOnly` to regular Direct tools when sandboxed runtime constraints apply. |

---

## 4. Context Hygiene, Prompt Cache & Troubleshooting

- **Lean Host Instructions**: Instead of injecting 30K+ tokens of bloated shell boilerplate on every turn, Codnexture uses compact static Codex host instructions (~2K startup overhead) so prompt caches stay warm and early turns focus on your codebase.
- **Long-Task Resilience**: Real-time context usage indicator, manual `/compact`, configurable auto-compaction watermark, and disconnect resilience keep multi-turn engineering sessions stable.
- **Troubleshooting Custom Endpoints**:
  - **`404 Not Found` on `/v1/responses`**: Switch the endpoint protocol mode to **Chat Completions** or enable automatic 404 compatibility fallback.
  - **Reasoning effort rejected (`400 Bad Request`)**: Use the progressive effort fallback (`xhigh`/`max` → `high`/`medium`) or lower the effort preset for that custom provider.
  - **Slow or stalled SSE streams**: Check that your upstream relay flushes SSE chunks without buffering and check OEM background restrictions in [known-issues.md](known-issues.md).
