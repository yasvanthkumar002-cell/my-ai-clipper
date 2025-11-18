# YT Clipper AI — Starter

## What this project does
A starter Streamlit web app that:
- Accepts a YouTube link or uploaded MP4
- Downloads (yt-dlp) when a URL is provided
- Transcribes audio using Whisper
- Detects highlights via a simple audio-energy heuristic
- Produces vertical 9:16 clips (MP4) ready for upload as Shorts

## Quick start (local)

1. Install system dependency `ffmpeg`:
   - Ubuntu/Debian: `sudo apt update && sudo apt install -y ffmpeg`
   - Mac (Homebrew): `brew install ffmpeg`
   - Windows: download from https://ffmpeg.org and add to PATH

2. Create & activate virtualenv:
   ```bash
   python -m venv venv
   # Linux / Mac
   source venv/bin/activate
   # Windows (PowerShell)
   .\venv\Scripts\Activate.ps1
