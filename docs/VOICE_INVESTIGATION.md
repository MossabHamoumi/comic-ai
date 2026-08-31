# Voice Investigation & Voice Lab: Studio AI

## Overview

High-quality, emotive speech generation is vital for storytelling. Studio AI features a pluggable TTS provider architecture, robust fallback mechanics, forced alignment, and a local **Voice Lab** for benchmarking local engines.

---

## Local TTS Engine Evaluation

| Provider Engine | Speech Quality | CPU Latency (Ryzen 5) | RAM Usage | Dependencies | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kokoro TTS** | **Excellent** (82M params) | Fast (0.3x real-time) | ~500 MB | ONNX / Python / JS | **PRIMARY ENGINE** |
| **Chatterbox TTS** | High | Medium (0.7x real-time) | ~1.2 GB | Python / PyTorch | Secondary Option |
| **CosyVoice** | Excellent | Slow (1.5x real-time) | ~2.5 GB | Python / PyTorch | High-end Option |
| **Qwen TTS** | Very High | Slow (2.0x real-time) | ~3.0 GB | PyTorch | Resource Heavy |

### Zero-Cloud / Zero-Paid Policy
Studio AI requires NO paid cloud API keys (e.g., ElevenLabs, OpenAI Audio). All default voice pipelines run locally on x86_64 CPU hardware.

---

## Pluggable `VoiceProvider` Architecture

```typescript
export interface VoiceProvider {
  id: string;
  name: string;
  getAvailableVoices(): Promise<VoiceProfile[]>;
  generateSpeech(request: SpeechSynthesisRequest): Promise<SpeechSynthesisResult>;
  healthCheck(): Promise<boolean>;
}

export interface SpeechSynthesisRequest {
  text: string;
  voiceId: string;
  speed?: number;
  pitch?: number;
  outputFilePath: string;
}

export interface SpeechSynthesisResult {
  audioFilePath: string;
  durationSeconds: number;
  sampleRate: number;
  audioHash: string;
}
```

---

## Zero Fake Audio Policy & Failure Handling

### Strict Guarantee: NO FAKE PLACEHOLDER AUDIO
Previous software iterations created short synthetic beeps or silent audio tracks when TTS generation failed. Studio AI enforces a zero-fake-audio policy:
1. **Validation**: Generated WAV/MP3 files are inspected via FFprobe for valid sample rates (>22.05kHz), minimum energy (non-silent RMS audio), and non-zero duration.
2. **Retry Logic**: If a TTS generation call fails or returns empty audio, the orchestrator retries up to 3 times with exponential backoff.
3. **Engine Fallback**: If the primary TTS provider (e.g., Kokoro) fails repeatedly, the orchestrator falls back to a secondary installed engine.
4. **Clear Failure Gate**: If all fallback engines fail, the job state transitions to `FAILED_TTS_GENERATION` with an actionable error log presented to the user. A fake audio file is NEVER written.

---

## Forced Alignment & Timeline Synchronization

To synchronize on-screen subtitles, panel transitions, and camera movements perfectly with voice beats:
1. **Engine**: Forced alignment uses local Whisper / Wav2Vec2 / Gentle timestamps.
2. **Audio Timeline Applier (`scripts/apply-audio-timeline.mjs`)**:
  - Measures exact narration audio durations per beat.
  - Dynamically updates shot durations in `motion_plan.json`.
  - Ensures panel video holds on screen until character speech concludes.

---

## Voice Lab Benchmarking Module

Studio AI includes a **Voice Lab** UI tab allowing users to test, compare, and benchmark local TTS voices on their machine:

### Benchmark Metrics Captured
- **Generation Time (s)**: Clock time required to synthesize test phrase.
- **Real-Time Factor (RTF)**: Generation time divided by audio duration (< 1.0 means faster than real-time).
- **RAM Peak Delta (MB)**: Measured memory usage during synthesis.
- **CPU Load %**: Measured multi-core CPU utilization during process run.
- **Audio Sample Quality**: Waveform and spectrum visualization.
