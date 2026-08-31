# Architecture Investigation: Studio AI

## Executive Summary

Studio AI is designed as a local-first, CPU-first, AI-assisted storytelling production studio for desktop environments (specifically targeting Windows 11 on AMD Ryzen APUs). The core goal is high-reliability production of motion-comic and story videos from diverse graphic sources (comics, manga, manhwa, webtoons, user scripts).

This document evaluates candidate desktop technologies, system resources, and technical constraints to establish an optimal, robust multi-language hybrid architecture.

---

## Target Hardware Profile

- **Operating System**: Windows 11 (64-bit)
- **CPU**: AMD Ryzen 5 PRO 5650U (6 Cores / 12 Threads, Base 2.3GHz, Boost up to 4.2GHz)
- **GPU**: AMD Radeon Vega 7 Integrated Graphics (No dedicated VRAM, shared system memory)
- **CUDA**: **NOT AVAILABLE**
- **RAM**: 16 GB DDR4
- **Display**: 1920×1080
- **AI Infrastructure**: Local Ollama instance serving `qwen3.5:9b` via CPU inference

### Architectural Constraints Derived from Hardware
1. **CPU-First Execution**: Hardware lacks NVIDIA CUDA acceleration. All neural inference (LLM, vision analysis, TTS, Whisper forced-alignment) and video encoding (FFmpeg/Remotion) run on x86_64 CPU threads.
2. **Strict RAM Budget**: 16 GB total system memory must be shared between Windows 11 OS (~4-5 GB), Electron UI (~300-500 MB), Node.js Runtime (~200 MB), Ollama `qwen3.5:9b` (~5.5-6.5 GB in Q4 quantization), and transient rendering/image workers. Running multiple heavy models simultaneously will trigger swap file thrashing or Out-Of-Memory (OOM) crashes.
3. **Thermal & Sustained Load Management**: Sustained 100% CPU multi-core utilization across all 12 threads causes thermal throttling on laptop APUs. Subsystem workloads must be queued sequentially rather than multiplexed.

---

## Desktop Technology Stack Evaluation

### Option A: Electron + React + TypeScript + Node.js Process Management (RECOMMENDED)
- **Pros**:
  - Direct alignment with reference video engine (`2d-comic-video-workflow`), which is entirely Node.js, React, and Remotion.
  - Native support for Remotion preview compositions and React-based timeline UI controls.
  - Ecosystem richness for IPC, local SQLite (`better-sqlite3`), and process supervision.
  - Superior cross-platform UI flexibility for complex media timeline editing, drag-and-drop storyboards, and multi-panel review.
- **Cons**:
  - Higher idle memory consumption (~300-400 MB) compared to lightweight native frameworks.
- **Verdict**: **CHOSEN PRIMARY STACK**. The ability to render Remotion components natively in the browser process without complex multi-language WebView bridges outweighs the ~300 MB Electron memory overhead.

### Option B: Tauri (Rust + Web Frontend)
- **Pros**:
  - Tiny executable footprint and very low memory overhead (~50-100 MB).
- **Cons**:
  - Remotion rendering requires Node.js execution regardless. Tauri would still need to spawn a background Node.js sidecar process for Remotion, eliminating much of Rust's RAM benefit.
  - Inter-process communications between Rust backend and Node.js Remotion renderer adds architectural complexity.
- **Verdict**: Rejected for primary application shell due to unnecessary complexity when interacting with Node-based video renderer.

### Option C: C# / .NET (WPF / WinUI 3 / MAUI)
- **Pros**:
  - Native Windows performance and deep Windows API integration.
- **Cons**:
  - Weak integration with Node.js/Remotion video ecosystem; requires embedding web views and managing external Node processes.
  - Reduced portability across Linux/macOS if cross-platform support is desired in the future.
- **Verdict**: Rejected.

### Option D: Python Desktop (PySide6 / PyQt6 / Streamlit)
- **Pros**:
  - Native AI library ecosystem (PyTorch, Transformers, ONNX).
- **Cons**:
  - Identified in project background as the source of historical instability (worker crashes, thread hangs, GIL locks, async event loop blocking, difficult GUI/backend synchronization).
  - Web UI for Remotion timeline editing requires complex webview hacks.
- **Verdict**: Rejected as primary application shell. Python is restricted to isolated CLI worker scripts only when strictly required for specialized Computer Vision algorithms.

---

## Proposed Hybrid Architecture

Studio AI utilizes a **Hybrid Multi-Process Architecture**:

```
+-------------------------------------------------------------------+
|                        Studio AI Shell                            |
|             (Electron + React + TypeScript Frontend)               |
+-------------------------------------------------------------------+
                                 |
                                 | IPC (ContextBridge)
                                 v
+-------------------------------------------------------------------+
|                  Node.js Host Orchestrator                        |
|   - SQLite WAL Database & State Persistence                      |
|   - Priority Job Queue & Subsystem Resource Manager               |
|   - Duplicate Content & Hash Detection Engine                      |
|   - Story Understanding Pipeline (LLM / Read-Skip System)         |
+-------------------------------------------------------------------+
      |                   |                  |               |
      | Subprocess CLI    | Local REST API   | Subprocess    | Subprocess
      v                   v                  v               v
+------------+     +------------+     +------------+  +-----------------+
| Go Worker  |     | Ollama     |     | Local TTS  |  | Remotion/FFmpeg |
| (Downloader|     | (qwen3.5:  |     | Engine     |  | Video Engine    |
|  Engine)   |     |  9b CPU)   |     | (Kokoro)   |  | Renderer        |
+------------+     +------------+     +------------+  +-----------------+
```

### Architectural Subsystems
1. **Application Shell (Electron + React + TS)**: Modern responsive UI providing Story Studio, Voice Lab, AI Lab, Downloader Hub, and Production Queue.
2. **Orchestrator Backend (Node.js)**: Runs in Electron Main Process (or isolated Node worker thread). Manages job queues, SQLite state database, system metrics monitoring (CPU/RAM), and child process execution.
3. **Downloader Engine (Go Binary)**: Direct integration with `comics-downloader` compiled Go executable. Handles high-concurrency comic downloading, parsing, and image extraction without blocking Node runtime.
4. **Story AI Engine (Ollama / HTTP REST)**: Connects to local Ollama daemon for `qwen3.5:9b`. Handles story classification, dialogue extraction, narration synthesis, and character tracking.
5. **Voice Subsystem (Local TTS Worker)**: Pluggable CLI/HTTP adapter interface supporting high-quality local engines (Kokoro, Chatterbox, CosyVoice).
6. **Video Subsystem (Remotion + FFmpeg)**: Ported and wrapped from `2d-comic-video-workflow`. Handles panel pack processing, motion plan normalization, Remotion composition preview, and FFmpeg assembly.

---

## Memory & Hardware Safety Thresholds

To enforce system stability on 16GB RAM target machines:
- **Maximum System RAM Target**: 80% (12.8 GB max load across all processes).
- **Concurrency Rule**: **ONE HEAVY AI JOB AT A TIME**.
  - During LLM Inference: Pause Vision / TTS tasks.
  - During Voice Generation: Pause LLM / Video Rendering.
  - During Remotion Video Encoding: Pause LLM / Vision.
- **Process Isolation**: Every external engine (Go, Ollama, Python panel splitter, Remotion CLI) executes in its own child process with hard timeouts and standard IO logging. Crash in a worker process NEVER crashes the Electron main application.
