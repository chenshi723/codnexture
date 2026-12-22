# Known Issues, Platform Boundaries & ROM Compatibility

**English** · [简体中文](known-issues.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

This page documents real platform boundaries, OEM background behaviors, and third-party endpoint quirks openly. If you encounter an unlisted issue, please use **Settings → Troubleshooting → Report on GitHub** (or bundle locally scrubbed diagnostics without keys, tokens, or chat transcripts) and open an issue in [GitHub Issues](https://github.com/chenshi723/codnexture/issues).

---

## 1. Architecture & Device Boundaries

- **32-bit ARM & x86 Emulators Unsupported**: Codnexture requires **Android 8.0+ (API 26+)** and **`arm64-v8a`** (64-bit ARM). 32-bit `armeabi-v7a` devices and x86-only emulators cannot run the 64-bit `codex-app-server` kernel or Termux ARM64 toolchain.
- **First Cold-Scroll Skia / HWUI Warm-Up**: Immediately after a cold start, the very first scroll through a dense conversation performs a one-time HWUI/Skia glyph atlas and GPU surface allocation before settling into steady 120/144Hz pacing (`p50 3.67 ms` warm scroll). This is normal Android graphics buffer allocation, not a memory leak.
- **Foldables Real-Device Coverage**: Hinge and crease awareness (`Fold.java`) follows `androidx.window.extensions` and has been validated primarily on fold-emulated profiles; real tri-fold or book-style hinge geometry can be disabled anytime in **Settings → Appearance**.

---

## 2. `targetSdk 28` vs. `targetSdk 36` Package Rules

- **Strict ROM Blocks**: If your Android 14–17 ROM blocks installing `codnexture.apk` (`targetSdk 28`), install `codnexture-36.apk` (`targetSdk 36`) from the same release instead.
- **No Downgrade on Strict ROMs**: Once on `36`, strict ROMs refuse downgrading back to `28` over an existing install. In-app updates automatically track your installed variant (`28` vs `36`).
- **Shared Storage Access**: `codnexture-36.apk` uses Android's "All files access" (`MANAGE_EXTERNAL_STORAGE`) permission in system settings if you want Codex to read/write shared storage folders outside app-private storage.

---

## 3. OEM Background Freezers & Battery Settings

Keeping the foreground service notification running satisfies stock Android, **but aggressive vendor ROMs still freeze or kill backgrounded apps**, pausing active `codex-app-server` turns or cron jobs until you reopen Codnexture:

| OEM / ROM | Recommended Settings |
|---|---|
| **Lenovo (ZUI / ZUXOS)** | Tested baseline; behaves reliably with standard foreground service & battery exemption. |
| **RedMagic / Nubia / ZTE** | **App info → App battery usage → Battery optimization → Background running: Allow** and set **Auto-launch: Allow** (prevents ~90s background freeze). On Android 12+, enter wireless Shizuku pairing codes via the notification reply box. |
| **Xiaomi / Redmi (HyperOS / MIUI)** | **App info → Battery saver: No restrictions**, enable **Autostart**, and lock Codnexture in Recents. |
| **OPPO / OnePlus / realme (ColorOS / OxygenOS)** | **App info → Battery usage → Allow background activity** + **Allow auto launch**, and lock the Recents card. |
| **vivo / iQOO (OriginOS / Funtouch OS)** | **Settings → Battery → Background power consumption management → Allow high background power consumption**, plus **Autostart** in i Manager. |
| **Huawei / Honor (HarmonyOS / MagicOS)** | **Settings → App launch → Turn off Manage automatically** and enable **Auto-launch**, **Secondary launch**, and **Run in background**. (HarmonyOS NEXT cannot install Android APKs.) |
| **Samsung (One UI)** | **App info → Battery → Unrestricted**, and add Codnexture to **Never sleeping apps**. |
| **Google Pixel & Near-Stock Android** | Standard foreground service and battery exemption are sufficient. |

---

## 4. GPU Component Compatibility

- **Snapdragon (Adreno)**: Adreno GPU components and `clvk` require `/dev/kgsl-3d0` (Snapdragon devices only).
- **MediaTek Dimensity / Tensor / Mali**: Use `gpu-driver-mali` where available; Exynos and Kirin devices automatically mark Snapdragon-only packages accordingly, while Blender and `llama.cpp` fall back cleanly to CPU execution.

---

## 5. Third-Party OpenAI-Compatible Endpoint Quirks

- **`404 Not Found` on `/v1/responses`**: Many third-party relays only implement `/v1/chat/completions`. Switch the custom endpoint protocol to **Chat Completions** or enable automatic 404 compatibility fallback in Settings.
- **Unsupported Reasoning Effort (`xhigh` / `max`)**: Custom relays sometimes reject high effort enums (`400 Bad Request`). Codnexture's lossless bridge supports progressive effort fallback so sessions continue without manual intervention.
- **Truncated or Buffered SSE**: Ensure reverse proxies in front of self-hosted endpoints disable response buffering (`X-Accel-Buffering: no`) so streaming chunks arrive in real time.

---

## 6. Safe Mode & Scrubbed Diagnostics

- **Safe Mode**: Temporarily disables optional extensions/hooks without deleting your API keys, OAuth tokens, or chat history.
- **Locally Scrubbed Diagnostics**: Exporting a diagnostic zip in Settings automatically scrubs keys, tokens, emails, and message bodies on-device (excluding full chat transcripts) before opening the system share sheet.
