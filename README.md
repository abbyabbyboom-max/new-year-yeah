# White Elephant Night · Photo Booth 派对拍照亭

A single-file, zero-build browser photo booth built for holiday parties. Designed for **macOS Chrome + iPhone Continuity Camera** with native 1080p streaming, high-resolution offscreen rendering, vintage frames, frosted-glass drawing, snow globe effects, and MediaPipe hand gestures.

单文件、零构建的浏览器派对拍照亭，支持在 **macOS Chrome** 中通过苹果原生**连续互通相机（Continuity Camera）**调用 iPhone 摄像头进行 1080p 拉流、高清剪裁成片与四连拍相纸条导出。

---

## Features · 主要功能

- **Native 1080p camera capture**: Requests `1920×1080` (`ideal`) and displays the actual negotiated stream resolution next to the camera selector and in the status bar.
- **Decoupled preview & HD capture**: Keeps live preview snappy at `900×1200` while re-rendering shutter captures directly from `<video>` at `1440×1920`.
- **High-resolution 4-photo strips**: Exports full strips at `1512×6706` (`1080×1440` per photo) with proportionally scaled borders, sprocket holes, title, date, and bows.
- **6 Vintage Frames · 6 款相框**: Velvet Curtain, Red Toast, Midnight Ballroom, Crystal Ball 水晶球, Postcard Collage, Jazz Dance.
- **3 Interactive Modes · 3 种模式**: Classic, Frosted 玻璃霧 (draw/wipe on fogged glass), Snow Globe (animated snow; shake by tap or wave).
- **5 Filters · 5 种滤镜**: Natural, Vintage, Noir, Golden, Flash.
- **Touchless Hand Gestures · 手势控制** (via MediaPipe): switch frames/filters, start a shoot, draw on glass, shake snow, trigger confetti, and dwell-click buttons.
- **Local Gallery & Slideshow · 相簿与轮播**: Saves photos in IndexedDB with download/share support, track/grid views, host clear-all protection, and auto-idle slideshow.

---

## Output Resolutions · 输出规格

| Stage | Resolution | Notes |
| :--- | :--- | :--- |
| Camera stream request | `1920 × 1080` (`ideal`) | Supports `1920×1080` (16:9) & `1920×1440` (4:3) via centered `cover` crop |
| Live preview (`#stage`) | `900 × 1200` | Smooth 60fps preview, gesture tracking, and frosted-glass drawing |
| Single photo (`1 photo`) | `1440 × 1920` | Re-rendered directly from live `<video>` frame, JPEG quality `0.95` |
| 4-photo strip (`4 photos`) | `1512 × 6706` | `1080 × 1440` per frame, JPEG quality `0.95` |

---

## Quick Start · 快速开始

1. Open [white-elephant-booth.html](./white-elephant-booth.html) directly in **Chrome** (no server or build step required; `file://` or `https://` works).
2. Allow camera permission when prompted.
3. On macOS with Continuity Camera enabled, pick your iPhone camera from the camera dropdown and confirm the resolution badge shows `1920×1080` (or `1920×1440`).
4. Pick a mode, frame, and filter, then tap **Take 4 photos** (or **1 photo**).

---

## Hand Gestures · 手势说明

| Gesture | Action |
| :--- | :--- |
| 👉 Swipe right (open hand) | Next frame |
| 👈 Swipe left (open hand) | Next filter |
| ✊ Fist / 👍 Thumb (hold) | Start 4-photo shoot |
| ✋ Open palm (hold) | Wipe glass (Frosted) / next frame (Classic) |
| ☝️ Point | Draw on fogged glass / move pointer |
| 🤏 Pinch | Click button under pointer |
| 👋 Wave (open hand) | Shake snow (Snow Globe) |
| 🤘 Rock (hold) | Launch confetti |

> Note: Hand gestures require an internet connection to load MediaPipe from CDN; touch/mouse and buttons always work offline.

---

## Documentation · 文档

- [Architecture · 架构说明](./docs/architecture.md)
- [1080p HD Upgrade Spec · 画质升级需求文档](./docs/photo-booth-1080p-spec.md)
