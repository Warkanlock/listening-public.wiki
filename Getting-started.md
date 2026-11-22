# Getting started

## What you need

- Python 3.10 or newer. Listening Room uses the standard library only; there is nothing to pip install.
- `tmux`. The download, request, and sharing workers run in named tmux sessions that the app starts, stops, and inspects.
- FFmpeg, for `ffprobe`. Every downloaded file is probed before it can be played.
- The Sockseek executable, the Soulseek search and download CLI. It is a separate project and is not bundled.
- A Soulseek account, which Sockseek uses for searching and downloading.
- Nicotine+ only if you want to share a folder back to Soulseek. See [Sharing back to Soulseek](Sharing-back-to-Soulseek).

## Install and first run

1. Install the requirements. On macOS with Homebrew: `brew install tmux ffmpeg`.
2. Download the Sockseek executable for your OS from its releases page, make it executable, and note its absolute path.
3. Start the server from the repository folder:

   `python3 server.py`, or `./run.sh`, or double-click `start.command` on macOS.

   The server accepts `--port` (default 8765) and `--host` (default 0.0.0.0, so paired devices on your network can reach it).
4. Open http://127.0.0.1:8765 in a browser on the server computer. The Get started tab points to Sources, Downloads, and Devices. The app creates its default storage folders when you save setup.
5. In Sources, pick a found folder, enter another folder to watch, or import list files directly. Then see [Sources and imports](Sources-and-imports).
6. In Downloads, enter your Soulseek account, and choose Start bulk search when you are ready to look for copies. Then see [Downloads and verification](Downloads-and-verification).

## Installing it as an app

Listening Room is a PWA. On the server computer, open the localhost page in Chrome or Edge and choose Install app from the browser menu. The app shell installs and is cached by a service worker. Audio and library requests still need the local server running. Installing on other devices generally requires an HTTPS origin; an ordinary LAN http link still works in a browser tab.
