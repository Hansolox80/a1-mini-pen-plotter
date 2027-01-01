<div align="center">

# A1 Mini Pen Plotter

**Dedicated SVG-to-G-code Preparation Studio for the Bambu Lab A1 Mini**

[![Release v3.11.3](https://img.shields.io/badge/release-v3.11.3-blue.svg?logo=github&logoColor=white)](https://github.com/Hansolox80/a1-mini-pen-plotter/releases/tag/v3.11.3)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%20%7C%203.13%20%7C%203.15-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/GUI-PySide6%20Qt6-brightgreen.svg?logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Platform Multi](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6.svg?logo=linux&logoColor=white)](https://github.com/Hansolox80/a1-mini-pen-plotter/releases)
[![Tests Passing](https://img.shields.io/badge/tests-65%20passed-22c55e.svg?logo=pytest&logoColor=white)](tests/)
[![License MIT](https://img.shields.io/badge/license-MIT-purple.svg)](LICENSE)
[![Machine Bambu Lab A1 Mini](https://img.shields.io/badge/hardware-Bambu%20Lab%20A1%20Mini%20(180%C3%97180mm)-green.svg)](https://bambulab.com/en/a1-mini)

*A full-featured, native desktop application engineered specifically for converting vector artwork into precise, physically validated plotting trajectories without risking nozzle crashes, bed collisions, or firmware errors.*

<br/>

![A1 Mini Pen Plotter Main Workspace](docs/screenshots/main_workspace.png)

</div>

---

## What's New in Release v3.11.3

- **11 New Themes + Recommended Theme Selector**:
  - Added 8 Dark themes (`Emerald Matrix` *(Recommended)*, `Arctic Blue`, `Industrial Amber`, `Crimson Night`, `Deep Ocean`, `Phosphor CRT`, `Midnight Purple`, `Slate Steel`) and 3 Light themes (`Warm Paper`, `Platinum`, `Solarized Light`) alongside `Graphite Dark` and `Slate Engineering`.
  - Includes `All` / `Dark` / `Light` category filtering and live palette swatch previews in **Settings → Appearance & Defaults**.
- **Smooth Dark / Light Mode Toggle Switch**:
  - Added an animated pill toggle switch (`ThemeModeSwitch`) in the top toolbar to smoothly switch between your last-used Dark and Light themes without recomputing toolpaths.
- **Cross-Platform Custom Window Chrome**:
  - Added 8 selectable window chrome designs (`Minimal Flat` *(Recommended)*, `Modern Pill Close`, `Capsule Control Tiles`, `macOS Traffic Lights`, `CAD Unified Studio`, `Accent Edge Strip`, `Soft Circular Floating`, and `System Native OS Frame`) with live preview in Settings and full drag, double-click maximize/restore, and 8-edge resize support.
- **Windows 11 Light App Mode Menu & Bleed-Through Fix (#1)**:
  - Added explicit `QMenuBar` / `QMenu` styling and full `QPalette` + `QScrollArea` / `QScrollBar` / `QTabWidget` / `QSplitter` theming so menus and panels consistently follow the application's selected theme. Special thanks to [@Wonderer643](https://github.com/Wonderer643).
- **Comprehensive Quality Assurance**:
  - Expanded test suite to **65 passing tests** covering themes, palette generation, window chrome switching, geometry, boundaries, concurrency, and UI stress.

---

## Table of Contents

- [About the Project](#about-the-project)
- [Rigorous Mechanical Safety Warnings](#rigorous-mechanical-safety-warnings)
- [Key Features](#key-features)
  - [1. Precision Vector Import & Geometry Engine](#1-precision-vector-import--geometry-engine)
  - [2. Interactive 180 × 180 mm A1 Mini Build Plate](#2-interactive-180--180-mm-a1-mini-build-plate)
  - [3. Shape Hatching & Contour Fills](#3-shape-hatching--contour-fills)
  - [4. Toolpath Optimization (Nearest-Neighbor & 2-Opt)](#4-toolpath-optimization-nearest-neighbor--2-opt)
  - [5. Independent G-Code Generator & Bambu Workflows](#5-independent-g-code-generator--bambu-workflows)
  - [6. Live Toolpath Simulator & Inspector](#6-live-toolpath-simulator--inspector)
  - [7. Mandatory Multi-Tier Safety Validation](#7-mandatory-multi-tier-safety-validation)
- [Screenshots](#screenshots)
- [Installation](#installation)
  - [Option A: Standalone Windows Binary (Recommended)](#option-a-standalone-windows-binary-recommended)
  - [Option B: Running from Source (Python 3.12+)](#option-b-running-from-source-python-312)
- [Step-by-Step Pen Calibration Guide](#step-by-step-pen-calibration-guide)
- [Bambu Lab A1 Mini Compatibility Matrix](#bambu-lab-a1-mini-compatibility-matrix)
- [Building Standalone Executables](#building-standalone-executables)
- [Running Automated Tests](#running-automated-tests)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License & Credits](#license--credits)

---

## About the Project

Standard 3D slicers are designed to melt plastic in 3D space with continuous extrusion, retractions, and rapid accelerations. When turning a 3D printer into a pen plotter, standard slicing logic fails:
- Slicers heat the hotend and bed, risking scorching paper or burning ink.
- Automatic bed leveling and vibration tests shake the toolhead violently, loosening pen brackets.
- Standard start macros run the toolhead across nozzle wipers, snapping pen nibs.

**A1 Mini Pen Plotter** replaces standard slicing with a dedicated, ground-up conversion and validation engine built exclusively for 2D mechanical plotting on the **Bambu Lab A1 Mini**:
- Pure cold-plotting G-code (`M104 S0`, `M140 S0`).
- Nozzle wipe and accelerometer resonance calibration macros are completely omitted.
- Seamless dual execution workflows: **Direct MicroSD Card execution** (`.gcode`) and **Bambu Studio package** (`.gcode.3mf`).
- Strict software boundary and Z-height safety validation before allowing file export.

---

## Rigorous Mechanical Safety Warnings

> [!CAUTION]
> **READ CAREFULLY BEFORE ATTACHING A PHYSICAL PEN TO YOUR BAMBU LAB A1 MINI**

1. **NEVER ASSUME Z = 0 IS PAPER CONTACT**:
   In 3D printing, $Z = 0$ corresponds to the nozzle tip touching the print bed. Pen holder brackets clamp pens such that the pen tip extends **below** the nozzle by $4\text{ to }10\text{ mm}$. If your printer moves to $Z = 0$, the pen will crash violently into the build plate, bending the nib or damaging the toolhead carriage. Always find your actual contact height ($Z_{\text{draw}} \approx 1.0\text{–}15.0\text{ mm}$ depending on your bracket) using the built-in [Pen Calibration Wizard](#step-by-step-pen-calibration-guide).
2. **HOMING PROCEDURE WITH A PEN MOUNTED**:
   Sensorless homing touches the plate or soft stops. **Always home the printer from the touchscreen (`Control → Home`) BEFORE inserting the pen low into the clamp**. Never home axes while the pen is locked in a lowered position.
3. **USE A SPRING-LOADED PEN HOLDER**:
   A rigid pen mount offers zero vertical compliance. Slight variations in paper thickness, tape folds, or bed mesh will either cause lines to skip or crush the pen nib. Using a spring-loaded adapter (readily available on MakerWorld/Printables) absorbs tolerances safely.
4. **ALWAYS PERFORM AN "AIR DRAW" TEST FIRST**:
   Before letting the pen touch paper, perform your initial dry run with the pen removed, clamped high ($5\text{ mm}$ above the paper), or using **Air Draw Mode** in the Export panel. Verify that all movements, Z lifts, and boundary clearances behave as expected.
5. **AVOID BINDER CLIPS OR RAISED OBSTRUCTIONS**:
   Secure your paper to the 180 × 180 mm textured PEI plate using low-profile blue painter's tape along the margins. Do not use bulky metal binder clips that could collide with the X-axis carriage, gantry, or rear purge wiper.

---

## Key Features

### 1. Precision Vector Import & Geometry Engine
- **Supported Vector Primitives**: `<path>`, `<rect>` (with rounded corners `rx`/`ry`), `<circle>`, `<ellipse>`, `<line>`, `<polyline>`, `<polygon>`, and `<text>`/`<tspan>`.
- **Curve Flattening**: Adaptive De Casteljau subdivision for cubic and quadratic Bézier curves and high-precision elliptical arc parameterization (W3C SVG 1.1 Appendix F.6).
- **Matrix Composition**: Full $3 \times 3$ affine transformation evaluation across nested groups (`<g>`) and `<use>` elements (`matrix`, `translate`, `scale`, `rotate`, `skewX`, `skewY`).
- **Unit Fidelity**: Correct interpretation of physical units (`mm`, `cm`, `in`, `pt`, `pc`) and standard CSS pixels (`96 DPI`), with `viewBox` mapping and aspect ratio preservation.
- **Diagnostics Reporting**: Unsupported non-vector tags (`<image>`, `<foreignObject>`, `<filter>`, `<mask>`, `<clipPath>`) are never silently ignored—every occurrence is flagged in the **Import Diagnostics** panel.

### 2. Interactive 180 × 180 mm A1 Mini Build Plate
- Top-down visual representation of the Bambu Lab A1 Mini PEI build plate (`180 × 180 mm`).
- **Precision Rulers & Grid**: Pinned top and left millimeter rulers with live cursor crosshair ticks. Dual grid system featuring a $1\text{ mm}$ fine grid (when zoomed), a $10\text{ mm}$ minor grid, and a $30\text{ mm}$ major grid.
- **Safety Margins**: Visualizes the configured usable area ($160 \times 160\text{ mm}$ default) with amber dashed borders and safety exclusion zones.
- **Interactive CAD Tools**:
  - **Select & Move (`V`)**: Drag drawings directly across the build plate with real-time coordinate updates and Undo/Redo (`Ctrl+Z` / `Ctrl+Y`).
  - **Interactive Corner Scaling**: 8-handle bounding box manipulation with aspect ratio lock/unlock and real-time dimension HUD.
  - **Pan (`H` or Middle/Right Drag)** and **Cursor-Centered Wheel Zoom**.
  - **Point-to-Point Measurement Tool (`M`)**: Inspect exact $\Delta X$, $\Delta Y$, distance $D$ (`mm`), and angle ($^\circ$).

### 3. Shape Hatching & Contour Fills
- **Draw Outlines Only**: Plots the perimeter contours of closed shapes.
- **Ignore Fills**: Discards fills while preserving explicit stroke paths.
- **Linear Hatching**: Fills closed polygons (including complex shapes with holes, letters, and imported artwork) with parallel lines. Features configurable line spacing (`mm`), angle ($^\circ$), and optional dual-angle cross-hatching. Scan direction alternates on each pass to eliminate unnecessary travel moves.
- **Concentric Contours**: Generates inward offset concentric rings using Shapely polygon buffering.

### 4. Toolpath Optimization (Nearest-Neighbor & 2-Opt)
Plotting unoptimized SVG paths wastes up to 70% of total job time on rapid travel moves in the air. A1 Mini Pen Plotter incorporates four optimization strategies:
- **Original SVG Order**: Preserves the authoring sequence.
- **Direction Optimization Only**: Reverses path directions where travel distance is reduced.
- **Nearest-Neighbor**: Greedily schedules the closest path start or end point.
- **Minimum Travel (Nearest-Neighbor + 2-Opt)**: Refines nearest-neighbor ordering with iterative 2-opt edge-exchange local search.
- **Endpoint Merging**: Automatically joins contiguous path segments within a configurable threshold to eliminate redundant pen lifts.

### 5. Independent G-Code Generator & Bambu Workflows
Outputs clean, structured, and commented G-code with three execution options:
1. **A1 Mini Direct MicroSD Execution (`.gcode`)**: Minimal cold start routine (`M104 S0`, `M140 S0`, `M106 S0`, `G28`, immediate lift to Safe Z). Copy directly to the root of the A1 Mini MicroSD card and launch from the touchscreen.
2. **Bambu Studio Package (`.gcode.3mf`)**: Open Packaging Conventions ZIP archive bundling `Metadata/plate_1.gcode`, `plate_1.gcode.md5`, `slice_info.config`, `model_settings.config`, `project_settings.config`, `3D/3dmodel.model`, and rendered PNG plate thumbnail. Double-click to open in Bambu Studio and print over Wi-Fi.
3. **Standard Generic Plotter (`.gcode`)**: Pure `G21`/`G90`/`G0`/`G1`/`G4` G-code for universal CNC and plotter firmware.

### 6. Live Toolpath Simulator & Inspector
- Real-time animated trajectory preview matching physical feed rates.
- Full transport controls: Play/Pause, Restart, Step Forward, Step Backward, speed slider ($0.25\times\text{ to }25\times$), and scrub bar.
- Progressive rendering showing completed paths, current move, and upcoming paths.
- Active toolhead indicator displaying instantaneous $(X, Y, Z)$ coordinates and **PEN UP / PEN DOWN** status.
- Real-time G-code line and command inspector.

### 7. Mandatory Multi-Tier Safety Validation
Before any execution-ready file can be exported, the mandatory validation engine checks:
- $X/Y$ coordinates against the physical $180 \times 180\text{ mm}$ build volume and safety margins.
- Z heights against safe bounds and verifies that $\text{Pen-Up Z} > \text{Drawing Z}$.
- Detects and flags negative coordinates ($< 0\text{ mm}$).
- Ensures travel and drawing feed rates do not exceed machine limits.
- Validates the pen transition state machine (no drawing with pen lifted; pen lifted at job end).
- Blocks forbidden commands (`M104 > 0`, `M109`, `M140 > 0`, `M190`, extrusion moves `G1 ... E...`, `G29`).
- **Critical errors strictly block export** and display the exact line number, coordinate, and command responsible.

---

## Screenshots

| Main Desktop Workspace | Live Simulator & Cross-Hatching |
| :---: | :---: |
| ![Main Workspace](docs/screenshots/main_workspace.png) | ![Simulation Active](docs/screenshots/simulation_active.png) |

| 6-Step Pen Calibration Wizard | Safety Validation & G-Code Inspector |
| :---: | :---: |
| ![Calibration Wizard](docs/screenshots/calibration_wizard.png) | ![Safety Inspector](docs/screenshots/safety_inspector.png) |

---

## Installation

### Option A: Standalone Binary Packages (Recommended)
No Python installation required. Download pre-compiled standalone packages directly from [GitHub Releases](https://github.com/Hansolox80/a1-mini-pen-plotter/releases/tag/v3.11.3):

#### 📦 Official Release Binaries & Verification

| Asset | Platform | Architecture | Description |
| :--- | :--- | :--- | :--- |
| **`A1-Mini-Pen-Plotter-v3.11.3-windows-x64.zip`** | Windows 10/11 | x64 | Portable Windows standalone (extract and run) |
| **`A1-Mini-Pen-Plotter-v3.11.3-linux-x64.tar.gz`** | Linux (Ubuntu/Debian/Fedora) | x64 | Standalone Linux binary distribution archive |
| **`A1-Mini-Pen-Plotter-v3.11.3-macos-arm64.dmg`** | macOS 12+ (Monterey, Sonoma, Sequoia) | Apple Silicon (M1/M2/M3/M4) | Drag-and-drop macOS disk image installer |
| **`A1-Mini-Pen-Plotter-v3.11.3-macos-arm64.zip`** | macOS 12+ (Monterey, Sonoma, Sequoia) | Apple Silicon (M1/M2/M3/M4) | Compressed `.app` application bundle |
| **`SHA256SUMS.txt`** | All | Multi | Official SHA-256 integrity checksums |

#### 🚀 Quick Launch by OS:

* **Windows (x64)**:
  1. Download `A1-Mini-Pen-Plotter-v3.11.3-windows-x64.zip` (verify checksum against `SHA256SUMS.txt` if desired).
  2. Extract the archive, open the extracted `A1 Mini Pen Plotter` folder, and double-click **`A1 Mini Pen Plotter.exe`**.
  3. *(Optional)* Run `scripts\install_windows.ps1` to create Desktop & Start Menu shortcuts.
* **Linux (x64)**:
  1. Download `A1-Mini-Pen-Plotter-v3.11.3-linux-x64.tar.gz`.
  2. Extract the archive: `tar -xzf A1-Mini-Pen-Plotter-v3.11.3-linux-x64.tar.gz`.
  3. Ensure executable permissions if needed (`chmod +x "./A1 Mini Pen Plotter/A1 Mini Pen Plotter"`) and run: `./A1\ Mini\ Pen\ Plotter/A1\ Mini\ Pen\ Plotter`.
* **macOS (Apple Silicon M1/M2/M3/M4)**:
  1. Download `A1-Mini-Pen-Plotter-v3.11.3-macos-arm64.dmg`.
  2. Open the disk image and drag **`A1 Mini Pen Plotter.app`** to your **Applications** folder.
  3. *(Alternative)* Download `A1-Mini-Pen-Plotter-v3.11.3-macos-arm64.zip`, extract, and launch.
  4. *First launch on unsigned builds:* Right-click `A1 Mini Pen Plotter.app` → **Open** (or allow via **System Settings → Privacy & Security**).

### Option B: Running from Source (Python 3.12+)

```bash
# 1. Clone the repository
git clone https://github.com/Hansolox80/a1-mini-pen-plotter.git
cd a1-mini-pen-plotter

# 2. Create and activate a virtual environment
# On Windows:
python -m venv .venv
.\.venv\Scripts\activate

# On Linux / macOS:
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Generate resources and seed default profiles
python scripts/generate_assets.py

# 5. Run the application
python app/main.py
```

---

## Step-by-Step Pen Calibration Guide

The application includes an interactive **6-Step Pen Calibration Wizard** accessible via the top toolbar button (**Pen Calibration**):

```
┌────────────────────────────────────────────────────────┐
│               PEN CALIBRATION WIZARD                   │
├────────────────────────────────────────────────────────┤
│ Step 1: Install Physical Pen Holder & Tape Paper       │
│ Step 2: Check Pen Tip Position & XY Offsets            │
│ Step 3: Find Correct Contact Height (Drawing Z)        │
│ Step 4: Configure Safe Lifted Height (Pen-Up Z)         │
│ Step 5: Test Short Drawing Movement (20mm Test Pattern)│
│ Step 6: Save Calibrated Profile ([Calibrated] Flag)    │
└────────────────────────────────────────────────────────┘
```

1. **Step 1 — Mount & Clearances**:
   Unload filament, ensure nozzle and bed are at $0^\circ\text{C}$, attach the bracket, tape paper flat, and home the printer (`Control → Home`) on the printer screen.
2. **Step 2 — Pen Tip Protrusion**:
   Raise $Z$ to $35\text{ mm}$. Clamp the pen so its tip extends $4\text{ to }8\text{ mm}$ below the nozzle tip. Measure any $X/Y$ offset between nozzle center and pen center.
3. **Step 3 — Measure Contact Height ($Z_{\text{draw}}$)**:
   Jog the toolhead to center $(X=90, Y=90)$. Lower $Z$ in $1.0\text{ mm}$ then $0.1\text{ mm}$ increments while gently moving a piece of paper. The instant the pen tip makes contact (or lightly compresses a spring mount by $0.5\text{ mm}$), note the screen's Z value (typically $1.0\text{–}15.0\text{ mm}$) and enter it as **Drawing Z**.
4. **Step 4 — Configure Safe Lifted Height ($Z_{\text{up}}$)**:
   Set the **Lift Height ($\Delta Z$)** ($3.0\text{ to }5.0\text{ mm}$). The resulting **Pen-Up Z** ($Z_{\text{draw}} + \Delta Z$) ensures rapid moves clear tape edges and surface ripples.
5. **Step 5 — Test Movement**:
   Export the generated $20 \times 20\text{ mm}$ calibration test square G-code and run it to verify line quality and safe pen lifts.
6. **Step 6 — Save Profile**:
   Save the profile. It will be marked as **`[Calibrated]`** in the UI, enabling clean safety verification.

---

## Bambu Lab A1 Mini Compatibility Matrix

| Workflow Mode | Output Extension | How to Run on Bambu Lab A1 Mini |
| :--- | :--- | :--- |
| **A1 Mini Direct MicroSD** | `.gcode` | Copy `.gcode` to the **root directory** of the MicroSD card. Insert into the A1 Mini, select **Print Files → MicroSD**, select your file, and press **Print**. |
| **Bambu Studio Container** | `.gcode.3mf` | Open the `.gcode.3mf` file in Bambu Studio (`File → Open`). Inspect toolpath preview and estimated time, then click **Print Plate** to send over Wi-Fi. |
| **Standard Generic Plotter** | `.gcode` | Universal plotter G-code (`G21`/`G90`/`G0`/`G1`/`G4`) for non-Bambu machines or custom controllers. |

---

## Building Standalone Executables

The project includes automated build scripts that verify dependencies, run the automated test suite, and package standalone distributions using PyInstaller:

### Building for Windows, Linux, and macOS

* **Windows**: Run `build_windows.bat` (bundles `dist\A1 Mini Pen Plotter\A1 Mini Pen Plotter.exe`).
* **Linux**: Run `chmod +x build_linux.sh && ./build_linux.sh` (bundles standalone binary and `.tar.gz` archive).
* **macOS**: Run `chmod +x build_macos.sh && ./build_macos.sh` (bundles `.app` bundle, `.zip`, and `.dmg`).

### Packaging a GitHub Release Archive (Windows)
To generate a release `.zip` with SHA-256 and MD5 checksums ready for GitHub Releases:
```powershell
powershell -ExecutionPolicy Bypass -File scripts\package_release.ps1
```
Output: `dist\A1-Mini-Pen-Plotter-v3.11.3-windows-x64.zip`.

---

## Running Automated Tests

A comprehensive test suite of **65 automated software tests** across 7 test modules (unit, geometry, fuzzing, concurrency, stress, themes/window chrome, and headless UI integration) is provided in [`tests/`](tests/):

```bash
# Windows / macOS
pytest -v

# Linux headless environments
QT_QPA_PLATFORM=offscreen pytest -v
```

> [!NOTE]
> **Automated Software Tests vs. Physical Printer Testing:** The `pytest` suite and GitHub Actions CI matrix (`windows-latest`, `ubuntu-latest`, `macos-latest`) validate SVG parsing, geometry, G-code generation, safety validation rules, and headless UI behavior in software. They do **not** execute G-code on a physical Bambu Lab A1 Mini. Always run the [6-Step Pen Calibration Wizard](#step-by-step-pen-calibration-guide) and perform an **Air Draw** dry run before plotting on real hardware.

Full technical report and QA findings are available in [`BUG_HUNT_LOG.md`](BUG_HUNT_LOG.md).

### Verified Test Cases:
- **Square Dimensions**: Physical $20 \times 20\text{ mm}$ square toolpath within $0.001\text{ mm}$ tolerance.
- **Circle Dimensions**: $20\text{ mm}$ diameter circle bounding box and circumference ($20\pi\text{ mm}$).
- **Diagonal Vectors**: Line length calculation $\sqrt{\Delta X^2 + \Delta Y^2}$.
- **Curve Flattening**: Adaptive cubic Bézier, quadratic Bézier, and elliptical arcs.
- **Infill & Contours**: Geometric containment of hatching and concentric contours inside closed shapes and complex multi-polygons.
- **Optimization Benchmark**: Nearest-Neighbor and 2-Opt travel distance reduction.
- **ViewBox Scaling**: Physical scaling from unitless viewBox user units.
- **Nested Transforms**: Matrix composition across nested `<g>` elements.
- **Negative Coordinates**: Immediate detection and critical safety blocking.
- **Oversized Documents**: Documents exceeding $180 \times 180\text{ mm}$ rejected by safety validator.
- **Imperial Units**: $1\text{ in} \times 1\text{ in}$ square accurately converted to $25.40 \times 25.40\text{ mm}$.
- **Themes & Window Chrome**: All 13 themes, `QPalette` generation, Dark/Light toolbar switch, and 8 cross-platform window chrome modes.
- **UI Integration**: MainWindow, Canvas, Simulator, Undo/Redo stack, Interactive Corner Resize Tool, and Dialog logic.

---

## Troubleshooting

- **Export blocked with "Pen is not physically calibrated"**: By design, default pen profiles have `is_calibrated = false` to prevent bed crashes. Complete **Pen Calibration** (6-Step Wizard) or enable **Air Draw Mode** in the Export tab for dry-run testing.
- **Windows SmartScreen prompt on first launch**: Unsigned standalone binaries may trigger a SmartScreen warning. Click **More info → Run anyway** after verifying the archive hash against `SHA256SUMS.txt`.
- **Linux missing Qt/XCB or OpenGL libraries**: If the standalone binary or `pytest` fails to load the Qt platform plugin, install standard Qt6 X11/OpenGL runtime libraries (e.g., on Ubuntu/Debian: `libgl1 libegl1 libxkbcommon-x11-0 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-randr0 libxcb-render-util0 libxcb-shape0 libxcb-xfixes0 libxcb-xinerama0`). For headless execution, set `QT_QPA_PLATFORM=offscreen`.
- **macOS Gatekeeper warning ("cannot be opened because the developer cannot be verified")**: Right-click `A1 Mini Pen Plotter.app` and select **Open**, or allow it under **System Settings → Privacy & Security**.
- **Logs & Settings location**: Application logs and user preferences (`settings.json`) are stored in `%USERPROFILE%\.a1_mini_pen_plotter\` on Windows and `~/.a1_mini_pen_plotter/` on Linux/macOS.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on code style, safety guidelines, and the Pull Request submission process.

---

## License & Credits

- **License**: Released under the permissive [MIT License](LICENSE). Copyright &copy; 2026 A1 Mini Pen Plotter Engineering.
- **Core Dependencies**: [PySide6 (Qt for Python)](https://doc.qt.io/qtforpython-6/), [Shapely](https://shapely.readthedocs.io/), [svgpathtools](https://github.com/mathandy/svgpathtools), [NumPy](https://numpy.org/), [Pillow](https://python-pillow.org/), [PyInstaller](https://pyinstaller.org/).
- **Hardware Inspiration**: Bambu Lab A1 Mini & the 3D printing open-source pen-plotting community.
