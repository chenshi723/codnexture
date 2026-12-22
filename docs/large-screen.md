# Large-Screen, Foldables & Android 16+ Work Island

**English** · [简体中文](large-screen.zh-CN.md) · [Docs Hub](README.md) · [Home](../README.en.md)

Codnexture's 144Hz pure-Java native workspace adapts continuously to **window width** and physical **hinge/fold geometry**, turning landscape tablets and unfolded foldables into a 3-pane desktop-class studio while keeping phones fluid and responsive.

---

## 1. Responsive Column Breakpoints

Layout transitions react live to window width (supporting split-screen, rotation, and folding):

| Window Width | Column Mode | Workspace Behavior |
|---|---|---|
| `< 840 dp` | **1-Column** | Center chat (or center docked page) fills the window. Left session drawer and right tools/files open as smooth modal overlays with swipe gestures. |
| `≥ 840 dp` | **2-Column** | Center chat pairs side-by-side with **either** the docked left session drawer **or** the docked right pane (file tree, terminal, Git, or viewer). |
| `≥ 1000 dp` | **3-Column Studio** | Left session drawer + center chat + right file tree / terminal / Git / viewer stay docked simultaneously when width accommodates minimum column budgets (`minDrawer + minChat + minFiles`). |
| Short landscape (`height < 500 dp`, `width ≥ 720 dp`) | **Compact Drawer** | Initializes drawer width to compact `240 dp` to preserve vertical and horizontal editing room. |

---

## 2. Draggable Splitters & Width Persistence

- **Draggable handles**: Both docked column dividers and overlay drawer edges support smooth frame-coalesced dragging (`10 dp` docked hit area, `16 dp` overlay edge strip, trackpad/mouse horizontal resize cursor on API 24+, and full RTL drag mirroring).
- **Double-tap reset**: Double-tap or click-activate a splitter handle to snap that column back to its default width.
- **Per-pane memory**: Docked drawer (`240–560 dp`, default `286 dp`), file tree (`280–680 dp`, default `340 dp`), terminal, and right-side tool panels persist their widths independently.

---

## 3. Foldables & Hinge Awareness (`Fold.java`)

Codnexture reflects on `androidx.window.extensions.WindowExtensionsProvider` (zero external library bloat) to detect physical creases:

- **Tri-fold (2 vertical creases)**: Drawer, chat, and right files/tools align cleanly across the three physical panels.
- **Book-style foldable (1 vertical crease)**: Keeps a `≥ 4 dp` non-interactive gap across the hinge so text and buttons never cross a fold. Opening the right pane yields the left drawer so chat and the active tool each occupy one clean leaf.
- **Tabletop / half-open horizontal fold**: Constrains content to the tallest unobstructed segment and adjusts IME keyboard lift so inputs never cross the horizontal crease.
- **Toggle anytime**: You can turn fold-aware layout off in **Settings → Appearance** to use standard width breakpoints.

---

## 4. Docked 3-Pane Studio Tools & Terminal

Right-column tools run cleanly alongside your active Codex conversation without losing scroll position:

- **Multi-Tab Real Terminal**: Shares the exact same non-root Termux/Linux environment with mobile extra keys (`Esc`, `Tab`, sticky `Ctrl`/`Alt`, arrows, `PgUp`/`PgDn`, font sizing) and background output replay.
- **Docked File Editor & Offline Viewers**: Code editor with conflict detection, Markdown preview, offline PDF (`pdf.js`), Word/Excel viewers (plus PPT/DOC when LibreOffice optional component is installed), and Git panel (status, line-by-line diff, commit, branch switch/create, pull/push).
- **Live HTML Preview + Offline Eruda DevTools**: Preview web apps or HTML games right beside chat and tap **Pick element** inside bundled offline **Eruda** to send the exact DOM node/selector directly into the Codex composer.
- **4 Monet Themes × Light/Dark + 10 Languages**: Includes 4 dynamic skins (8 themes), custom local TTF/OTF/WOFF/WOFF2 font import (`u:<id>`), and 10 UI languages with full Arabic RTL mirroring.

---

## 5. Android 16+ Native Work Island (Live Updates)

Codnexture brings live Codex progress directly onto system **Live Updates / Dynamic Islands** with **zero overlay permission, zero companion app, and zero vendor whitelist**:

- **Supported Systems (Android 16+ / API ≥ 36)**: Honor MagicOS Capsule, OPPO/OnePlus ColorOS Fluid Cloud, Xiaomi HyperOS Super Island, and Pixel / Samsung OneUI Live Updates via standard `POST_PROMOTED_NOTIFICATIONS` + `Notification.ProgressStyle` + `setRequestPromotedOngoing(true)`.
- **10 Action-Specific White Vector Icons & Dynamic Ring**: Automatically reflects current state (preparing, thinking, searching, reading, editing, running command, subagents, background task, checklist progress, waiting for confirmation) + 8-second auto-dismiss on completion.
- **Strict Payload Redaction**: Displays only generic action labels, timer, and checklist counts — never file paths, command bodies, error text, or secrets.
- **Automatic Fallback**: On Android 8.0–15 or when promoted notifications are not granted, automatically falls back to a single clean persistent progress notification.
