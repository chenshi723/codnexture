# Modular Linux Toolchain & Memory Management (`cc-mem`)

**English** · [简体中文](toolchain-and-memory.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

Codnexture ships a real on-device Linux toolchain relocated cleanly inside app-private space — **no Root and no proot** — paired with `cc-mem` so heavy builds, renders, and local AI workloads do not get killed mid-run.

---

## 1. Non-Root 19-Module Linux Toolchain (329 Packages)

All packages come from official Termux repositories and university mirrors (verified against Termux PGP keys and pinned SHA-256 checksums), relocated via equal-length prefix mapping so binaries run natively on ARM64 Android:

| Group Coverage | Included Highlights |
|---|---|
| **Core & CLI** | `bash`, `git`, `git-lfs`, `tmux`, `ripgrep`, `fd`, `jq`, `curl`, `openssh` |
| **Compilers & Android Build** | `clang 21`, `cmake`, `ninja`, `OpenJDK 21`, `aapt2`, `d8`, `apksigner` (compile & sign Android APKs directly on-device) |
| **Languages & Runtimes** | Python 3.14 (`uv`, `ruff`), Node 26 (`bun`, `deno`, `pnpm`), Go 1.27, Rust, Kotlin/Scala/Maven, PHP 8.5, Erlang/Elixir, Lisp/Scheme, Nim/Crystal/D, Haskell |
| **Media & Graphics** | `ffmpeg 9` with `h264_mediacodec` hardware encoding (>3× faster than software x264), GPU utilities |
| **Optional Ed25519-Verified Components** | Headless Chromium, GitHub CLI (`gh`), Blender 3D, Godot, LibreOffice, Pandoc, OCR, LaTeX (Tectonic), local `llama.cpp`, OpenSCAD, Octave, scientific Python, GPU drivers |
| **Hardware Debugging** | Plug in an OTG USB cable to debug another phone with `usb-adb` |

- **Download integrity**: Segmented resumable downloads verified against pinned SHA-256 digests, Termux `Release.gpg` PGP keys, and Ed25519-signed component indexes (`components.json.sig`).

---

## 2. Memory Profile of the Pure-Native UI

- **Zero persistent WebView shell**: Cold launching Codnexture and chatting in the pure-Java session drawer, chat timeline, composer, and file tree uses **zero Chromium renderer processes**.
- **On-demand isolated tools**: WebViews are instantiated lazily only when you open an on-demand D-class tool (document viewer, terminal, or live HTML/Eruda preview) inside an isolated virtual origin with strict CSP and automatic eviction under memory pressure.
- **First-scroll HWUI/Skia warm-up**: On the very first scroll of a long conversation after cold start, `PSS` rises once as Android HWUI/Skia allocates glyph atlases and GPU surface buffers (>95% inside `Graphics` / `GL mtrack` / `EGL mtrack`), then plateaus flat with **0% jank** (`p50 3.67 ms` warm scroll).

---

## 3. Reading Android Memory Correctly (`MemAvailable` vs. `free`)

Do not panic over `free` reporting high "used" memory — Android uses spare RAM as a reclaimable file cache. Check **`MemAvailable`** in `/proc/meminfo` (or `priv 'dumpsys meminfo'` when Shizuku is enabled) to see how much RAM processes can actually claim without triggering Android's low-memory killer (`lmkd`).

If a heavy build gets killed mid-turn, inspect `lmkd` events (with Shizuku):

```sh
priv 'logcat -d -b events' | grep -E 'killinfo|am_mem_factor|am_kill'
```

---

## 4. Using `cc-mem` During Heavy Workloads

`cc-mem` is off by default and can be enabled in Settings (with Shizuku) to prevent background bloatware from starving heavy builds or local renders:

- `cc-mem status`: Inspects current memory consumers, protected system roles, and killable background apps.
- `cc-mem clear`: Stops non-allowlisted background apps (`am stop-app`) while automatically protecting foreground/split-screen apps, launchers, keyboards, accessibility services, VPNs, WebView providers, and stable `ContentProvider` / `packageDependencies` targets.
- `cc-mem run -- <command>`: Clears background apps before starting, monitors every 2 seconds while `<command>` runs, and force-stops returning background offenders.
- `cc-mem tame <package>`: Applies `restricted` background restriction (`cc-mem untame <package>` restores it).

> **Note**: Whitelist messaging apps whose push processes you need in real time before running `cc-mem clear` or `cc-mem run`.
