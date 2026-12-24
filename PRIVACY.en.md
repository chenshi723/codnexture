# Privacy & Security Architecture

> **Navigation**: [简体中文](PRIVACY.md) · **English** · [Security Policy](SECURITY.md) · [Docs Hub](docs/README.md) · [Home](README.en.md)

Codnexture (package ID `ha.chi.codnexture`) is a **GNU AGPL-3.0** open-source Android local AI coding workstation (full source hosted at [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo)). Because it integrates a local Linux toolchain and optional device-collaboration capabilities, **"sensitive data never leaves the device, optional DAU counting carries zero personal data and can be disabled anytime, and every downloaded artifact is cryptographically verified"** is a non-negotiable engineering baseline.

---

## 1. Core Privacy Commitments

- **Zero Relay of Chats, Code, or Keys**: All conversations, prompts, source code, local workspace files, terminal output, OAuth credentials, and API keys stay **strictly on your device**. Inference requests connect directly from your device to official OpenAI or your configured compatible endpoints — **author servers never relay, inspect, or store chats, code, or credentials**.
- **Zero Ads & Zero Proprietary Analytics SDKs**: No Google Play Services, Firebase, Sentry, or third-party ad/analytics tracking SDKs. No advertising ID (AAID) collection and no silent crash or chat reporting. The sole optional anonymous DAU counter is fully open-sourced (client & server) and toggleable off anytime (Section 2).
- **Strict Sandbox Isolation & Backup Exclusion**: The manifest sets `android:allowBackup="false"`. Sessions, credentials, and imported custom fonts remain exclusively inside app-private sandbox storage and are never uploaded to system cloud backups.
- **Dual-Loopback Gateway Authentication**: The local gateway binds only to loopback addresses (never exposed to LAN or public networks) and enforces a per-install 256-bit random token, Host/Origin checks, and single-use anti-replay HMAC signatures to block unauthorized calls from other apps or web pages.

---

## 2. Optional Zero-Privacy Anonymous DAU Boundary (One-Tap Opt-Out)

Following open-sourcing, the legacy closed-beta activation gate has been completely removed. To understand aggregate daily active usage and version/Android API adoption without collecting personal data, Codnexture includes an optional, opt-out anonymous daily active counter:

| Category | Exact Scope |
|---|---|
| **Endpoint & Frequency** | `POST https://117.72.43.36/cnx-stats/v1/ping` (system CA verified TLS); fires at most once per UTC+8 calendar day on startup (plus once more on the same day after an app upgrade) on a background daemon thread with a 4-second timeout; errors are silently ignored and never block UI or startup. |
| **Only 3 Fields Sent (≤ 512 B)** | `anon_id` (a local random UUID v4 generated in app private storage, never linked to IMEI, Android ID, OAID, or any account), `app_version`, and `os_api` (Android SDK integer). |
| **One-Tap Opt-Out** | Disable **Settings → General → Allow anonymous daily active stats** at any time. Turning it off immediately erases the stored local `anon_id`, date, and version markers; re-enabling generates a fresh random UUID. |
| **Zero IP Storage & Midnight Purge** | The server never logs or stores client IP addresses. It hashes `anon_id` with a per-day ephemeral random salt (`HMAC-SHA256`) solely for same-day deduplication and purges both the salt and dedup table automatically after UTC+8 midnight, keeping only aggregate daily counts. |
| **Auditable Open Source** | Client: [`CodexAnonStats.java`](https://github.com/chenshi723/hachineo/blob/main/android/java/ha/chi/neo/CodexAnonStats.java); Server: [`server/codnexture-stats/server.py`](https://github.com/chenshi723/hachineo/blob/main/server/codnexture-stats/server.py). |
| **Never Collected or Uploaded** | Prompts, chat history, source code, local files, filesystem path listings, OAuth tokens, OpenAI / custom API keys, custom endpoint URLs, terminal output, clipboard contents, screen captures, hardware IDs, or IP addresses. |

> **Sister App Boundary**: **HachiNeo** (`ha.chi.neo`), built from the same open-source repo, does not include this anonymous DAU ping and remains strictly zero first-party telemetry.

---

## 3. Complete Outbound Network Inventory

Aside from destinations you explicitly instruct models or terminal commands to contact, Codnexture initiates outbound requests only for the following explicit purposes:

| Purpose | Trigger | Destination | Integrity & Security Controls |
|---|---|---|---|
| **Model Inference & Official Sign-in** | When you send a message or sign in | Official OpenAI endpoints (via `codex-app-server`) or your explicitly configured compatible endpoint (Responses / Chat Completions) | Direct device-to-provider TLS with zero author relay; local proxy enforces anti-SSRF and DNS pinning checks |
| **Optional Anonymous DAU Counter (Opt-Out)** | At most once per UTC+8 day on startup; toggle off in **Settings → General** | `https://117.72.43.36/cnx-stats/v1/ping` | Sends only local random UUID + app version + API level (≤ 512 B); zero IP storage, daily ephemeral salt purged at midnight; client & server fully open-sourced |
| **In-App Update Checks** | Opening **Settings → Updates** or periodic background checks (can be disabled in Settings) | `api.github.com` (`chenshi723/codnexture` Releases) and static release manifest fallback on rate limit | Enforces **official APK signing certificate pinning** + **SHA-256** verification; static fallback manifest enforces built-in **Ed25519** signature verification |
| **Toolchain & Optional Components** | First-run setup or manual install in Extensions | GitHub Releases (including [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k)), official Termux repos & mirrors | Every artifact is verified against pinned SHA-256, Termux PGP keys, or Ed25519 index signatures |

---

## 4. Permission Boundaries & Defense in Depth

See [Permissions](docs/permissions.md) for the complete per-permission breakdown:

- **High-Sensitivity Permissions Never Requested**: Camera (`CAMERA`), Microphone (`RECORD_AUDIO`), Location (`ACCESS_*_LOCATION`), Contacts, SMS, Call Logs, Calendar (`READ_CALENDAR`), App Usage Stats (`PACKAGE_USAGE_STATS`), Notification Listener (`NotificationListenerService`), and live screen capture (`MediaProjection`).
- **Optional Device Collaboration Off by Default**: Shizuku and DroidHand device collaboration are disabled by default and require explicit user opt-in.
- **Hard Blocks on Banking, Wallets & 2FA**: Accessibility/device-tool channels automatically redact password fields and **hard-block in code** whenever the foreground window belongs to banking apps, Alipay/wallets, password managers, 2FA authenticators, or OS permission dialogs.
- **Local Development Guardrails**: Built-in malicious repository pre-checks, symlink-escape path verification, streaming secret redaction, and automatic denial of high-risk approvals during unattended scheduled tasks.
- **Locally Scrubbed Diagnostic Bundles**: Exporting a troubleshooting bundle scrubs API keys, tokens, emails, and message bodies locally (with no full chat transcripts included) and hands the zip to the Android share sheet for your review before sending.

---

## 5. Independent APK Signing Certificate Verification

Before installing `codnexture.apk` or `codnexture-36.apk`, verify that its APK signing certificate matches our official **SHA-256 fingerprint**:

```text
Official Release Signing Certificate SHA-256 Fingerprint:
851cb71c65975e230b315f64c3f536841009b781fc4556375a3af25f15530fe6
```

Run either command on your computer or in a local terminal:

```bash
# Option 1: Android SDK apksigner (recommended)
apksigner verify --print-certs codnexture.apk

# Option 2: JDK keytool
keytool -printcert -jarfile codnexture.apk
```

Confirm the `SHA-256` digest matches character-for-character (ignoring case and colons). If it does not match, the APK was re-signed or tampered with — do not install it, and download exclusively from [`chenshi723/codnexture` Releases](https://github.com/chenshi723/codnexture/releases).

---

## 6. Full Open-Source Code & Auditable Foundations

Both Codnexture and HachiNeo are fully open-sourced under **GNU AGPL-3.0** ([LICENSE](LICENSE)), allowing anyone to inspect and reproduce the Android app, local gateway, toolchain scripts, and anonymous stats server:

- [`chenshi723/hachineo`](https://github.com/chenshi723/hachineo): Unified GNU AGPL-3.0 source repository for HachiNeo (`ENGINE=agy`) and Codnexture (`ENGINE=codex`), preserving the Apache-2.0 historical baseline (`LICENSE-APACHE-2.0` / `NOTICE`), 7 Lean 4.36.0 formal verification models (304 public theorems), and the anonymous DAU server (`server/codnexture-stats/server.py`).
- [`chenshi723/codex-android-16k`](https://github.com/chenshi723/codex-android-16k): Publicly auditable Apache-2.0 build scripts, 4 Android compatibility patches, and release checksums for the 16KB page-aligned static Codex binary.

---

## 7. Third-Party Endpoint Risk Notice

When you send prompts, code snippets, or tool output to official OpenAI or a user-configured third-party compatible endpoint, that traffic is processed by the selected provider under its own privacy policy. Never send confidential code or sensitive credentials to untrusted third-party relays.

---

## 8. Private Vulnerability Reporting

Please do not report security or privacy vulnerabilities in public GitHub Issues or the QQ group. Submit confidential reports via [GitHub Security Advisories](https://github.com/chenshi723/codnexture/security/advisories/new). See [SECURITY.md](SECURITY.md) for the full security policy.
