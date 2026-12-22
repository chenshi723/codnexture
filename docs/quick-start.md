# Quick Start, APK Selection & Verification

**English** · [简体中文](quick-start.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

This guide covers choosing between `codnexture.apk` and `codnexture-36.apk`, verifying official checksums and signing certificates, claiming your free beta code, installing the modular Linux toolchain, and keeping Codnexture updated.

---

## 1. Device Requirements

- **OS**: Android `8.0+` (API 26+)
- **CPU Architecture**: `arm64-v8a` (64-bit ARM only; 32-bit `armeabi-v7a` and pure x86 emulators are not supported)
- **Free Storage**: ~4 GB recommended (for modular Linux toolkits and local workspaces)
- **Root / proot**: **Not required**

---

## 2. Choosing Between `codnexture.apk` and `codnexture-36.apk`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/apk-selector-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/apk-selector-light.svg" />
  <img alt="Codnexture targetSdk 28 vs targetSdk 36 APK Selector" src="assets/apk-selector-light.svg" width="100%" />
</picture>

| Attribute | `codnexture.apk` (`targetSdk 28`) | `codnexture-36.apk` (`targetSdk 36`) |
|---|---|---|
| **Recommended For** | **Default choice** for Android 8.0–13 and most devices | Strict Android 14–17 ROMs that block installing low-`targetSdk` packages |
| **Feature Parity** | 100% identical UI, Codex kernel, protocols, and package ID (`ha.chi.codnexture`) | 100% identical UI, Codex kernel, protocols, and package ID (`ha.chi.codnexture`) |
| **Execution & Storage** | Broadest compatibility for direct local CLI binary execution | Uses bundled `exec-shim` + glibc loader under Android 16 W^X rules; requests **All files access** (`MANAGE_EXTERNAL_STORAGE`) via system settings if shared storage access is needed |
| **In-App Updates** | Automatically tracks the `28` variant | Automatically tracks the `36` variant (strict ROMs block downgrading back to `28`) |

### Official `v0.3.7` Release Checksums & Download URLs

| Asset | Size | File SHA-256 | Official Download |
|---|---|---|---|
| `codnexture.apk` | `29,462,951` bytes (~28.1 MB) | `d55ab14117f5251c0d617c9790284ce2b757232719009b8a658fcfdcbc678de9` | [Download `v0.3.7`](https://github.com/chenshi723/codnexture/releases/download/v0.3.7/codnexture.apk) |
| `codnexture-36.apk` | `29,462,950` bytes (~28.1 MB) | `27ddceb2e6d919dd4c2cf82fd0bb6979d6517dd1528178d12a92aa24327121f9` | [Download `v0.3.7`](https://github.com/chenshi723/codnexture/releases/download/v0.3.7/codnexture-36.apk) |

---

## 3. Verifying File Integrity & Release Signing Certificate

Before installing, verify both the **file SHA-256** and the **APK signing certificate SHA-256 fingerprint**:

```text
Official Signing Certificate SHA-256:
851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6
```

- **Verify file SHA-256**:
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
- **Verify APK signing certificate**:
  ```bash
  # Android SDK apksigner (recommended)
  apksigner verify --print-certs codnexture.apk

  # JDK keytool
  keytool -printcert -jarfile codnexture.apk
  ```

If the `SHA-256` fingerprint does not match (case- and colon-insensitive), do not install the file.

---

## 4. Free Closed-Beta Activation & First-Run Setup

1. **Claim a free activation code**: Join **QQ Group `552933101`** and follow the pinned group guide. Codnexture is **100% free during closed beta** — no paywall, no ads, no in-app purchases. Activation exists solely to prevent unauthorized repackaging, tampering, and reselling.
2. **Activate inside Codnexture**: Launch the app and enter your beta code. Activation transmits only the code and local lease status over HTTPS (see [PRIVACY.en.md](../PRIVACY.en.md)).
3. **Install modular Linux toolkits**: Pick the base + CLI + C/C++ starter bundle or the full 19-module toolchain (resumable segmented downloads with pinned SHA-256 checks). See [toolchain-and-memory.md](toolchain-and-memory.md).
4. **Connect your model provider**: Sign in with ChatGPT (OAuth / DeviceCode), enter an OpenAI API Key, or add custom OpenAI-compatible endpoints. See [providers-and-protocols.md](providers-and-protocols.md).

---

## 5. Staying Updated (In-App + Obtainium)

- **In-app Updates**: Open **Settings → Updates**. Updates download directly from `chenshi723/codnexture` Releases and automatically switch to an **Ed25519-signed static release manifest** fallback when GitHub API rate limits occur. Every APK update enforces **signing certificate pinning** and **SHA-256** verification before installation, and automatically matches your installed `28` or `36` track.
- **Obtainium**: Add Codnexture with one tap via the [Obtainium Tracking Link](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22ha.chi.codnexture%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fchenshi723%2Fcodnexture%22%2C%22author%22%3A%22chenshi723%22%2C%22name%22%3A%22Codnexture%22%7D).

<p align="center">
  <img src="assets/codnexture-beta-card.png" alt="Codnexture v0.3.7 Free Closed-Beta Overview Card" width="400" />
</p>
