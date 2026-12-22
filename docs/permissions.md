# Permissions & Guardrails

**English** · [简体中文](permissions.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

This page explains every Android permission Codnexture (`ha.chi.codnexture`) may use, when it asks, what happens if you decline, and which sensitive areas are strictly blocked in code.

First and most important: **inside Codnexture, `codex-app-server` and terminal commands run as the app itself.** Whatever permissions you grant the app, commands executed inside your sessions can reach too. Keep this boundary in mind before enabling optional heavy permissions.

---

## 1. Permission Overview

| Permission | Purpose | When Asked | If Declined |
|---|---|---|---|
| Network (`INTERNET`, `ACCESS_NETWORK_STATE`) | Talking to OpenAI / your configured endpoints, downloading the modular toolkit, checking Wi-Fi status for scheduled-task conditions | Never; granted at install | App cannot function |
| Storage (`READ/WRITE_EXTERNAL_STORAGE`; `codnexture-36.apk` uses "All files access", `MANAGE_EXTERNAL_STORAGE`) | Accessing shared folders (e.g. `/sdcard/` APKs, exports, offline bundles) so Codex can work on shared-storage files | `targetSdk 28` asks on launch; `targetSdk 36` opens system settings if requested | Works normally, but output remains inside app-private storage |
| Notifications (`POST_NOTIFICATIONS`) | Background run completion alerts, scheduled-task summaries, pending approval prompts | First launch | Works normally without background notifications |
| Promoted Live Notifications (`POST_PROMOTED_NOTIFICATIONS`) | Optional. Shows Android 16+ Native Work Island (Live Updates) status & progress | When you enable Work Island and tap grant (ignored on API < 36) | Falls back to a standard persistent progress notification |
| Lock-screen verification (`USE_BIOMETRIC`) | Confirming persistent security toggles (background keep-alive, device tools, privileged command settings, web debugging) before saving across restarts | When toggling a protected switch (system lock-screen check, not a runtime permission) | Toggle applies for current session only and resets on restart |
| Foreground Service & Wake Lock (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `WAKE_LOCK`) | Keeping the local gateway and Codex session alive when switching apps or locking the screen | Never | Cannot be refused; without it Android suspends network sockets seconds after backgrounding |
| Ignore Battery Optimizations (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) | Preventing system battery savers from freezing long builds or turns | When tapping Background Running in Settings | Long background runs and scheduled tasks may be paused when screen locks |
| Exact Alarms & Boot (`SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`) | Waking the local gateway for cron scheduled tasks; auto-reconnecting paired Shizuku after reboot (OFF by default) | Never | Scheduled tasks may fire late; Shizuku requires manual activation after reboot |
| Install Apps (`REQUEST_INSTALL_PACKAGES`) | In-app Codnexture APK updates and installing APKs compiled locally | First time you trigger an APK install | Update manually via Releases |
| Set Alarm (`SET_ALARM`) | Handing "set an alarm" device tool requests to the system Clock app | Never | Alarm tool disabled |
| Full-Screen Intent (`USE_FULL_SCREEN_INTENT`) | Keeping the wireless Shizuku pairing notification with its input box visible at the top | Never | Pairing notification may collapse into shade |
| Shizuku (`moe.shizuku.manager.permission.API_V23`) | Optional. Obtains shell identity (`uid 2000`) for prompt-free installs, self-granting storage, and optional device tools | Only when you enable it in Settings | Optional features disabled; everything else works |
| Write Secure Settings (`WRITE_SECURE_SETTINGS`) | Granted only via Shizuku. Re-enables wireless debugging after reboot for paired Shizuku and toggles Codnexture's accessibility helper on demand | Granted alongside Shizuku | Manual Shizuku activation per reboot; manual accessibility toggle |

---

## 2. Permissions Never Requested

Codnexture **never** requests:
- Camera (`CAMERA` — photo capture delegates to the system Camera app)
- Microphone (`RECORD_AUDIO`)
- Location (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`)
- Contacts, SMS, Call Logs, Calendar (`READ_CALENDAR`)
- App Usage Stats (`PACKAGE_USAGE_STATS`)
- Notification Listener (`NotificationListenerService`)
- Live Screen Recording (`MediaProjection`)

---

## 3. Guardrails on High-Impact Capabilities

- **All Files Access (`MANAGE_EXTERNAL_STORAGE`)**: Grants access to shared storage beyond app-private space. Leave it disabled if you only work on repositories cloned inside Codnexture's private workspace.
- **Shizuku & DroidHand Device Tools (OFF by default)**:
  - Both Shizuku integration and DroidHand device collaboration are **disabled by default** and require explicit user opt-in.
  - Password input fields are automatically redacted.
  - **Hard-blocked in code**: Reading, screenshots, and simulated taps are strictly blocked whenever the foreground app is a **banking app, Alipay/wallet, password manager, 2FA authenticator, or OS permission dialog**.
  - Privileged commands are logged locally for inspection, and mutating/intrusive operations require foreground confirmation.
- **Unattended Scheduled Tasks**: Cron tasks triggered via `SCHEDULE_EXACT_ALARM` automatically **deny** any action requiring high-risk human confirmation when unattended.
- **Malicious Repo & Output Guards**: Pre-checks untrusted repository configs, prevents symlink path escapes, and redacts detected API keys/secrets from streaming output.

---

## 4. Reporting Security Issues

If you discover a permission bypass or security boundary defect, report it privately via [GitHub Security Advisories](https://github.com/chenshi723/codnexture/security/advisories/new) — see [SECURITY.md](../SECURITY.md).
