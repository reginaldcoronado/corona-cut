# Changelog — Corona Cut

All notable changes to **Corona Cut** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [15.0.0-wip] - 2026-12-12
### Added
- **Shared Ecosystem Bridge (`corona-bridge.js` — `corona-ecosystem-handoff-v15-ai`):** Added Unicode-safe Base64URL encoding/decoding, `SimpleAI` co-adaptive helpers (`analyzeCutStage`, `analyzeForgeTimeline`, `explainForKids`), `mountHowToGuide` 3-step spotlight helper, `mountInstallButton` with `enableInstall` opt-out, `buildHandoffUrl`, `consumeHandoff`, `packWebPThumb`, `renderQR`, and `scanQRFromSource`.
- **Kid & Easy Mode / Pro Mode & 3-Step Guides:** Added Grade-4-friendly easy mode views, 3-step guide helpers (`#easy-cut-steps` and `mountHowToGuide`), and role-activation guidance across Edit Bay (`edit-bay.html`), Home (`index.html`), Studio AD (`studio-ad.html`), and Scene Vault (`scene-vault.html`).

## [14.2.0] - 2026-12-09
### Added
- **Dedicated Edit Bay & Mastering Stage (`edit-bay.html`):** Created an isolated post-production mastering page (`https://corona-cut.pages.dev/edit-bay`) featuring a full-width broadcast reference monitor, live exposure/contrast/saturation/hue grading sliders, custom `.cube` 3D LUT loading, 16:9 safe-zone and center crosshair overlays, master PNG export, and one-click **Save & Send to Corona Forge →** handoffs.
- **Unified Studio Navigation (`index.html`, `edit-bay.html`, `studio-ad.html`, `scene-vault.html`):** Standardized the top navigation bar across all pages with direct routing to **Edit Bay**.

## [14.1.2] - 2026-12-09
### Fixed
- **Window-Wide Drag-and-Drop & Native File Input (`index.html`):** Replaced nested `onclick` triggers with native `<label for="gfx-file-input">` bindings, added `document.documentElement` `dragover`/`drop` interception so files dropped anywhere on the page render directly onto `#gfx-canvas` without opening a new browser tab, switched raster decoding to `FileReader.readAsDataURL()`, and added input-value reset so re-selecting the same file always triggers rendering.

## [14.1.1] - 2026-12-09
### Changed
- **Auto-Scene Creation on Graphic Attach (`index.html`):** Updated `attachGraphicToActiveScene()` so clicking **+ Attach Graphic to Active Scene (For Forge Handoff)** automatically provisions a new `SCN-*` scene (derived from the uploaded file's name, `30s` default target duration, and active stage LUT) whenever the Scene Database has no active scene selected, eliminating the blocking empty-database alert.

## [14.1.0] - 2026-12-09
### Added
- **Universal Graphical Interpreter & LUT Reference Stage:** Added drag-and-drop decoding, metadata/header inspection, and HTML5 Canvas rendering for standard/next-gen rasters (`.png`, `.jpg`, `.webp`, `.avif`, `.bmp`, `.ico`), scalable vectors (`.svg`, `.xml` at `1x`/`2x`/`4x`), animated/scene JSON (`.gif`, Lottie `.json`), pro studio binary & camera RAW containers (`.psd`, `.tga`, `.tif`, `.cr2`, `.nef`, `.arw`, `.dng` with embedded JPEG preview extraction), 3D mesh wireframes (`.obj`, `.stl`), and `.cube` 3D LUT color grading.
- **Broadcast Safe-Zone Overlay & Graded PNG Export:** Added 90% Action Safe / 80% Title Safe HUD toggles, one-click graded `.png` export, and direct Scene attachment for Corona Forge handoff.

## [14.0.0] - 2026-12-09
### Added
- **Standalone Repository & Portfolio Hub Decoupling:** Separated `corona-cut` into an independent standalone repository (`reginaldcoronado/corona-cut`) with isolated `coronacut_v14_*` storage and neutral `Studio Editor` session fallback.
- **Interactive Scene Database Table:** Track target duration, LUT presets, status, and per-scene Pomodoro counts with one-click timer loading.
- **Web Audio API Chime (`00:00`):** Zero-dependency synthesized completion chime at the end of Focus and Break timers.
- **Corona Forge Interoperability Bridge:** One-click **Send Scene to Corona Forge →** handoff (`?forge_scene=...`) and JSON/CSV backup & restore[cite: 12, 13, 14, 15].