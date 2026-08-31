# Windows Resource Plan & Queue Architecture: Studio AI

## Target Machine Environment
- **OS**: Windows 11 Home / Pro (64-bit)
- **CPU**: AMD Ryzen 5 PRO 5650U (6 Cores / 12 Threads)
- **iGPU**: AMD Radeon Vega 7 (Shared RAM, no CUDA)
- **System Memory**: 16 GB DDR4
- **Storage**: Standard NVMe SSD

---

## Hardware Resource Allocation Budget

To maintain total system stability without triggering Windows low-memory freezes or disk swap thrashing, total RAM usage across all Studio AI components must never exceed **12.0 GB** (80% of 16 GB total system RAM).

```text
+------------------------------------------------------------------+
|                   16.0 GB Total System RAM                       |
+------------------------------------------------------------------+
| Windows 11 OS & Background Services    |  4.0 GB (Reserved)      |
| Studio AI App Shell (Electron + React) |  0.5 GB (Active)        |
| Node.js Orchestrator & SQLite          |  0.3 GB (Active)        |
| ONE Active Heavy Task (LLM / Render)   |  6.0 - 7.0 GB (Dynamic)  |
| Free System Overhead Buffer            |  4.2 - 5.2 GB (Safety)   |
+------------------------------------------------------------------+
```

---

## The "ONE HEAVY AI JOB" Concurrency Policy

Heavy operational subsystems are categorized into **Heavy** vs **Lightweight** tasks:

### Heavy Tasks (MUTUALLY EXCLUSIVE)
1. **LLM Story Inference**: Ollama running `qwen3.5:9b` CPU (~6.0 GB RAM, 100% CPU on load).
2. **Vision Panel Analysis**: Python/OpenCV contour detection & AI visual classification.
3. **Local TTS Generation**: Kokoro / Chatterbox speech synthesis workers.
4. **Remotion Video Rendering**: Headless Chromium + Node.js video composition (~2.5–4.0 GB RAM).
5. **FFmpeg Video Encoding**: Full video concatenation and audio multiplexing.

### Lightweight Tasks (CONCURRENT ALLOWED)
- SQLite database reads/writes.
- Local HTTP download requests (Go Downloader).
- File hash calculations (SHA-256 / pHash).
- React UI state updates and timeline preview navigation.

### Enforcement Mechanism: `SystemResourceManager`

```typescript
export class SystemResourceManager {
  private activeHeavyTask: HeavyTaskType | null = null;
  private heavyTaskQueue: TaskQueueItem[] = [];

  public async acquireHeavySlot(taskType: HeavyTaskType, taskId: string): Promise<void> {
    if (this.activeHeavyTask !== null) {
      await this.enqueueTask(taskType, taskId);
    }
    this.activeHeavyTask = taskType;
    await this.checkAvailableMemory();
  }

  public releaseHeavySlot(taskType: HeavyTaskType): void {
    this.activeHeavyTask = null;
    this.processNextInQueue();
  }

  private async checkAvailableMemory(): Promise<void> {
    const freeMemMB = os.freemem() / (1024 * 1024);
    if (freeMemMB < 2000) { // Safety threshold: 2 GB free RAM
      throw new ResourceThrottlingError("System RAM low. Job paused to prevent crash.");
    }
  }
}
```

---

## Windows Specific Stability Measures

1. **Process Priority & CPU Affinity**:
  - Set child worker process priority to `BELOW_NORMAL_PRIORITY_CLASS` on Windows.
  - Limits CPU thermal throttling on laptop APUs by keeping CPU usage under 85% sustained load.
2. **Graceful Subprocess Cleanup**:
  - Windows handles child process termination differently than POSIX (`SIGTERM` vs `taskkill`).
  - Studio AI uses Windows Job Objects via native add-ons or explicit `taskkill /F /T /PID <pid>` to guarantee tree termination of child processes (Ollama, Go, Python) upon application exit.
3. **Path Handling on Windows**:
  - All file path handlers enforce strict backslash/slash normalization using `path.win32`.
  - Long path support enabled via `\\?\` prefix when accessing deep project nested assets.
