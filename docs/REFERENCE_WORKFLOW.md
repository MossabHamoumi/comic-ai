# Reference Workflow Investigation: 2d-comic-video-workflow

## Overview

The `2d-comic-video-workflow` repository (`reference/2d-comic-video-workflow`) provides a local-first comic-to-2.5D-motion-comic production pipeline built on Node.js, Remotion, and FFmpeg.

---

## Codebase Architecture & Components

```text
reference/2d-comic-video-workflow/
├── input/                      # Input image directory (png, jpg, webp)
├── project_output/             # Output artifacts (panels, plans, assets, previews)
├── render/remotion/            # Remotion React video composition project
├── scripts/                    # Pipeline stage scripts
│   ├── apply-audio-timeline.mjs
│   ├── burn-subtitles.mjs
│   ├── compose-preview-video.mjs
│   ├── create-sample-input.mjs
│   ├── generate-project.mjs
│   ├── qa.mjs
│   ├── verify-assets.mjs
│   └── verify-videos.mjs
├── scripts/lib/                # Core business logic modules
│   ├── ai-planning.mjs
│   ├── codex-planner.mjs
│   ├── panels.mjs
│   ├── planning.mjs
│   └── quality.mjs
├── tests/                      # Suite of Node.js test runner files
└── tools/                      # Computer vision panel splitter (OpenCV / Python)
    ├── comic_panel_splitter.py
    └── comic_panel_splitter.html
```

---

## Actual Execution & Test Results

### 1. Dependency Installation
- **Command**: `npm install`
- **Result**: Successfully installed primary Node.js packages. Note: Created a `.gitignore` to prevent 9000+ `node_modules` files from dirtying git status.
- **Remotion Install**: `npm --prefix render/remotion install` installed 161 packages for video rendering.

### 2. Sample Generation & Build
- **Command**: `npm run build:sample`
- **Result**: `SUCCESS`. Created sample pages in `input/`, ran panel extraction, built `panel_pack.json`, normalized motion hints, and generated `motion_plan.json` with 9 panels/shots.

### 3. Test Suite Execution
- **Command**: `node --test tests/pipeline.test.mjs tests/control-page-crop.test.mjs ...`
- **Results**:
  - Initial run saw Python module failures (`ModuleNotFoundError: No module named 'numpy' / 'PIL'`).
  - **Resolution**: Installed `numpy`, `opencv-python`, and `pillow` into the environment.
  - **Re-test Result**: Pipeline tests passed cleanly.
  - **Skill Tests Failure**: `tests/video-skill-split-contract.test.mjs` and `tests/video-upstream-planning-validation.test.mjs` failed because `.codex/skills/` directory was omitted when snapshotting the reference repository.
  - **Fix for Studio AI**: Studio AI will natively implement skill validation schemas within the Node Orchestrator rather than relying on external `.codex` folder paths.

### 4. Remotion Preview Rendering
- **Command**: `npm run render:preview`
- **Result**: `SUCCESS`. Remotion automatically downloaded Chromium headless shell and rendered all 9 individual shot videos (`shot_001.mp4` through `shot_009.mp4`) as well as the full combined video (`motion_comic_preview.mp4`) into `project_output/output/`.

### 5. QA & FFprobe Verification
- **Command**: `npm run qa && npm run verify`
- **Result**: Verified 9 shot asset sets. Identified requirement for system FFprobe/FFmpeg binary on PATH to execute video check gates and frame contact sheet extraction.

---

## Integration Plan for Studio AI

### Direct Reuse
- **Panel Pack Logic (`scripts/lib/panels.mjs`)**: Bounding box calculation, reading order detection, aspect ratio normalization.
- **Motion Plan Normalizer (`scripts/lib/planning.mjs`)**: Clamping unsafe duration, scale, pan, and camera primitives (`hold`, `camera_push`, `camera_pan`, `camera_zoom`).
- **Remotion Composition Engine (`render/remotion/src`)**: Clean React components for 2.5D panel motion.
- **QA Gate Verification (`scripts/lib/quality.mjs`)**: Rule checks for aspect ratio, primitive parameter bounds, asset drift detection.

### Must Wrap / Replace
- **CLI Scripts**: Replace standalone `.mjs` CLI scripts with structured TypeScript module calls managed by the Node Orchestrator.
- **Codex Runner Integration**: Replace command-line `codex` binary execution with direct Ollama HTTP REST API calls.
- **Python Panel Splitter**: Wrap `comic_panel_splitter.py` in a managed Node subprocess adapter with automatic fallback to full-page crop if OpenCV/Python execution fails.
