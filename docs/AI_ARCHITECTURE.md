# AI Architecture & Story Understanding: Studio AI

## Overview

The core intelligence of Studio AI lies in **Story Understanding**. Video rendering is deterministic; the AI's role is to comprehend graphic narrative pages or raw text, classify content, extract dialogue vs. narration, identify visual beats, track characters/continuity, and construct structured production plans.

---

## Model Infrastructure & Ollama Integration

### 1. Target LLM: `qwen3.5:9b`
- **Execution Environment**: Ollama running locally on AMD Ryzen CPU (q4_K_M quantization).
- **Performance Profile**: ~15–25 tokens/sec on CPU.
- **Connection Method**: Asynchronous Node.js HTTP REST client connecting to `http://localhost:11434/api/chat`.
- **Structured JSON Output**: Ollama is invoked with `format: "json"`. Responses are validated against Zod schemas in Node.js before being stored in SQLite.

---

## Read/Skip Story Classification System

Reading every single on-screen text fragment verbatim produces tedious, unlistenable narration. Studio AI implements a 9-class story decision engine:

```typescript
export type TextClassification =
  | "READ_DIALOGUE"     // Spoken character speech bubbles
  | "READ_NARRATION"    // Primary story narrator boxes
  | "NARRATE_VISUAL"    // AI summary of silent visual action
  | "VISUAL_ONLY"       // Silent atmospheric panel (no speech)
  | "SOUND_EFFECT"      // Onomatopoeia (e.g., "BOOM", "SWOOSH") -> optional FX sound trigger
  | "BACKGROUND_TEXT"   // Street signs, posters, storefront text
  | "EDITORIAL"         // Chapter titles, author notes, credits
  | "REPEATED"          // Recapped text from previous page
  | "SKIP";             // Non-essential visual noise or repetitive text
```

### Classification Output Schema
For every panel or text region, the Story AI emits:

```json
{
  "panel_id": "panel_003",
  "classification": "READ_DIALOGUE",
  "confidence": 0.96,
  "reason": "Clear speech bubble pointing to protagonist in active scene.",
  "speaker": "Hero",
  "spoken_text": "We don't have much time left!",
  "action_description": "Hero looks back nervously at the approaching storm.",
  "narration_beat": {
    "beat_id": "beat_003",
    "emotional_tone": "urgent",
    "suggested_camera_primitive": "camera_push"
  }
}
```

---

## Persistent Memory Schema (SQLite WAL)

Studio AI maintains long-term memory across projects, comic series, character profiles, and production runs using SQLite in WAL (Write-Ahead Logging) mode.

```sql
-- Core Memory Tables
CREATE TABLE series (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    normalized_title TEXT UNIQUE NOT NULL,
    publisher TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE comics (
    id TEXT PRIMARY KEY,
    series_id TEXT REFERENCES series(id),
    issue_number REAL NOT NULL,
    chapter_title TEXT,
    content_hash TEXT UNIQUE NOT NULL,
    file_path TEXT NOT NULL,
    status TEXT DEFAULT 'DISCOVERED'
);

CREATE TABLE characters (
    id TEXT PRIMARY KEY,
    series_id TEXT REFERENCES series(id),
    name TEXT NOT NULL,
    description TEXT,
    assigned_voice_id TEXT,
    visual_features TEXT
);

CREATE TABLE production_runs (
    id TEXT PRIMARY KEY,
    comic_id TEXT REFERENCES comics(id),
    status TEXT NOT NULL,
    output_video_path TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## Duplicate Content Prevention Engine

To strictly satisfy the **NO DUPLICATE COMICS** requirement:

1. **Title Normalization**: Search strings and titles are stripped of special characters, lowercased, and matched against the `series` table in SQLite.
2. **Perceptual Image Hashing**: Downloaded comic page images undergo Perceptual Hashing (pHash) and SHA-256 calculation.
3. **Database Pre-Check Pipeline**:
   - `Search Request` → `Normalize Query` → `Query SQLite Database`.
   - If `content_hash` or `normalized_title + issue_number` exists in SQLite: **REJECT DISCOVERY IMMEDIATELY**.
   - If new: **RESERVE IN DATABASE** → `Download` → `Process` → `Mark Completed`.
4. **No LLM Hallucination Rely**: Duplicate checks depend purely on database state, never on LLM context windows.
