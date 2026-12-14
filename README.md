# Snapdrop

**Screenshots, screen recording and instant game clips for Windows, in one small native app.**

Snapdrop lives in the tray. Press a hotkey to grab a region, record the screen, or save the last 30 seconds of what just happened. It's written from scratch in Rust with SDL3: one exe, no Electron, no installer, no background services.

> Snapdrop is a commercial, closed-source app. This repository is its public home: what it does, release notes and bug reports.

## Features

### Screenshots
- `Ctrl+Shift+S`: drag a region, then copy it (`Enter`) or save it (`Ctrl+S`)
- Mark it up before saving: arrows, boxes, text and blur, with undo

### Recording
- `Ctrl+Shift+R` records a monitor, a region or a single window
- Hardware H.264 encoding (NVENC on NVIDIA, with a software fallback) at about 3% CPU
- A small pill with the timer, Pause and Stop. It stays out of the way, and it never shows up in your own recordings.

### Replay buffer and clips
- An always-on replay buffer: `Ctrl+Shift+C` saves the last 30 seconds as a clip in well under a second, with no re-encoding
- Clips are named after the game or window you were in
- It can run only while a fullscreen game is in front

### Clip editor
- A timeline with thumbnails, in/out handles, playback and zoom
- **Fast** export cuts on keyframes in about a second. **Precise** export re-encodes for exact frames.
- Mute or change the volume of each audio track

### Audio, like the Windows volume mixer
- Each program (Discord, the game, the browser, …) gets its own slider, meter and mute
- The microphone is recorded as its own audio track, so you can mute or rebalance it later
- Audio is locked to the video clock, so it doesn't drift on long recordings

### Survives crashes
- Video is written in short chunks. After a crash or power loss you lose at most a few seconds, and Snapdrop offers to recover the rest on the next start.

### Everyday comforts
- Library and Clips pages with search, filters, hover-scrub previews and quick actions
- Starts with Windows, straight into the tray
- Disk-space checks with an hours-left estimate
- All settings live in one readable `config.toml` and apply live

## How it's built

| Part | Tech |
|---|---|
| Language | Rust |
| UI | SDL3, custom immediate-mode widgets with animations |
| Capture | Windows Graphics Capture |
| Encoding | Media Foundation (NVENC / hardware H.264, AAC audio) |
| Audio | WASAPI, per-process loopback capture |
| Clips | Chunked MP4 pipeline joined by stream copy |

## Requirements

- Windows 10 version 2004 or newer (Windows 11 recommended)
- A GPU with a hardware H.264 encoder for the best performance. The software encoder works too.
- Exclusive-fullscreen games can't be captured; use borderless or windowed mode.

## Status

Snapdrop is in active development, and downloads are coming soon. Ideas and bug reports are welcome in [Issues](../../issues).
