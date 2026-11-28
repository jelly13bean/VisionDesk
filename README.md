<div align="center">

<img src="assets/desktopBg.png" alt="VisionDesk Desktop Wallpaper" width="100%" style="border-radius: 12px;" />

<br /><br />

<img src="assets/photoeditor.png" height="48" alt="Image Studio" /> &nbsp;
<img src="assets/vision.png" height="48" alt="Vision Lab" /> &nbsp;
<img src="assets/files.png" height="48" alt="Files" /> &nbsp;
<img src="assets/board.png" height="48" alt="Whiteboard" /> &nbsp;
<img src="assets/game.png" height="48" alt="Space Shooter" />

<h1>👁️ VisionDesk</h1>

<p>
  <strong>A Retro-Inspired, Bare-Hand Gesture-Controlled Computer Vision Desktop Environment</strong><br />
  <sub>Built with Python, OpenCV, MediaPipe Hands, NumPy, Matplotlib &amp; PySide6 · Course <code>26B12CS316</code> / <code>26B16CS316</code> (IPCV)</sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/PySide6-Qt6_Shell-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6" />
  <img src="https://img.shields.io/badge/OpenCV-52_CV_Ops-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/MediaPipe-21_Landmarks-0097A7?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe" />
  <img src="https://img.shields.io/badge/NumPy_%26_Matplotlib-Pipeline_Plots-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy and Matplotlib" />
</p>

<p>
  <a href="#-vision-mode--gesture-engine">Vision Mode</a> •
  <a href="#-the-application-suite">Apps</a> •
  <a href="#-image-studio--52-non-destructive-cv-tools">52 CV Tools</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-course-syllabus--assignment-mapping">Syllabus Map</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-test-suite">Tests</a>
</p>

</div>

---

## ⚡ Overview

**VisionDesk** is a self-contained miniature operating system written in Python—complete with a `Cover`-scaled live wallpaper engine, `Press Start 2P` pixel typography, a floating frosted-glass taskbar with a clock &amp; calendar popup, an on-screen fingertip cursor overlay, and **five native applications**.

Every window, slider, canvas, and arcade ship can be controlled either with a **mouse &amp; keyboard** or **completely hands-free via your webcam** using **Vision Mode** (30 FPS MediaPipe Hand Landmarker + custom signal conditioning).

| 🖥️ **5** Native Apps | 🧪 **52** Image Studio Tools | 🔁 **13** Lab Workflows | 📷 **7** Live Webcam Modes | 🖐️ **7** Hand Gestures | ✅ **170** Automated Tests |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Integrated OS shell | Across 9 CV sections | One-click assignment replay | Real-time OpenCV filters | `1€` filtered &amp; latched | Across 7 test suites |

---

## 🖐️ Vision Mode &amp; Gesture Engine

Toggle the **Vision** pill in the taskbar to spin up `GestureEngine` on a dedicated `QThread` (30 FPS capture + MediaPipe `HandLandmarker` inference), keeping the Qt UI completely lock-free.

### Gesture Control Matrix

| Gesture | Recognizer Signal | Desktop Shell | Image Studio | Whiteboard | Space Shooter |
| :---: | :--- | :--- | :--- | :--- | :--- |
| ☝️ **Point** | `point` | Smooth cursor tracking (`INDEX_TIP`) | Hover tools, sliders &amp; canvas | Aim brush / toolbar | Steer ship horizontally (`target_x`) |
| 🤏 **Pinch** | `pinch` | Click / launch app (`PinchTrigger`) | Click UI, drag sliders, crop ROI, click-to-seed | Hold to draw stroke; tap toolbar | Hold to fire lasers; start game |
| ✋ **Open Palm** | `open_palm` | — | Return Home (`go_home`) | Return Home (`go_home`) | Return Home (`go_home`) |
| 👋 **Swipe L / R** | `swipe_left` / `swipe_right` | — | Navigate back Home | Navigate back Home | *Ignored* (`consumes_navigation_gestures = True`) |
| ✌️ **Two Fingers** | `two_fingers` | — | Toggle **Compare with Original** | Cycle brush palette color | **Play Again** on Game Over |
| ✊ **Fist** | `fist` | — | Tracked at `INDEX_MCP` | Toggle **Pen / Eraser** | Latched restart (menu / game over) |

### Why It Feels Snappy (Signal Conditioning)

Raw webcam landmarks jitter and flicker—especially when closing a pinch or tilting a hand sideways. VisionDesk solves this in two pure-Python layers (`ui/pointer.py` &amp; `apps/space_shooter/hand_control.py`):

- **Adaptive One Euro (`1€`) Filter** (`PointerFilter`): Aggressively damps high-frequency fingertip jitter while stationary, yet drops smoothing nearly to zero during fast hand sweeps for crisp responsiveness.
- **Pinch Hysteresis &amp; Edge Triggering** (`GestureRecognizer` + `PinchTrigger`): Enters pinch at normalized thumb–index distance `< 0.055` (or palm ratio `< 0.28`) and requires clear separation (`> 0.075` / `> 0.38`) to release—guaranteeing **one click per deliberate pinch** (`0.30s` cooldown) and suppressing the launch pinch until release so opening an app never triggers an accidental click inside it.
- **Hover Grace Window** (`HoverTracker`): Expands hit-boxes by `10 px` with a `0.35s` grace period so the physical act of pinching your fingers together never slides the cursor off a tile mid-click.
- **Game Input Conditioning** (`AxisSmoother` + `GestureLatch`): Frame-rate-independent exponential smoothing (`1 - exp(-rate * dt)`) with a dead zone + hold-and-release latching prevents ~70° tilted-hand landmark flicker from misfiring a restart.

---

## 🧩 The Application Suite

<table>
  <tr>
    <td width="64" align="center"><img src="assets/photoeditor.png" height="44" alt="Image Studio" /></td>
    <td>
      <strong>Image Studio</strong> — <code>apps/image_studio/</code><br />
      Non-destructive computer vision workstation featuring <strong>52 operations in 9 sections</strong>, background worker previews (30 ms debounce), odd-only kernel guards, automatic <code>3000 px</code> edit scaling (source files untouched), interactive <strong>drag-to-crop</strong> &amp; <strong>click-to-seed</strong> canvas, live <strong>Matplotlib histograms</strong>, <strong>PSNR</strong> quality readouts, full undo/redo history, <strong>13 replayable Lab Workflows</strong>, and assignment-style <strong>Matplotlib subplot figure export</strong>.
    </td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/vision.png" height="44" alt="Vision Lab" /></td>
    <td>
      <strong>Vision Lab</strong> — <code>apps/vision_lab/</code><br />
      Live webcam OpenCV pipeline sharing the exact same parameter slider system as Image Studio. Supports <strong>7 real-time modes</strong> (<em>Camera, Grayscale, Canny edges, Count objects via Otsu + contours, HSV Colour tracking with wrap-around hue &amp; moment centroids, Motion detection via frame differencing, and Shi-Tomasi Live corners</em>) plus one-click <strong>Snapshots</strong> saved straight into <code>images/</code>.
    </td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/game.png" height="44" alt="Space Shooter" /></td>
    <td>
      <strong>Space Shooter</strong> — <code>apps/space_shooter/</code><br />
      A <strong>60 FPS</strong> retro arcade shooter (<code>960×640</code> logical canvas) rendered <strong>100% with OpenCV &amp; NumPy alpha compositing</strong> (zero-copy <code>QImage.Format_BGR888</code> paint). Features vectorized multi-layer parallax starfields, 24 pre-baked asteroid rotations, splitting large asteroids, weaving enemy ships, 4 power-ups (<code>DOUBLE SHOT</code>, <code>RAPID FIRE</code>, <code>SHIELD</code>, <code>2X SCORE</code>), streak multipliers (<code>1.25× / 1.5× / 2.0×</code>), persistent <code>high_score.json</code>, and both Keyboard (<code>←/→</code> or <code>A/D</code>, <code>Space</code>, <code>P</code>, <code>R</code>, <code>Esc</code>) and Vision Mode controls.
    </td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/board.png" height="44" alt="Whiteboard" /></td>
    <td>
      <strong>Whiteboard</strong> — <code>apps/whiteboard_app.py</code><br />
      Gesture-ready digital canvas with <strong>Pen</strong>, <strong>Eraser</strong>, <strong>Line</strong>, <strong>Rectangle</strong>, and <strong>Ellipse</strong> tools, multi-color palette swatches, variable brush size (<code>1–24 px</code>), <code>Ctrl+Z</code> / <code>Ctrl+Y</code> undo/redo, a protected toolbar hit-zone (<code>y &lt; 68 px</code>) so pinching buttons never draws stray marks, and instant PNG export to <code>images/</code>.
    </td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/files.png" height="44" alt="Files" /></td>
    <td>
      <strong>Files &amp; Wallpaper Settings</strong> — <code>apps/files_app.py</code> · <code>ui/settings_dialog.py</code><br />
      Cached thumbnail gallery for <code>images/</code> with one-click <em>"Open in Image Studio"</em>, isolated PDF launcher for course documents, and a gesture-friendly <strong>Settings Dialog</strong> (<code>⚙</code>) that updates desktop wallpapers live from local presets (<code>desktopBg.png</code>, <code>desktopBg2.png</code>), local files, or <strong>Google Images / Google Drive / Web URLs</strong>.
    </td>
  </tr>
</table>

---

## 🎨 Image Studio — 52 Non-Destructive CV Tools

> **Non-Destructive Guarantee:** Every live preview is recomputed cleanly from the active history step on a background `ProcessingWorker`—sliding controls never compounds artifacts, and original image files on disk are never overwritten.

<details>
<summary><strong>📚 Click to expand all 52 Operations (9 Sections) &amp; 13 Replayable Lab Workflows</strong></summary>

### Implemented Operations by Section

| Section | Count | Operations | Syllabus Module |
| :--- | :---: | :--- | :---: |
| **Image Basics** | 7 | `Resize` (Nearest / Bilinear / Bicubic / Area), `Crop (ROI)` (drag-rect), `Rotate` (expand canvas), `Flip` (H/V/Both), `Affine shear`, `Spatial sampling`, `Intensity quantization` | Module 1 |
| **Colour &amp; Intensity** | 12 | `Grayscale`, `Colour space` (HSV / HLS / Lab / YCrCb / CMY), `Show one channel`, `Turn a channel off`, `Brightness / contrast` ($\alpha f + \beta$), `Negative`, `Log transform`, `Gamma (power-law)`, `Contrast stretching`, `Intensity-level slicing`, `Bit-plane slicing`, `Pseudo-colour` | Module 2 |
| **Histogram** | 2 | `Histogram equalization`, `CLAHE` (plus live Matplotlib histogram panel) | Modules 2–3 |
| **Noise &amp; Filtering** | 8 | `Add Gaussian noise`, `Add salt &amp; pepper noise`, `Add speckle noise`, `Average (mean) filter`, `Gaussian filter`, `Median filter`, `Bilateral filter`, `Sharpen` (Laplacian / Unsharp mask) — *displays PSNR vs original* | Module 3 |
| **Frequency Domain** | 2 | `Fourier spectrum`, `Frequency filter` (Ideal / Butterworth / Gaussian × Low-pass / High-pass) | Module 3 |
| **Edges &amp; Features** | 10 | `Sobel`, `Prewitt`, `Laplacian of Gaussian`, `Canny`, `Harris corners`, `Shi-Tomasi corners`, `SIFT / ORB keypoints`, `Feature matching`, `Hough lines`, `GLCM texture` | Modules 3 &amp; 5 |
| **Segmentation** | 9 | `Global threshold`, `Otsu threshold`, `Adaptive threshold` (Mean / Gaussian), `HSV colour mask`, `K-means clustering`, `Region growing` (click-to-seed), `Region splitting (quadtree)`, `Edge-based segmentation`, `Watershed (separate objects)` | Module 4 |
| **Morphology** | 1 | `Morphological operation` (Erosion / Dilation / Opening / Closing / Gradient / Top-hat / Black-hat × Rect / Ellipse / Cross) | Modules 2 / 6 |
| **Object Detection** | 1 | `Contours &amp; object count` (Thresholding, area filtering, outlines / boxes / count readout) | Module 5 |

### 13 One-Click Lab Workflows (`apps/image_studio/workflows.py`)

| # | Workflow Pipeline | Course Source |
| :---: | :--- | :--- |
| 1 | `Resize 50% -> rotate 90° CW -> flip vertical` | Lab test, Q1(c) |
| 2 | `Grayscale -> salt & pepper 2% -> 5x5 median` | Lab test, Q1(d) |
| 3 | `Grayscale -> Canny (50, 150)` | Lab test, Q2(b) |
| 4 | `Grayscale -> histogram equalization` | Assignment 5, Q1 |
| 5 | `Grayscale -> Otsu threshold` | Assignment 5, Q2 |
| 6 | `Grayscale -> adaptive Gaussian threshold (11, 2)` | Assignment 5, Q2 / Q7 |
| 7 | `Grayscale -> CLAHE (2.0, 8x8) -> gamma` ($\gamma = 0.67$) | Assignment 6, Q1 |
| 8 | `Gaussian noise (σ 25) -> 5x5 mean filter` | Assignment 6, Q2 |
| 9 | `Gaussian noise (σ 25) -> Gaussian low-pass (D0 40)` | Assignment 6, Q4 |
| 10 | `Gaussian noise (σ 25) -> bilateral (9, 75, 75)` | Evaluation, Q1 (PSNR) |
| 11 | `K-means colour segmentation (K = 4)` | Evaluation, Q2 |
| 12 | `Grayscale -> Gaussian blur -> Canny edges` | Edge-detection pipeline |
| 13 | `Threshold 127 -> contours -> count objects` | Assignment 6, last question |

</details>

<details>
<summary><strong>📷 Click to expand Vision Lab Live Modes (7 Real-Time OpenCV Pipelines)</strong></summary>

| Mode Key | Title | Pipeline &amp; Controls |
| :--- | :--- | :--- |
| `original` | **Camera** | Raw mirrored webcam feed (image acquisition) |
| `grayscale` | **Grayscale** | Live `BGR → GRAY` conversion |
| `canny` | **Canny edges** | 5×5 Gaussian blur + Canny (`low`, `high` sliders) |
| `contours` | **Count objects** | Otsu thresholding + external contour bounding boxes (`min_area`, `dark_objects`) |
| `color` | **Colour tracking** | HSV mask with wrap-around red hue support, morph open, dimmed background &amp; moment centroid (`hue`, `hue_range`, `min_saturation`, `min_value`) |
| `motion` | **Motion detection** | Frame differencing `\|frame - previous\|`, Gaussian blur, threshold &amp; dilation (`threshold`, `min_area`) |
| `corners` | **Live corners** | Real-time Shi-Tomasi `goodFeaturesToTrack` (`max_corners`, `quality`) |

</details>

---

## 🏗️ System Architecture

VisionDesk enforces a strict separation between **pure CV / simulation logic** (no Qt imports—100% unit-testable headless), **background worker threads**, and the **PySide6 desktop shell**.

```mermaid
flowchart LR
    CAM["📷 Webcam<br/>30 FPS"] --> GE["core/gesture_engine.py<br/>QThread"]
    GE --> HT["vision/hand_tracker.py<br/>MediaPipe 21 Landmarks"]
    HT --> GR["vision/gesture_recognizer.py<br/>point · pinch · fist · palm · swipe · two_fingers"]
    GR -->|Qt Signals| SHELL["ui/desktop.py<br/>DesktopWindow Shell"]

    subgraph Conditioning ["Pure-Python Signal Conditioning"]
        PF["PointerFilter<br/>1€ Adaptive Filter"]
        HTR["HoverTracker<br/>10px Pad + 0.35s Grace"]
        PT["PinchTrigger<br/>Edge + Cooldown"]
    end

    SHELL --> Conditioning
    Conditioning --> OVERLAY["ui/cursor_overlay.py<br/>Fingertip Pointer"]
    Conditioning --> STACK["QStackedWidget<br/>Lazy-Loaded & Reused Apps"]

    STACK --> IS["🖼️ Image Studio<br/>Worker Thread + 52 Ops"]
    STACK --> VL["📷 Vision Lab<br/>Live OpenCV Modes"]
    STACK --> SS["🕹️ Space Shooter<br/>OpenCV BGR888 + AxisSmoother"]
    STACK --> WB["📝 Whiteboard<br/>Canvas + Toolbar Guard"]
    STACK --> FL["📁 Files & Settings<br/>Media Library + Wallpaper DL"]
```

<details>
<summary><strong>🗂️ Click to expand Full Repository Map</strong></summary>

```text
VisionDesk/
├── main.py                              # Entry point: loads fonts, registers 5 apps, opens DesktopWindow
├── requirements.txt                     # PySide6, OpenCV, MediaPipe, NumPy, Matplotlib
├── images/                              # User photos, snapshots, assignment PDFs & desktop.png
├── docs/                                # Theory/Lab syllabi & VisionDesk Project Synopsis PDF
├── assets/                              # Pixel app icons, wallpapers (desktopBg*.png) & Space Shooter sprites
│
├── core/                                # Non-visual OS infrastructure
│   ├── app_manager.py                   # Lazy-instantiated app registry (key, title, icon, cls)
│   ├── gesture_engine.py                # Background webcam + MediaPipe QThread emitter
│   ├── media_library.py                 # Photo & PDF discovery, safe Unicode/Windows image I/O
│   └── wallpaper_manager.py             # Preset, local file, Google Images & Google Drive wallpaper resolver
│
├── vision/                              # Pure CV hand tracking (zero Qt dependencies)
│   ├── hand_tracker.py                  # MediaPipe HandLandmarker wrapper
│   ├── gesture_recognizer.py            # Stateful 21-landmark -> semantic gesture + cursor classifier
│   └── hand_landmarker.task             # MediaPipe hand landmarker model asset
│
├── ui/                                  # Desktop shell & visual chrome
│   ├── desktop.py                       # ShellSurface, DesktopScreen tiles, transitions & gesture router
│   ├── taskbar.py                       # Floating frosted pill: Home logo, app shortcuts, Vision pill, Clock/Calendar
│   ├── cursor_overlay.py                # Mouse-transparent fingertip cursor overlay
│   ├── pointer.py                       # Pure-Python OneEuroFilter, HoverTracker, PinchTrigger
│   ├── settings_dialog.py               # Gesture-compatible wallpaper & system settings dialog
│   ├── theme.py                         # Scoped shell tokens, icon/cursor loaders, PressStart2P font loader
│   └── fonts/PressStart2P.ttf           # Bundled retro pixel font
│
├── apps/                                # Native desktop applications
│   ├── base_app.py                      # BaseApp interface with optional on_gesture(gesture, pos)
│   ├── gesture_click.py                 # Pinch -> synthetic Qt widget click / hit-test helper
│   ├── files_app.py                     # Thumbnail photo browser + PDF document launcher
│   ├── whiteboard_app.py                # Gesture-controlled drawing app + toolbar protection
│   ├── whiteboard_canvas.py             # Pen/shape/eraser stroke engine + undo/redo stack
│   ├── image_studio/                    # 52-op editor (operations, catalog, workflows, session, worker, figures, widgets)
│   ├── vision_lab/                      # Real-time webcam lab (live_modes, camera thread, vision_lab_app)
│   └── space_shooter/                   # OpenCV-rendered arcade game (engine, renderer, sprites, hand_control, high_score)
│
└── tests/                               # Standalone test runner + 7 test suites (no pytest required)
    └── run_all.py
```

</details>

---

## 🎓 Course Syllabus &amp; Assignment Mapping

Built for **Fundamentals of Image Processing and Computer Vision** (`26B12CS316` Theory / `26B16CS316` Lab).

| Course Evaluation / Lab | Implemented Features | Where to Find It |
| :--- | :--- | :--- |
| **Lab Test Q1 (a–d)** | 500×350 ROI crop, channel off, gray/HSV, 50% resize → 90° rotate → flip, threshold 127, salt &amp; pepper + 5×5 median | Image Studio tools + Workflows 1 &amp; 2 |
| **Lab Test Q2** | Grayscale histogram, Canny `(50, 150)` vs `(100, 200)` | Histogram panel, Canny + Workflow 3 |
| **Assignment 5** | Equalization, global/Otsu/adaptive thresholds, Sobel/Prewitt/Canny, average/Gaussian/median, Harris/Shi-Tomasi | Matching tools + Workflows 4–6 |
| **Assignment 6** | CLAHE + gamma, 3 noise models × mean filters, LoG vs Canny, Ideal/Butterworth/Gaussian LPF/HPF, affine/rotation/scale, SIFT/ORB, GLCM, contour counting | Matching tools + Workflows 7–9 &amp; 13 |
| **Evaluation** | Gaussian noise → Gaussian/median/bilateral with **PSNR** comparison; K-means ($K = 2 \dots 5$) | Noise + filters (live PSNR), K-means + Workflows 10–11 |

> **Scope &amp; Classical-CV Philosophy:** Deep-learning architectures mentioned in the theory syllabus (U-Net, FCN, Mask R-CNN, SAM, Faster R-CNN, YOLO, Vision Transformers) are deliberately omitted so the repository stays lightweight with zero PyTorch / multi-hundred-MB weight dependencies and nothing mocked. Classical segmentation &amp; detection counterparts (Thresholding, K-Means, Region Growing, Quadtree Splitting, Watershed, Contours) are implemented natively in OpenCV &amp; NumPy. *(Note: Quadtree region splitting is implemented; the merge pass of split-and-merge is omitted.)*

---

## 🚀 Quick Start

**Requirements:** Python **3.10+** on Windows, macOS, or Linux *(webcam optional—mouse &amp; keyboard always work).*

```bash
# 1. Clone the repository
git clone https://github.com/jelly13bean/opencvDesktop.git
cd opencvDesktop

# 2. Create & activate a virtual environment
python -m venv .venv
.venv\Scripts\activate            # Windows (PowerShell / CMD)
# source .venv/bin/activate       # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch VisionDesk
python main.py
```

### Operational Notes
- **First-Run Hand Model:** `vision/hand_landmarker.task` is loaded directly from disk. If missing, MediaPipe downloads it once on first activation of Vision Mode.
- **Single Camera Ownership:** Windows/macOS webcams serve one consumer at a time—toggle **Vision Mode OFF** in the taskbar before starting the live camera inside **Vision Lab** (the app will remind you automatically).
- **macOS Camera Permission:** `main.py` sets `OPENCV_AVFOUNDATION_SKIP_AUTH=1` prior to importing `cv2` so macOS delegates camera permission cleanly to the OS prompt.

---

## 🧪 Test Suite

Run the entire suite (pure Python + Qt offscreen integration—no `pytest` required):

```bash
python tests/run_all.py
```

| Test File | Cases | Coverage |
| :--- | :---: | :--- |
| `tests/test_space_shooter.py` | 76 | Pure game engine physics, collisions, power-ups, streaks, `AxisSmoother`, `GestureLatch` |
| `tests/test_image_operations.py` | 31 | All OpenCV/NumPy image ops vs properties/references, undo/redo `EditSession`, workflows, I/O |
| `tests/test_desktop_shell.py` | 22 | `OneEuroFilter`, `HoverTracker` grace window, `PinchTrigger` edge/cooldown, gesture routing |
| `tests/test_image_studio_ui.py` | 16 | Live editor offscreen UI: tool tree, odd kernels, crop drag, seed click, histogram, PSNR, 6000×4500 scaling |
| `tests/test_apps_integration.py` | 9 | App launch/reuse/switching, Files photo/PDF isolation, Files → Image Studio handoff, Vision Lab modes |
| `tests/test_gesture_recognition.py` | 9 | 21-landmark classification (`point`, `pinch`, `fist`, `open_palm`, `two_fingers`, swipes) |
| `tests/test_wallpaper_settings.py` | 7 | URL extraction (Google Images / Drive / direct), presets, disk persistence, gesture-enabled Settings UI |

> **Note:** Live hardware camera feeds (real-world lighting &amp; webcam hand tracking) should be verified manually in Vision Mode and Vision Lab; automated tests drive synthetic frames and landmark coordinates.

---

<div align="center">
  <sub>Crafted with OpenCV, MediaPipe, NumPy, Matplotlib &amp; PySide6 · <a href="https://github.com/jelly13bean/opencvDesktop">jelly13bean/opencvDesktop</a></sub>
</div>
