# Codnexture <img src="assets/icon.png" width="40" align="absmiddle" alt="Codnexture icon" />

[简体中文](README.md) · **English** · [Source (`chenshi723/hachineo`)](https://github.com/chenshi723/hachineo) · [Docs](docs/README.md) · [Interactive Site](https://chenshi723.github.io/codnexture/) · [Privacy](PRIVACY.en.md) · [Security](SECURITY.md) · [Releases](https://github.com/chenshi723/codnexture/releases) · [Issues](https://github.com/chenshi723/codnexture/issues)

**A non-Root, 100% native Android 8.0+ arm64 AI coding workstation powered by official OpenAI Codex (`codex-app-server` 16KB page-aligned kernel), a local 329+ Termux/Linux toolchain, lossless Responses & Chat Completions endpoints, Android 16+ Native Work Island, and optional Shizuku / DroidHand device collaboration.**

[![Release](https://img.shields.io/github/v/release/chenshi723/codnexture?color=38bdf8&label=release)](https://github.com/chenshi723/codnexture/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/chenshi723/codnexture/total?color=38bdf8)](https://github.com/chenshi723/codnexture/releases)
![Android 8.0+ arm64](https://img.shields.io/badge/Android-8.0%2B_arm64-3ddc84)
[![Obtainium](https://img.shields.io/badge/Obtainium-Track_Updates-7A6AF5)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D)
[![Source](https://img.shields.io/badge/Source-chenshi723%2Fhachineo-16a34a)](https://github.com/chenshi723/hachineo)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](LICENSE)

<p align="center">
  <a href="https://github.com/chenshi723/codnexture/releases/latest"><b>Download APK</b></a>
  &nbsp;·&nbsp; <a href="https://chenshi723.github.io/codnexture/"><b>Dual-Flagship Site &amp; 30s Selector</b></a>
  &nbsp;·&nbsp; <a href="#core-capabilities">Core Capabilities</a>
  &nbsp;·&nbsp; <a href="#dual-flagship-coexistence">Dual-Flagship</a>
  &nbsp;·&nbsp; <a href="#privacy-and-security">Privacy &amp; Security</a>
  &nbsp;·&nbsp; <a href="#installation-and-apk-guide">Install &amp; APK Guide</a>
  &nbsp;·&nbsp; <a href="docs/README.md">Docs Hub</a>
  &nbsp;·&nbsp; <a href="#faq">FAQ</a>
</p>

> [!IMPORTANT]
> **Full GNU AGPL-3.0 Open Source (No Activation Code Needed)**: Codnexture has ended closed beta and is now fully open-sourced under **GNU AGPL-3.0** alongside its sister workstation HachiNeo! The unified source repository lives at [**`chenshi723/hachineo`**](https://github.com/chenshi723/hachineo) (build with `ENGINE=codex sh scripts/build.sh`), and the legacy activation gate is completely removed starting in `v0.4.2` — install and start coding right away with zero paywall and zero ads. This repository (`chenshi723/codnexture`) remains the official home for Codnexture Releases, signed update feeds, docs, and issue tracking; community chat continues in **QQ Group `552933101`**.
>
> **Zero-Relay Privacy Commitment**: All conversations, source code, local files, OAuth credentials, and API keys stay **strictly on your device** and connect directly to official OpenAI or your configured compatible endpoints — **ZERO relay of chats, code, or keys through author servers**. The open-source release includes only an optional, opt-out **zero-privacy anonymous daily active counter** (local random UUID + app version + Android API level only, max once/day, switchable off anytime in Settings → General to immediately wipe the local ID, zero IP storage; both client and server source are open at `chenshi723/hachineo`). See [PRIVACY.en.md](PRIVACY.en.md) and [SECURITY.md](SECURITY.md).

<p align="center">
  <img src="assets/hero.jpg" alt="Codnexture Native Android OpenAI Codex Workstation Overview" width="760" />
</p>

## Core Capabilities

| Capability | What You Get on Your Phone & Tablet | Guide |
|---|---|---|
| **Non-Root Native Linux Workstation** | Runs 19 modular groups (329 official Termux/Linux packages total, 273 in full bundle: `clang 21`, Python 3.14, Node 26, Go 1.27, Rust, OpenJDK 21/`aapt2`/`apksigner`, `git`, `ffmpeg 9` hardware encoding >3×, plus optional headless Chromium, Blender, Godot, LibreOffice, `llama.cpp`, etc.) directly on device with no Root and no proot. Write code, build binaries, and sign APKs locally. | [Toolchain & `cc-mem`](docs/toolchain-and-memory.md) |
| **144Hz Pure-Native UI, Split-Screen & Work Island** | 100% pure Java native UI with zero persistent WebView shell (`p50 3.67 ms` warm scroll, `0%` jank at 120/144Hz). Tablets and foldables unlock a 3-pane studio (chat + multi-tab terminal / Git Diff / offline PDF & Office / live HTML preview with offline Eruda element picker), paired with 4 Monet dynamic themes, 10 UI languages (with Arabic RTL), and Android 16+ Native Work Island. | [Large-Screen & Work Island](docs/large-screen.md) |
| **Official Codex + 16KB Kernel & Dual-Protocol Bridge** | Powered by official Codex (`codex-app-server`) with a 16KB page-aligned static Android build ([`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k), 4 Apache-2.0 patches). Switch freely across ChatGPT sign-in (OAuth / DeviceCode), OpenAI API Keys, and multiple custom compatible endpoints — native **Responses API** plus a lossless local **Chat Completions** bridge preserving 18 `ResponseItem` types, strict tool schemas, `apply_patch`, and reasoning traces. | [Providers & Protocols](docs/providers-and-protocols.md) |
| **Long-Context Resilience & Compaction** | Lean static host instructions (~2K startup overhead instead of bloated 30K+ shells) keep prompt caches warm. Built-in disconnect resilience, live context-usage bar, `/compact` support, and configurable auto-compaction keep long multi-turn engineering sessions stable. | [Providers & Protocols](docs/providers-and-protocols.md) |
| **Shizuku & DroidHand + Scheduled Tasks** | Optional Shizuku integration (PC-free wireless debugging, `priv` command) and DroidHand device collaboration (OFF by default), alarm-scheduled background tasks (auto-denying high-risk approvals when unattended) — guarded by malicious-repo pre-checks, streaming secret redaction, and hard code-level blocks on banking / payment / password manager / 2FA apps. | [Permissions & Guardrails](docs/permissions.md) |
| **Signed In-App Auto-Update + Obtainium** | Install once from Releases, then update cleanly inside **Settings → Updates**. Enforces official signing certificate pinning and SHA-256 verification, with an Ed25519-signed static manifest fallback when GitHub API rate limits apply. Also supports Obtainium tracking. | [Quick Start & Verification](docs/quick-start.md) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-light.svg" />
  <img alt="Codnexture Local Sandbox, Loopback Gateway, and Direct Provider Architecture" src="docs/assets/architecture-light.svg" width="100%" />
</picture>

<p align="center">
  <img src="assets/protocol.jpg" alt="Lossless Dual-Protocol OpenAI Gateway and Android Codex Patches" width="49%" />
  <img src="assets/features.jpg" alt="Codnexture Full-Stack Pocket Workstation Feature Panorama" width="49%" />
</p>

## Dual-Flagship Coexistence

Codnexture (`ha.chi.codnexture`) and its sister workstation [**HachiNeo**](https://github.com/chenshi723/hachineo) (`ha.chi.neo`) are authored by **chenshi723**, sharing the same 144Hz pure-native engine, 329+ non-root Linux toolchain, and Android 16+ Work Island foundation while serving distinct AI ecosystems side-by-side:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dual-flagship-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/dual-flagship-light.svg" />
  <img alt="HachiNeo and Codnexture Dual-Flagship Comparison and Coexistence" src="docs/assets/dual-flagship-light.svg" width="100%" />
</picture>

- **Interactive Dual-Flagship Website (30s Selector + Verification Commands)**: [**chenshi723.github.io/codnexture**](https://chenshi723.github.io/codnexture/)
- **Detailed Comparison & Split-Screen Guide**: [Dual-Flagship Guide](docs/dual-flagship.md) · [HachiNeo Docs Hub](https://github.com/chenshi723/hachineo/blob/main/docs/README.md)

<p align="center">
  <img src="docs/assets/dual-flagship-banner.png" alt="HachiNeo × Codnexture Dual-Flagship Showcase Banner" width="100%" />
</p>

## Installation and APK Guide

**Requirements**: Android 8.0+, `arm64-v8a` (64-bit), ~4 GB free storage recommended, **no Root required**.

### Choosing Your APK

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/apk-selector-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/apk-selector-light.svg" />
  <img alt="Codnexture targetSdk 28 vs targetSdk 36 APK Selector" src="docs/assets/apk-selector-light.svg" width="100%" />
</picture>

| Package | Target SDK | Recommended For |
|---|---|---|
| [`codnexture.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 28` | **Default recommendation** for Android 8.0–13 and most devices, offering the broadest compatibility for local CLI execution. |
| [`codnexture-36.apk`](https://github.com/chenshi723/codnexture/releases/latest) | `targetSdk 36` | For devices whose OS blocks installing low-`targetSdk` apps (certain strict Android 14–17 ROMs). Feature-identical to the standard build. |

> Each official Release ships `SHA256SUMS.txt` and signed manifest metadata. Before installing, verify the SHA-256 checksum and our pinned release signing certificate `851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6` via [PRIVACY.en.md](PRIVACY.en.md).

### Quick Start

1. **Download & Verify**: Grab `codnexture.apk` from [Releases (latest)](https://github.com/chenshi723/codnexture/releases/latest) (or `codnexture-36.apk` if Android blocks `targetSdk 28`), or build directly from source at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) with `ENGINE=codex sh scripts/build.sh`.
2. **Launch Directly (No Activation Code)**: Starting with the open-source `v0.4.2` release (and source builds), the activation gate is gone — launch Codnexture and pick your modular Linux toolkits right away.
3. **Connect Your Model Provider**: Sign in with ChatGPT (OAuth / DeviceCode), add an OpenAI API Key, or configure any compliant custom OpenAI-compatible endpoint (Responses or Chat Completions).
4. **Stay Updated Automatically**: After initial installation, update directly inside **Settings → Updates** (preserves all local data & toolchains; automatically verifies certificate pinning, SHA-256 checksums, and Ed25519-signed manifest fallback), or track releases via [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D).

<p align="center">
  <img src="docs/assets/codnexture-beta-card.png" alt="Codnexture Feature Overview Card" width="400" />
</p>

## Documentation Hub

Browse the complete English & Chinese documentation at **[Docs Hub (`docs/README.md`)](docs/README.md)**:

- [Quick Start, APK Selection & Verification](docs/quick-start.md) · [Providers, Dual-Protocol Bridge & 16KB Codex](docs/providers-and-protocols.md)
- [Permissions & Guardrails](docs/permissions.md) · [Large-Screen, Foldables & Work Island](docs/large-screen.md)
- [Modular Linux Toolchain & `cc-mem`](docs/toolchain-and-memory.md) · [Known Issues & ROM Compatibility](docs/known-issues.md)
- [Dual-Flagship Guide (HachiNeo × Codnexture)](docs/dual-flagship.md)

## Privacy and Security

Codnexture is now fully open-sourced under **GNU AGPL-3.0** — every line of the Android host, local gateway, and anonymous counter backend is open for independent audit:

- **Full open-source reproducibility**: The complete source code lives at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) (`ENGINE=codex`) with zero-Gradle builds, and the legacy beta activation gate has been completely removed.
- **Local-only sensitive data**: Conversations, source code, local files, OAuth credentials, and API keys remain strictly inside local app-scoped sandbox storage (`android:allowBackup="false"`), connecting directly to your chosen model provider with **zero relay through author servers**.
- **Optional opt-out zero-privacy anonymous DAU**: To measure active user count and version adoption, Codnexture sends at most one daily background ping containing only a local random UUID, app version, and Android API level. Toggle it off anytime in **Settings → General → Allow anonymous daily active stats** to immediately delete the local ID. Both client ([`CodexAnonStats.java`](https://github.com/chenshi723/hachineo/blob/main/android/java/ha/chi/neo/CodexAnonStats.java)) and server ([`server/codnexture-stats/server.py`](https://github.com/chenshi723/hachineo/blob/main/server/codnexture-stats/server.py) — zero IP storage, daily ephemeral salt purged at midnight) are fully open-sourced.
- **Independent APK verification**: Every official release is signed with our pinned release certificate (`851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6`). See **[PRIVACY.en.md](PRIVACY.en.md)** for the full outbound network map and `apksigner` / `keytool` verification commands, and **[SECURITY.md](SECURITY.md)** for our security policy and confidential vulnerability reporting.
- **Open-source repositories**:
  - [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo): Unified **GNU AGPL-3.0** source repository for both HachiNeo and Codnexture, preserving the Apache-2.0 historical baseline (`LICENSE-APACHE-2.0` / `NOTICE`) and 7 Lean 4.36.0 formal verification models (304 public theorems).
  - [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k): Open, auditable Apache-2.0 build scripts, 4 Android patches, and checksums for the 16KB page-aligned static Codex binary.

## FAQ

<details>
<summary><b>1. Do I still need an activation code?</b></summary>

**No!** Codnexture is now fully open-sourced under **GNU AGPL-3.0**. Starting in `v0.4.2` (and source builds from `chenshi723/hachineo`), the activation gate is completely gone — install and start using it immediately with zero paywall and zero ads. **QQ Group `552933101`** remains open for community chat and support.
</details>

<details>
<summary><b>2. What if I switch phones or factory-reset my device?</b></summary>

There is no device activation binding anymore. Install on your new device directly, and migrate local data seamlessly via in-app **end-to-end encrypted private backup** or session zip export/import.
</details>

<details>
<summary><b>3. Why are there two APKs (<code>codnexture.apk</code> and <code>codnexture-36.apk</code>)?</b></summary>

Both provide the exact same features. Start with `codnexture.apk` (`targetSdk 28`) for best compatibility. If your Android 14–17 system refuses low-`targetSdk` packages, install `codnexture-36.apk` (`targetSdk 36`) instead. In-app updates automatically follow whichever variant you installed.
</details>

<details>
<summary><b>4. Which devices are supported? Is Root required?</b></summary>

Any **Android 8.0+** **arm64 (64-bit)** phone, foldable, or tablet with ~4 GB free storage. **No Root required.** 32-bit ARM (`armeabi-v7a`) and x86-only emulators are not supported.
</details>

<details>
<summary><b>5. Does the app collect my API keys, chats, or source code?</b></summary>

**Never — and the entire codebase is open-sourced at `chenshi723/hachineo` for line-by-line audit.** All prompts, files, code, OAuth tokens, and API keys stay strictly on your device and go directly to official OpenAI or your configured endpoint. The optional anonymous DAU counter sends only a local random UUID, app version, and Android API level with zero IP logging and can be turned off in Settings anytime. See [PRIVACY.en.md](PRIVACY.en.md).
</details>

<details>
<summary><b>6. Where should I report bugs, suggest features, or submit PRs?</b></summary>

Report Codnexture bugs or feature ideas in [GitHub Issues](https://github.com/chenshi723/codnexture/issues) (never include API keys or tokens). Submit code contributions and pull requests to the unified source repository [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo). For general chat, join **QQ Group `552933101`**.
</details>

## License & Open-Source Attributions

- **GNU AGPL-3.0 Open-Source License ([LICENSE](LICENSE))**: Codnexture and HachiNeo are open-sourced together under the **GNU Affero General Public License v3.0 (AGPL-3.0)** at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo), preserving the inherited Apache-2.0 baseline ([LICENSE-APACHE-2.0](LICENSE-APACHE-2.0) / [NOTICE](NOTICE)).
- **Core Open-Source Components**:
  - [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) (**GNU AGPL-3.0**): Complete dual-engine Android client, local gateway, Lean 4 formal models, and anonymous DAU server source.
  - [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k) (**Apache-2.0**): Build scripts and 4 Android compatibility patches for the 16KB page-aligned Codex binary.
  - **OpenAI Codex CLI** (`codex` / `codex-app-server`, **Apache-2.0**).
  - **Third-Party Libraries**: Termux modular Linux packages (MIT / BSD / Apache-2.0 / GPL / LGPL), AndroidX (Apache-2.0), Shizuku API (MIT), Mozilla `pdf.js` (Apache-2.0), Eruda (MIT), GNU C Library dynamic loader (LGPL-2.1-or-later), and 7-Zip (LGPL-2.1-or-later / BSD).

## Disclaimer

- Codnexture is an independent third-party open-source Android application and is **not affiliated with, endorsed by, or sponsored by OpenAI**.
- This project does not sell, resell, or proxy model usage or accounts. Users must provide their own official account, API Key, or compliant custom compatible endpoint and adhere to the respective provider's terms of service.
- This repository (`chenshi723/codnexture`) hosts official releases, signed update feeds, documentation, and issue tracking; full source code lives at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo) under [LICENSE](LICENSE).
