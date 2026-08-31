# Failure Prevention & Reliability Strategy: Studio AI

## Architectural Philosophy

Previous storytelling automation projects suffered from catastrophic failure modes: worker crashes, thread hangs, TTS errors, Ollama timeouts, subtitle synchronization drift, gigantic video duration explosions, and production state loss.

Studio AI is explicitly designed to eliminate these classes of failure through process isolation, persistent database checkpoints, and rigorous QA verification gates.

---

## Historical Failure Mode Analysis & Architectural Mitigations

| Historical Failure Mode | Root Cause | Studio AI Architectural Mitigation |
| :--- | :--- | :--- |
| **Worker Process Crashes** | Monolithic process sharing memory and event loop. | **Process Isolation**: Downloader (Go), Story AI (Ollama), Panel Splitter (Python), and Renderer (Remotion) run in separate, isolated OS child processes. A worker crash never crashes the main app shell. |
| **Thread and Event Loop Hangs** | Heavy CPU computation (CV, ML) blocking Node/Python main thread. | **Async Worker Subprocesses**: Main Node.js event loop handles UI and IPC ONLY. Heavy tasks run in background processes with strict 120s execution timeouts. |
| **TTS Generation Failures** | Transient model exceptions or memory allocation errors. | **Retry & Fallback Pipeline**: Automatically retries audio generation up to 3 times per beat, followed by falling back to a secondary local TTS engine if primary fails. Clear error state if all engines fail. |
| **Fake Audio Artifacts** | Software creating 0.1s beep or silent audio files when TTS fails. | **Zero Fake Audio Policy**: Generated audio verified via FFprobe for sample rate (>22.05kHz), non-zero RMS energy, and duration matching before accepting. No beeps or silent files. |
| **Subtitle Synchronization Drift** | Video timings estimated prior to TTS audio generation. | **Forced Alignment**: Narration audio duration is measured post-TTS, and `apply-audio-timeline.mjs` dynamically updates video shot lengths in `motion_plan.json`. |
| **Gigantic Video Duration Explosions** | Unbounded LLM duration suggestions or unvalidated timeline loops. | **Strict Normalizer Clamping**: `scripts/lib/planning.mjs` clamps shot durations to min 1.5s, max 8.0s per panel. Unsafe LLM inputs are clamped automatically. |
| **Ollama Timeout/Freeze** | LLM CPU inference hanging on complex prompts. | **HTTP Socket Timeout & Retries**: Ollama REST client enforces 60s socket timeout with streaming response processing. |
| **Production State Loss** | In-memory job state wiped when application crashes or restarts. | **SQLite WAL Checkpointing**: Every stage completion writes a persistent disk checkpoint (`DOWNLOADED`, `PANELS_EXTRACTED`, `AUDIO_GENERATED`, etc.) allowing clean resumption. |
| **Duplicated Comic Content** | Relying on LLM memory or transient session memory to track used comics. | **Database Hashing & Title Indexing**: Content fingerprinting (SHA-256 / pHash) and normalized title indexing in SQLite prevent re-downloading or re-processing content. |
| **GUI/Backend Sync Loss** | Asynchronous events out of sync with UI state. | **Unidirectional State Flow**: React UI polls SQLite database state directly via Electron ContextBridge IPC, ensuring a single source of truth. |

---

## Defensive Quality Verification Gates

Before any production run is marked as `COMPLETED`, it must pass 4 verification gates:

```text
  [ Raw Content ]
         |
         v
  [ Gate 1: Panel Geometry & Bounding Box Check ]
         |
         v
  [ Gate 2: Audio Integrity & RMS Energy Check ]
         |
         v
  [ Gate 3: Motion Plan & Primitive Bound Check ]
         |
         v
  [ Gate 4: Final FFprobe Stream Verification ]
         |
         v
  [ Published Output Video ]
```

### Gate Rules
1. **Gate 1 (Panel Extraction)**: Validates panel count, checks that bounding boxes fit inside source page dimensions, and verifies continuous reading order without overlapping coordinates.
2. **Gate 2 (Audio Verification)**: Invokes FFprobe to check for valid WAV/MP3 container, non-zero audio duration, sample rate >= 22.05kHz, and non-silent audio RMS level.
3. **Gate 3 (Motion Primitive Check)**: Verifies camera primitive parameter bounds (`scale <= 1.25x`, `pan` bounds inside panel safe frame, duration bounded between 1.5s and 8.0s).
4. **Gate 4 (Video Stream Verification)**: Invokes FFprobe on final output MP4 to confirm H.264 video codec, 1080x1920 or 1920x1080 resolution, 24fps frame rate, and matching audio stream duration within 50ms tolerance.
