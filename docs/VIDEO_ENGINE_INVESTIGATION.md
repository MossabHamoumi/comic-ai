# Video Engine Investigation: Studio AI

## Overview

The Video Engine is responsible for converting story assets (comic pages, panel crops, narration beats, audio files, and camera plan specifications) into 2.5D motion-comic videos.

---

## Remotion Engine & Adapters

### 1. Primary Engine Choice: Remotion
- **Proven Capability**: Remotion renders React components frame-by-frame into MP4 video using headless Chrome. Real execution in Phase 0 confirmed successful rendering of 9:16 and 16:9 compositions without GPU requirements.
- **Deterministic Motion**: Motion graphics are defined purely as code functions (`useCurrentFrame()`, `interpolate()`, `spring()`), eliminating rendering variance across machine restarts.

### 2. MotionVideoProvider Adapter Boundary
To prevent tight coupling between Studio AI and Remotion internal file structures, Studio AI establishes an abstracted adapter boundary:

```typescript
export interface MotionVideoProvider {
  id: string;
  name: string;
  renderShot(input: ShotRenderRequest): Promise<ShotRenderResult>;
  renderSequence(input: SequenceRenderRequest): Promise<SequenceRenderResult>;
  validatePlan(motionPlan: MotionPlan): ValidationReport;
}

export interface ShotRenderRequest {
  shotId: string;
  panelCropPath: string;
  durationInFrames: number;
  fps: number;
  dimensions: { width: number; height: number };
  motionPrimitives: MotionPrimitive[];
  audioPath?: string;
  subtitles?: SubtitleTrack[];
}
```

---

## Camera Primitives & Motion Plans

### 1. Motion Primitives
The video engine supports conservative, high-quality 2.5D camera movements:
- **`hold`**: Static panel display with subtle ambient zoom.
- **`camera_push`**: Slow, emotional slow-zoom into a character's face or key visual anchor.
- **`camera_pan`**: Linear pan across wide panoramic comic panels.
- **`camera_zoom`**: Quick zoom out/in to emphasize action or surprise beats.
- **`shake`**: Transient camera vibration for impact or explosion beats.
- **`focus_reveal`**: Blurs background to bring dialogue/foreground anchor into focus.

### 2. Normalization Rules (`scripts/lib/planning.mjs`)
- **Duration Clamping**: Min 1.5 seconds, max 8.0 seconds per shot.
- **Scale Clamping**: Max zoom scale 1.25x to avoid pixelation on standard comic page resolution.
- **Pan Extents**: Panning coordinates strictly bounded by panel edge margins.
- **Safe Frames**: Inset margins calculated to prevent black letterboxing during camera pans.

---

## Aspect Ratios & 9:16 Vertical Storytelling

1. **Short-Form Vertical Format (9:16 - 1080x1920)**:
  - Primary target for TikTok, YouTube Shorts, and Instagram Reels.
  - Full-page vertical panels are centered with dynamic background blurring or complementary color fills.
  - Safe zones reserved for on-screen subtitles (bottom 25%) and platform UI overlays (top 10%).

2. **Standard Horizontal Format (16:9 - 1920x1080)**:
  - Preserved for desktop view, YouTube long-form, and traditional 2.5D motion comics.

---

## FFmpeg & FFprobe Pipeline

### 1. Final Assembly & Audio Multiplexing
Remotion renders individual shot MP4s. FFmpeg is subsequently invoked to:
- Concatenate shot MP4 files seamlessly using the FFmpeg concat demuxer.
- Multiplex narration audio tracks and ambient background music (BGM) with volume ducking.
- Burn hard subtitles (ASS/SRT format) with customizable stroke and shadow styling.

### 2. Verification Gates (FFprobe)
Before marking a video job as completed, the QA subsystem executes `ffprobe` to verify:
- Actual video duration matches expected timeline duration within 50ms tolerance.
- Video stream resolution matches project target (e.g., 1080x1920).
- Audio stream presence, channel count, and sample rate (44.1kHz or 48kHz).
- Zero dropped or corrupted video frames.
