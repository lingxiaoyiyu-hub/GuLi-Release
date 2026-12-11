# GuLi Short Drama Editor (果粒短剧助手)

[简体中文](README.md) | [繁體中文](README_TW.md) | **English**

![Release](https://img.shields.io/github/v/release/lingxiaoyiyu-hub/GuLi-Release?label=Release)
![Downloads](https://img.shields.io/github/downloads/lingxiaoyiyu-hub/GuLi-Release/total?label=Downloads)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4)

> An all-in-one Windows desktop workbench for batch short-drama & comic-drama remixing: **intelligent full-series episode reorganization**, **cloud-delivered 8-layer dynamic video/audio deduplication**, **AI Golden-3-Seconds highlight opener (built-in offline Whisper.net ASR + vision model review)**, **AI cover selection & automatic tail freeze-frame trimming**, **end-card / Chinese TTS voiceover / 6-style corner watermark**, and **GPU hardware-accelerated single-pass FFmpeg rendering**. Portable single executable with FFmpeg embedded.

![GuLi Main Interface](assets/ui.png)

## ⬇ Download

**[Download GuLi_v1.2.2.exe (GitHub Releases)](https://github.com/lingxiaoyiyu-hub/GuLi-Release/releases/download/v1.2.2/GuLi_v1.2.2.exe)**
(138.7 MB | Windows 10/11 64-bit | Portable Single EXE with FFmpeg Embedded | SHA256: `449f80ebd55371063ceb8ca8d562f3f73fca570a4b4ef4814a38c0125f7654e8`)

> Fast Mirror (ModelScope): [果粒短剧助手_v1.2.2.exe](https://www.modelscope.cn/models/lingxiaoyiyu/guli-releases/resolve/master/%E6%9E%9C%E7%B2%92%E7%9F%AD%E5%89%A7%E5%8A%A9%E6%89%8B_v1.2.2.exe)
> Official Website: <https://xcbot.cyou/> | ModelScope Page: <https://www.modelscope.cn/models/lingxiaoyiyu/guli-releases>

## Key Features

- **Smart Full-Series Episode Reorganization & Auto Tail Freeze-Frame Trim**: Automatically scans episodes by number into a continuous timeline, splits by target duration window (e.g., 620–630s), trims intros/outros, merges trailing remainders, and uses FFmpeg `freezedetect` to remove static freeze frames at episode boundaries for seamless cuts.
- **Cloud-Delivered 8-Layer Dynamic Deduplication (Light / Medium / Strong)**: Combines crop & micro-rotation, perspective folding, subtle Ken Burns zoom, film color grading + sharpening + vignette, subtitle-safe micro particles, blurred frame & progress bar, segmented speed variation & FPS jitter, subtle audio perturbation, and metadata scrubbing — all in a single encoding pass (~2× faster).
- **AI Highlight Opener (Golden 3 Seconds) & AI Cover Selection**: Uses built-in free offline `Whisper.net` speech-to-text to locate dialogue hooks first, then sends sampled frames to your own OpenAI-compatible vision model to start each merged clip directly at the strongest highlight across the first 3 source episodes; also picks the most compelling vertical cover frame automatically.
- **Packaging & Optional 6-Style Corner Watermark**: Subtitle-aware cover frame capture with custom title, outro call-to-action card with system Chinese TTS voiceover, and optional 6-style stamp watermark rotating across corners (disabled by default).
- **GPU Acceleration & Resumable Batch Pipeline**: Auto-detects NVIDIA NVENC, AMD AMF, and Intel QSV; supports 4–8 concurrent transcoding lanes, automated output quality validation, resumable progress tracking, and built-in update notifications.

![AI Highlight Model Settings](assets/ai_settings.png)

![6 Watermark Styles](assets/wm_random.jpg)

![License Login Window](assets/login.png)

## Quick Start

1. Download and double-click `GuLi_v1.2.2.exe` (if Windows SmartScreen prompts, click **More info → Run anyway**).
2. Copy the hardware **Machine Code** from the login dialog to activate your license key.
3. Choose your drama folder, select series, and click **Process Selected** — outputs are saved to `_cs_transcode` inside the source directory.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full release history.

## Disclaimer

This software is provided for personal study, video-editing research, and compliant promotional workflows. Users are solely responsible for respecting copyright laws and platform terms of service.
