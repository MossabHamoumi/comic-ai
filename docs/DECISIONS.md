# Architecture Decisions & Answers to Core Technical Questions

This document provides definitive, authoritative answers to the 20 mandatory architecture questions for Studio AI based on Phase 0 technical inspection, hardware profiling, and real execution tests.

---

## 1. Should the main application use Electron + React + TypeScript?
**YES.**
- **Rationale**: The reference video rendering engine (`2d-comic-video-workflow`) relies natively on React and Remotion. Using Electron + React + TypeScript provides direct, zero-overhead embedding of Remotion timeline previews and composition controls into the user interface. It also provides robust Node.js process orchestration capabilities required for background worker management.

## 2. Should we use Tauri instead?
**NO.**
- **Rationale**: While Tauri offers lower idle RAM usage (~50MB vs ~300MB), Remotion rendering fundamentally requires a Node.js runtime environment. Utilizing Tauri would require spawning and maintaining an external Node.js sidecar process for Remotion anyway, negating Tauri's RAM benefit while adding complex Rust-to-Node cross-IPC overhead.

## 3. Should we use C#/.NET instead?
**NO.**
- **Rationale**: .NET does not offer native support for the Node.js/Remotion media preview ecosystem. Hosting Remotion inside C# requires embedding WebViews and managing Node processes through C# process wrappers without any distinct hardware performance advantages on target x86_64 Windows hardware.

## 4. Should Python exist at all?
**YES, BUT STRICTLY RESTRICTED TO ISOLATED CLI WORKER PROCESSES.**
- **Rationale**: Python must NEVER run the main GUI, application event loop, state management, or job orchestration (which caused past system instability, GIL deadlocks, and worker hangs). Python is limited strictly to CLI workers for standalone Computer Vision tasks (e.g., OpenCV comic panel splitting) or local ML/TTS scripts where native JS/Go libraries are unavailable.

## 5. Which parts should be Node.js?
**NODE.JS OWNS THE ORCHESTRATION LAYER AND UI.**
- Main Electron application lifecycle and UI IPC.
- Subsystem Orchestrator & System Resource Manager (RAM/CPU monitoring).
- Persistent Job Queue Execution Engine & SQLite database access.
- Story Understanding Pipeline & Ollama REST API integration.
- Video Processing Pipeline (Motion Plan Normalization, Remotion Preview, QA Verification).
- Subprocess lifecycle management (spawning, monitoring, and killing Go/Python/FFmpeg child processes).

## 6. Which parts should be Go?
**GO OWNS CONTENT DISCOVERY, DOWNLOADING, AND ARCHIVE EXTRACTION.**
- Integration with the `comics-downloader` engine.
- High-concurrency comic site scraping and image downloading.
- Archive unpacking (CBZ, CBR, PDF, EPUB) and conversion to raw panel image directories.
- Fast local image hashing (e.g., Perceptual / SHA-256) for duplicate comic detection.

## 7. Which parts, if any, should be Python?
**SPECIALIZED COMPUTER VISION AND STANDALONE LOCAL AI WORKERS ONLY.**
- OpenCV panel contour extraction (`tools/comic_panel_splitter.py`).
- Standalone PyTorch/ONNX inference scripts for local open-source TTS models when JS/Go bindings are absent.

## 8. Should Remotion remain the primary video renderer?
**YES.**
- **Rationale**: Remotion provides deterministic, frame-exact 2.5D video composition and motion graphics through React code. In real execution testing, Remotion successfully rendered shot preview videos and full final motion comic MP4 previews without requiring a GPU.

## 9. How should FFmpeg be integrated?
**VIA NODE.JS SUBPROCESS ADAPTER & STATIC EXECUTABLES.**
- FFmpeg and FFprobe binaries will be bundled or verified on system PATH.
- Executed via `child_process.spawn` for video concatenation, audio timeline multiplexing, subtitle burn-in, contact sheet frame extraction, and video metadata verification (FFprobe QA gates).

## 10. How should the Go downloader be integrated?
**VIA A NODE.JS SUBPROCESS ADAPTER (CLI INTERFACE).**
- The Go `comics-downloader` executable will be built as a standalone binary (`comics-downloader.exe`).
- Node.js will invoke the CLI with structured flags (`--images-only`, `--output`, `--url`, `--format`), capturing stdout/stderr progress logs to expose download state to the React UI.

## 11. How should Ollama be integrated?
**VIA LOCAL HTTP REST API (`http://localhost:11434`).**
- Node.js sends structured JSON prompts asking for JSON-formatted responses (`format: "json"`).
- Employs strict request timeout handling, retry logic, and JSON schema validation to handle `qwen3.5:9b` responses cleanly on CPU.

## 12. How should TTS be integrated?
**VIA A PLUGGABLE `VoiceProvider` ADAPTER INTERFACE.**
- Abstracts TTS engines (Kokoro, Chatterbox, CosyVoice, Qwen TTS) behind a unified interface (`generateAudio(text, voiceParams) -> AudioResult`).
- Zero fake placeholder audio generated. If an engine fails, the job retries or clearly fails.

## 13. How do we prevent RAM exhaustion?
**VIA A RESOURCE-AWARE JOB QUEUE WITH CPU/RAM MONITORING.**
- Enforce the **ONE HEAVY AI JOB** rule: Only 1 CPU-heavy worker (LLM inference, Vision analysis, TTS generation, or Remotion video rendering) is allowed to run at any given moment.
- Continuously monitor Windows RAM via `node:os` / `systeminformation`. If available RAM drops below 2.0 GB, pending heavy jobs pause until RAM clears.

## 14. How do we prevent deadlocks?
- Hard execution timeouts on all child process spawns (`timeout: 120000ms`).
- Asynchronous non-blocking IPC between Electron Main and Renderer.
- Unidirectional job queue execution driven by database status polling rather than synchronous in-memory locks.

## 15. How do we recover from crashes?
**PERSISTENT CHECKPOINTS IN SQLITE WAL DATABASE.**
- Every job stage writes a clear state checkpoint (e.g., `DOWNLOADED`, `PANELS_EXTRACTED`, `STORY_ANALYZED`, `AUDIO_GENERATED`, `VIDEO_RENDERED`).
- Upon application restart, the orchestrator scans for `RUNNING` or `PAUSED` jobs and allows resuming from the last verified disk checkpoint without repeating completed work.

## 16. How do we avoid duplicate content?
**DATABASE INDEXING & MULTI-LAYER HASH VERIFICATION.**
- Normalize search strings (title, author, chapter).
- Maintain `source_comics`, `comic_hashes`, and `content_fingerprints` tables in SQLite.
- Before reserving or processing content, check normalized title and page image hashes against database history. Reject matching candidates immediately.

## 17. How do we make the application portable on Windows?
- Use relative path resolution for all assets and project outputs.
- Store user data, SQLite database, and cached media in Windows standard `%APPDATA%/StudioAI` or user-selected project roots.
- Bundle external binary tools (FFmpeg, Go downloader, Python scripts) inside application dependencies directory.

## 18. How do we package the final application?
- Use `electron-builder` to produce a 64-bit Windows installer (`.exe` NSIS installer) or portable standalone directory.
- Extra resources (`bin/ffmpeg.exe`, `bin/comics-downloader.exe`, Python scripts) packaged as `extraResources`.

## 19. Which parts can be reused directly from the reference repositories?
- `2d-comic-video-workflow`: Motion plan normalizer (`scripts/lib/planning.mjs`), panel pack generator (`scripts/lib/panels.mjs`), Remotion React render project (`render/remotion`), QA report generator (`scripts/qa.mjs`), asset verifier (`scripts/verify-assets.mjs`).
- `comics-downloader`: Core site scrapers (`pkg/sites`), HTTP client and image download utils (`pkg/util`, `pkg/http`), flag parser (`internal/flag`).

## 20. Which parts should only be treated as reference implementations?
- `2d-comic-video-workflow`: The Codex skill scripts path in `tests/video-upstream-planning-validation.test.mjs` (which suffered from missing `.codex` directories in export). Re-implement skill validation natively inside the Node orchestrator.
- `comics-downloader`: The Fyne GUI (`cmd/gui`). Discard Fyne GUI entirely; Studio AI React UI provides a far superior Downloader interface.
- Python monolithic pipelines from prior projects: Discard entirely; replace with Node.js Orchestrator.
