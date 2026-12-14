# Changelog — Corona Cut (`corona-cut.pages.dev`)

All notable milestones, architectural updates, and scope boundaries for **Corona Cut** are documented below. **✈️ Sita dev** serves as the permanent roadmap reference source guiding zero-server PWA design, two-tier Public-Peek + Private Pro-Lab structure, and strict non-overlapping capability boundaries with **Corona Forge**.

---

## [v17.1] — 2026-12-14 (Edit Bay Primary Face, Synchronized Timeline/Playhead & Tape-Measure Ruler)
### Added
- **Edit Bay as the Primary Face of Corona Cut:** Promoted `edit-bay.html` as the primary face of Corona Cut (`CORONA CUT • EDIT BAY v17.1`).
- **Cut Command Assigned Solely to Corona Forge:** Removed Cut Command ownership from Corona Cut so Cut Command, audio silencing/muting, Scene Vault, Studio AD & RBAC, BPM beat sync, and mastering belong solely to **Corona Forge**.
- **Synchronized Timeline & Playhead Alignment:** Added synchronized playback (`Play`, `Pause`, `Stop`, `Rewind`, `Forward`) so the playhead, track sync cursor, and media stage advance and stop together without drift.
- **Dedicated `Playhead / Timeline` and `Track Controls` Tabs:** Grouped transport, razor/split, and eject controls inside dedicated `Playhead / Timeline` and `Track Controls` tabs above the Cut Bay ruler.
- **Tape-Measure Playhead Lines & Number Counters:** Added major, medium, and minor tick lines with numeric second labels across the `30s`–`300s` (`5m`) ruler plus a live dual counter (`0.0s` + `00:00.0`) attached directly to the playhead.
- **Media Transport & Eject Controls:** Added `Media`, `Rewind`, `Play`, `Pause`, `Stop`, `Forward`, and `Eject Selected Media` controls on the Playhead grouped tab and per-track rows, plus drag-and-drop ejection (`⏏️ Drop Clip Here to Eject` or dragging outside the timeline lane).
- **Field Capture & PWA Helpers:** Integrated Screen Wake Lock toggle, battery watchdog indicator, Slate/Clapperboard OCR helper, voice/text proofing markers pinned to playhead timestamps, and PWA Share Target intake readiness.

---

## [v16.1] — 2026-12-13 (Anti-Cannibalization Audio Scope & Cut Bay Refinement)
### Changed
- **Add-Audio-Only in Corona Cut:** Scoped audio silencing/muting solely to **Corona Forge** while retaining `+ Add Audio Track` and `🎵 Add Audio to Track` on Corona Cut's Cut Bay timeline for on-the-fly rough cutting.
- **Empty Initial Stage & Timeline:** Ensured `edit-bay.html` starts with zero default pre-loaded media on the stage or timeline tracks.
- **Visible On-Screen Notice (`#bay-media-notice`):** Positioned `#bay-media-notice` immediately below the dropzone so file load results and external conversion tips appear on screen without opening `F12 -> Console`.

---

## [v16.0] — 2026-12-13 (Visual Layout Lock & Cut Bay Timeline Spec)
### Added
- **30s–5m (300s) Stretchable Cut Bay Timeline:** Added a `30s` default ruler stretchable up to `300s` (`5 minutes`) with pointer/touch playhead scrubbing, track add/delete, drag-and-drop media, clip overlap/editing, and pointer/touch razor cutting/splitting.
- **Selectable Auto / Manual Timeline Staging:** Allowed users to toggle between automatic clip staging on media load and manual staging (`+ Stage Current Media`).
- **Simplified Header & Zero-Overlap Scope:** Standardized the tier label to `Free (Live) • Pro Labs (soon)` and omitted `Studio AD & RBAC` and `Scene Vault`.

---

## [v15.0.0] — 2026-12-12 (Shared Bridge, Kid & Easy Mode + Pro Mode)
### Added
- **Shared Ecosystem Bridge (`./corona-bridge.js`):** Integrated `corona-ecosystem-handoff-v15-ai` with Unicode-safe Base64URL helpers, `SimpleAI`, `mountHowToGuide`, `mountInstallButton`, local-first QR generation/scanning, and `Send to Corona Forge →` handoff packaging.
- **Grade-4 Kid & Easy Mode + Optional Pro Mode:** Added the 3-step top cards, **Color & Look Buddy**, 4 one-click movie looks, **❓ How to Do It (3 Easy Steps)** modal, **🗑️ Unload / Delete**, and collapsible **🔧 Pro Mode** controls (sliders, `.cube` 3D LUT loader, safe zones, QR handoff).
- **Stage Converter & Direct Folder Saving:** Added `Grab Video Frame to Stage`, `Save Original Media`, `Save PNG`, `Convert WebP`, and `Convert JPG` using `window.showSaveFilePicker()` with browser download fallback.

---

## [v14.2.0] — 2026-12-09 (Dedicated Edit Bay & WebP Handoff)
### Added
- Introduced `edit-bay.html` as a dedicated mastering monitor with live exposure, contrast, saturation, and hue sliders, `.cube` 3D LUT loading, 16:9 safe zones, master PNG export, and 480px compressed WebP thumbnail packing (`?forge_scene=`) routed to `corona-forge.pages.dev`.

---

## [v14.1.0 – v14.1.2] — 2026-12-09 (Universal Graphical Interpreter & Input Stability)
### Added
- Added client-side decoding and `<canvas>` rendering for rasters (`.png`, `.jpg`, `.jpeg`, `.webp`, `.avif`, `.bmp`, `.ico`), vectors/markup (`.svg`, `.xml`), animated/scene JSON (`.gif`, `.json`), studio/RAW headers and embedded JPEG previews (`.psd`, `.tga`, `.tif`, `.tiff`, `.raw`, `.cr2`, `.nef`, `.arw`, `.dng`), and 3D wireframes (`.obj`, `.stl`).

---

## [v14.0.0] — 2026-12-09 (Standalone Decoupling & Core Baseline)
### Added
- Decoupled `corona-cut` into an independent standalone repository (`corona-cut.pages.dev`) with isolated `coronacut_v14_*` storage and initial handoff routing to `corona-forge`.