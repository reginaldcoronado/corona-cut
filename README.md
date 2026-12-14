# CORONA CUT • Edit Bay (`v17.1`)

**Mobile-first, zero-server PWA for capturing, inspecting, rough-cutting, and grading raw media on the fly—with seamless local-first handoff to Corona Forge.**

- **Live Deployment:** `https://corona-cut.pages.dev/edit-bay.html` (and root `index.html` aligned to Edit Bay v17.1)
- **Tiers:** `Free (Live) • Pro Labs (soon)`
- **Roadmap Reference:** Guided by **✈️ Sita dev** principles (zero-server PWA architecture, two-tier Public-Peek + Private Pro-Lab model, and strict non-overlapping scope with **Corona Forge**).

---

## Role & Ecosystem Boundary

| Capability | Corona Cut (`v17.1` Edit Bay) | Corona Forge |
| :--- | :--- | :--- |
| **Primary Face & Intake** | **Edit Bay** (`edit-bay.html`) — faithful raster, vector, RAW/studio preview, 3D wireframe & video intake | **Cut Command** & multi-scene finishing suite |
| **Timeline & Cutting** | **Cut Bay** (`30s`–`300s` tape-measure ruler, synchronized playhead, track add/delete, drag/drop, razor/split, eject) | Heavy multi-track assembly, BPM beat sync, trim/stretch & mastering |
| **Audio Handling** | **Add audio** to Cut Bay tracks for rough cutting & previewing | **Audio silencing / muting** & final audio mixdown |
| **Governance & Storage** | Local-first folder saving (`showSaveFilePicker()`), QR & `localStorage` handoff | **Studio AD & RBAC** & **Scene Vault** |

---

## Key Features in `v17.1`

1. **Faithful Media Stage (Zero Reinterpretation):**
   - Starts completely empty (no pre-loaded sample media).
   - Previews rasters (`.png`, `.jpg`, `.jpeg`, `.webp`, `.avif`, `.bmp`, `.ico`), vectors (`.svg`, `.xml`), animated/scene JSON (`.gif`, `.json`), studio/RAW previews (`.psd`, `.tga`, `.tif`, `.tiff`, `.raw`, `.cr2`, `.nef`, `.arw`, `.dng`), 3D wireframes (`.obj`, `.stl`), and browser-playable videos (`ford.mp4`, `.mov`, `.webm`) with **1-Click Grab Video Frame to Stage**.
   - Displays plain-English status and conversion notices in `#bay-media-notice` directly below the dropzone.
2. **Synchronized Playhead & Tape-Measure Cut Bay (`30s` to `5m`):**
   - Dedicated **Playhead / Timeline** and **Track Controls** tabs.
   - Synchronized `Media`, `Rewind`, `Play`, `Pause`, `Stop`, `Forward`, and `Eject Selected Media` controls so the playhead, timeline cursor, and video stage stay aligned.
   - Tape-measure tick lines (`1s`/`5s`/`10s`/`30s`/`60s` scales) and live dual playhead counters (`0.0s` + `00:00.0`).
   - Eject/delete selected media from tracks either via button or by dragging a clip onto the eject dropzone / outside the timeline.
3. **Easy Mode + Pro Mode + Field Tools:**
   - 3-step workflow, **Color & Look Buddy**, 4 movie looks, **🗑️ Unload / Delete**, **❓ How to Do It (3 Easy Steps)**, Screen Wake Lock + battery watchdog, Slate/Clapperboard OCR, voice/text proofing markers, and collapsible **🔧 Pro Mode** (sliders, `.cube` 3D LUT loader, safe zones, and `./corona-bridge.js` QR generator/scanner).
4. **Direct Folder Saving & Corona Forge Handoff:**
   - Save original media after cutting/editing on the fly or convert/export `.png`, `.webp`, and `.jpg` directly to a chosen folder via `window.showSaveFilePicker()` (with download fallback).
   - Click **Send to Corona Forge →** to package clips, looks, markers, and timeline state for `https://corona-forge.pages.dev/edit-bay`.

---

## Repository Files & GitHub Pages Alignment

- `edit-bay.html` — Primary **Corona Cut v17.1** Edit Bay application.
- `index.html` — Should mirror or redirect directly to `edit-bay.html` so **Edit Bay** is the landing face of Corona Cut (and `Cut Command` links point to Corona Forge).
- `corona-bridge.js` — Shared `corona-ecosystem-handoff-v15-ai` helper module (URL/QR handoff, `SimpleAI`, install & how-to helpers).
- `manifest.webmanifest` & `sw.js` — PWA install metadata, Share Target configuration, and offline cache list (ensure `edit-bay.html` and `corona-bridge.js` are precached and cache version is bumped to `v17.1`).