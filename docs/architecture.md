# Architecture · 架构说明

`white-elephant-booth.html` is a **zero-build, single-file HTML/CSS/JS** web application for a holiday party photo booth designed to run in Chrome (including macOS Chrome paired with an iPhone via Continuity Camera).

---

## 1. High-Level Structure

All markup, styling, embedded WebP cutout artwork (`ART_SRC`), and application logic live inside `white-elephant-booth.html`.

| Section | Key Symbols | Responsibility |
| :--- | :--- | :--- |
| Camera & device picker | `startCamera`, `camRes`, `showCamRes`, `listCams`, `camError` | Requests `1920×1080` video via `getUserMedia`, remembers the chosen device in `localStorage.booth_cam`, recovers when a camera disconnects/reconnects, and displays negotiated resolution in `#camres` and `#msg`. |
| Frame geometry & art | `ART_SRC`, `ART`, `geometry`, `clipWin`, `background`, `decor` | Embedded base64 WebP cutouts + vector drawing helpers for 6 vintage party frames. Logical layout coordinate space is `900×1200`. |
| Rendering pipeline | `renderScene`, `render`, `coverDraw`, `area`, `filterFx` | Decouples lightweight `900×1200` preview from `1440×1920` offscreen capture while keeping proportions, crops, filters, frosted mask strokes, snow, and confetti aligned. |
| Capture & printing | `session`, `sheet`, `paperFill`, `makeThumb`, `toBlob`, `showPrint` | Runs countdown capture directly from `<video>` at `1440×1920`, builds cached `120×160` tray thumbnails, composes high-res 4-photo strips (`1512×6706`, `1080×1440` per photo), and exports JPEG at quality `0.95`. |
| Storage & sharing | `openDB`, `store`, `persist`, `addPhoto`, `loadLocal`, `connectCloud` | Persists JPEGs locally in IndexedDB (`white-elephant-booth` / `photos` store); optionally integrates with host cloud APIs when `window.claude.use` is present. |
| Gallery & slideshow | `paint`, `item`, `slide`, `startShow`, `stopShow`, `armIdle` | Swipeable track view, grid view, delete-arming guard, optional host PIN clear-all, and idle-triggered full-screen slideshow with Wake Lock. |
| Hand gestures | `loadHands`, `track`, `handle`, `classify`, `swipe`, `ring` | Lazy-loads MediaPipe `@mediapipe/tasks-vision` `HandLandmarker` from CDN (VIDEO mode, 1 hand) for touchless frame/filter switching, shutter start, confetti, snow shaking, and frosted-glass finger drawing. |

---

## 2. Decoupled Preview vs. High-Resolution Capture Pipeline

```mermaid
flowchart LR
  V["video (1920x1080)"] --> C1["coverDraw (object-fit: cover, high quality)"]
  C1 --> F1["filterFx"]
  F1 --> P["renderScene(ctx, 900, 1200, true)\nLive Preview + Physics"]
  F1 --> H["renderScene(capCtx, 1440, 1920, false)\nShutter Capture"]
  M["mask (900x1200)\nFrosted strokes"] --> P
  M -- "scaled smoothly" --> H
  H --> T["120x160 thumbUrl\n(#tray)"]
  H --> S1["1 Photo JPEG\n1440x1920 @ 0.95"]
  H --> S4["sheet()\n1512x6706 Strip @ 0.95"]
```

### Key Design Choices
1. **Separate scratch canvases**:
   - Preview uses `sharp` and `fog` (`900×1200`).
   - High-res capture uses `hiSharp` and `hiFog` (`1440×1920`).
   - `mask` stays permanently at `900×1200` so taking a high-res photo never clears or resizes the user's frosted-glass drawing.
2. **Logical coordinate scaling (`900×1200`)**:
   - `background` and `decor` are drawn with `targetCtx.scale(W / 900, H / 1200)` around the logical `900×1200` frame coordinates. Vectors, borders, dashed strokes, shadows, and cutout placements render at full target resolution with identical proportions at any output size.
   - `geometry(1, W, H)` also scales the rounded-corner radius (`40 * W / 900`) so `clipWin` matches the scaled `decor` stroke cleanly.
3. **Physics isolation (`advance` flag)**:
   - `flakes` (Snow Globe) and `bits` (Confetti) are stored in `stage.width × stage.height` coordinates.
   - Only live preview frames (`advance = true`) step velocity/drift/pruning; shutter capture (`advance = false`) maps current positions to `(W, H)` without double-stepping.
4. **High-res 4-photo strip (`sheet`)**:
   - Scales the original `630×2794` strip layout by `k = w / 450` where `w = min(shots[0].width, 1080)`.
   - With `1440×1920` shots, each slot is `1080×1440` and the full strip is **`1512×6706`** (`~10.1 MP`, inside WebKit's `16.7 MP` canvas area limit while fitting the `1260px–1620px` width target).
   - Sprocket holes, paper fill, title, date line, and bows are drawn under `x.scale(k, k)` so every element scales crisply with the photos.

---

## 3. Frames, Modes, and Filters

- **6 Frames (`FRAMES`)**: Velvet Curtain, Red Toast, Midnight Ballroom, Crystal Ball 水晶球, Postcard Collage, Jazz Dance.
- **3 Modes (`MODES`)**: Classic, Frosted 玻璃霧 (finger/pointer wipe over blurred glass), Snow Globe (animated drifting snow; tap/wave to shake).
- **5 Filters (`FILTERS`)**: Natural, Vintage, Noir, Golden, Flash.

---

## 4. Camera Resolution Detection

`camRes()` reads `video.videoWidth × video.videoHeight` (falling back to `stream.getVideoTracks()[0].getSettings()`). `showCamRes()` updates:
- The `#camres` badge next to the camera selector `<select id="cam">`.
- The `#msg` status text upon startup and camera switching.
- Automatically refreshes via the `video` `resize` event if the stream negotiates a new resolution dynamically.

---

## 5. Persistence & External Dependencies

- **Local storage keys**:
  - `localStorage.booth_cam` — last selected `deviceId`
  - `localStorage.booth_me` — anonymous client identifier
  - `localStorage.booth_pin` — optional host clear-all PIN (first use sets it, 4+ digits)
- **IndexedDB**: Database `white-elephant-booth`, object store `photos` (`keyPath: 'id'`).
- **Optional CDN resources** (app still works offline for camera/capture/saving):
  - Google Fonts: `Cinzel Decorative`, `Cormorant Garamond`, `Great Vibes`, `Noto Serif TC`
  - MediaPipe Tasks Vision (`@mediapipe/tasks-vision@0.10.14`) + Hand Landmarker model
