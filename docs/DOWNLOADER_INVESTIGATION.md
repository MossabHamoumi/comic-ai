# Downloader Investigation: comics-downloader

## Overview

The `comics-downloader` repository (`reference/comics-downloader`) is a Go open-source tool designed to download comics and manga from supported online sources and package them into PDF, EPUB, CBR, CBZ, or raw image folders.

---

## Codebase Structure & Inspection

```text
reference/comics-downloader/
├── cmd/
│   ├── downloader/            # Main CLI entrypoint (main.go)
│   ├── gui/                   # Fyne GUI interface (Discard for Studio AI)
│   └── app/                   # App downloader initialization logic
├── internal/                  # Logging, flags parser, version
├── pkg/
│   ├── core/                  # Core downloader coordinator
│   ├── detector/              # URL detection engine for site match
│   ├── config/                # Command line flags and options
│   ├── http/                  # Custom HTTP client with browser user-agent
│   ├── sites/                 # Connectors for specific sites
│   │   ├── mangadex.go        # MangaDex API connector
│   │   ├── manganato.go       # Manganato connector
│   │   ├── readcomiconline.go # ReadComicOnline connector
│   │   ├── comicextra.go      # ComicExtra connector
│   │   ├── readallcomics.go   # ReadAllComics connector
│   │   └── mangatown.go       # MangaTown connector
│   └── util/                  # Image processing, PDF/CBZ creation, path utils
├── go.mod                     # Go module file
└── Makefile                   # Build targets
```

---

## Build Investigation & Execution Results

### 1. Initial Build Conflict & Resolution
- **Command**: `make linux-x86-64-build`
- **Error**: Build failed due to a Go module version mismatch in indirect dependency `github.com/mholt/archives@v0.1.2` (`rarReader` interface method `WriteTo` mismatch with `rardecode`).
- **Resolution**: Updated `go.mod` to `github.com/mholt/archives v0.1.5` and executed `go mod tidy`.
- **Re-build Result**: `SUCCESS`. Produced clean `downloader` executable (`build/comics-downloader-linux-x86-64`).

### 2. Executable Behavior & Help Output
- **Command**: `./downloader --help`
- **Output Verified Flags**:
  - `--url`: Target comic URL.
  - `--images-only`: Downloads raw comic page images directly without wrapping in PDF/CBZ (Ideal for Studio AI video pipeline).
  - `--images-format`: Set output image format (`jpg`, `png`, `jpeg`).
  - `--output`: Destination directory.
  - `--issue-folder-name`: Custom issue folder naming convention.
  - `--custom-comic-name`: Override series title.

---

## Site Connectors & Architectural Limitations

1. **Connector Architecture**: Each site implements the `Comic` interface provided in `pkg/sites/base.go`. The URL detector (`pkg/detector/detector.go`) inspects incoming URLs and selects the correct site connector module.
2. **Scraping vs API**:
  - **MangaDex**: Uses the official MangaDex REST API. Highly stable and reliable.
  - **HTML Scrapers** (Manganato, ReadComicOnline, etc.): Rely on HTML parsing via `soup`. Sensitive to web layout changes.
3. **Anti-Bot & Cloudflare Limits**: The Go client utilizes custom HTTP headers and user agents but does NOT bypass aggressive Cloudflare Turnstile or anti-bot protections.
4. **Authorization & Legal Boundaries**:
  - Studio AI MUST only support authorized, licensed, public-domain, or user-provided content.
  - Studio AI will NOT implement paywall bypassing, account credential stealing, or DRM cracking.

---

## Studio AI Integration Plan

1. **Invocation Model**: Spawns the compiled `comics-downloader.exe` CLI binary as an asynchronous subprocess managed by the Node Orchestrator.
2. **Pipeline Direct Output**: Always pass `--images-only --images-format png` so raw comic pages are downloaded directly into the project's input directory for panel extraction.
3. **Progress Tracking**: Parse structured log output from the Go process stdout/stderr to report real-time download percentage to the React frontend UI.
4. **Duplicate Prevention Integration**: Immediately following download completion, the Node Orchestrator scans downloaded page images, calculates SHA-256 / Perceptual image hashes, and logs them in SQLite to prevent reprocessing duplicate issues.
