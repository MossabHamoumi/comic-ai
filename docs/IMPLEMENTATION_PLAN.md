# Implementation Plan & Vertical Slice Strategy: Studio AI

## Development Roadmap

The development of Studio AI follows an incremental, multi-phase roadmap designed to maintain working software at every milestone.

---

## Phase Roadmap Overview

```text
Phase 0: Research & Reference Investigation (Current Phase - COMPLETE)
  │
  ├── Phase 1: Core System Foundations & Architecture Proving
  │     └── First Small Vertical Slice (CLI / Orchestrator Core)
  │
  ├── Phase 2: Downloader & Database Memory Layer
  │     └── SQLite WAL schema, Go downloader integration, duplicate detection
  │
  ├── Phase 3: Story Understanding Engine & Ollama Pipeline
  │     └── qwen3.5:9b JSON integration, Read/Skip 9-class story classification
  │
  ├── Phase 4: Local TTS Integration & Voice Lab
  │     └── Kokoro TTS worker, Voice Lab UI, forced alignment, zero-fake-audio checks
  │
  ├── Phase 5: Video Engine Integration & Motion Plan Pipeline
  │     └── Remotion adapter, FFmpeg assembly, 9:16 vertical video templates
  │
  └── Phase 6: Modern Application Shell & UI Implementation
        └── Electron + React + TS, Story Studio UI, Production Queue, Dashboard
```

---

## Phase 1 Deliverable: The First Small Vertical Slice

Before building complex multi-tab UIs, Phase 1 delivers a **Minimal Vertical Slice** to prove end-to-end architectural viability under target CPU hardware conditions.

### Vertical Slice Scope & Objective
1. **Goal**: Take a single 1-page sample comic image, run panel extraction, classify text beats using local Ollama (`qwen3.5:9b`), generate local TTS voice narration using Kokoro, build a normalized motion plan, render a 9:16 motion video via Remotion, and pass FFprobe QA checks.
2. **Components Tested**:
  - Node Orchestrator & SQLite persistent job tracking.
  - Subprocess execution manager with resource throttling.
  - Local Ollama HTTP connection with JSON output validation.
  - Local Kokoro TTS speech synthesis & audio file verification.
  - Remotion renderer integration and FFmpeg final assembly.
3. **Success Criteria**:
  - Executable via a single Node script command: `npm run slice:test`.
  - Generates a valid 9:16 vertical motion-comic MP4 in under 90 seconds on target CPU.
  - Memory usage stays under 8.0 GB peak RAM.
  - Zero crashes, zero fake audio, zero timing drift.

---

## Subsequent Implementation Phases Detailed

### Phase 2: Downloader & Database Memory Layer
- Implement SQLite WAL database schema (`comics`, `series`, `characters`, `production_runs`).
- Integrate Go `comics-downloader` CLI subprocess adapter.
- Implement pHash and SHA-256 image fingerprinting for duplicate prevention.

### Phase 3: Story Understanding Pipeline
- Construct Zod schema validators for Ollama prompts.
- Implement the 9-class Read/Skip classification system (`READ_DIALOGUE`, `NARRATE_VISUAL`, `SKIP`, etc.).
- Build character profile tracking and dialogue speaker attribution.

### Phase 4: Local TTS & Voice Lab
- Implement pluggable `VoiceProvider` interface with Kokoro primary adapter.
- Build forced alignment module (`apply-audio-timeline.mjs`).
- Build the Voice Lab UI tab for benchmarking local TTS engines.

### Phase 5: Video Engine & Remotion Adapter
- Port and wrap `2d-comic-video-workflow` into `MotionVideoProvider`.
- Add 9:16 vertical video template compositions with blurred background fills.
- Integrate FFmpeg verification gates and contact sheet generators.

### Phase 6: Application Shell & React UI
- Build Electron main/renderer IPC bridge.
- Implement modern UI screens: Dashboard, Story Studio, Downloader Hub, Voice Lab, Production Queue, Settings.
