**English** | [Polski](README.pl.md)

# DownloaderVideo: releases

This repository holds only the installers of DownloaderVideo, a Windows program that downloads videos from YouTube, X and other sites.

## Installation

1. Download `DownloaderVideo-Setup-<version>.exe` from the [latest release](https://github.com/SammySamuel/DownloaderVideoUpdater/releases/latest).
2. Run it. If Windows warns about an unknown publisher, choose “More info” → “Run anyway”.

From version 3.1.0.0 the program offers newer versions itself. It installs them only after you agree.

## Network

To check for updates and download them, the program needs `github.com` and `release-assets.githubusercontent.com` (HTTPS). You can switch the check off in **Settings → Check for updates at start**.

## Third-party software

The installer contains [FFmpeg](https://ffmpeg.org) (GPL v3), [Deno](https://deno.com) (MIT), [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [Qt / PySide6](https://www.qt.io/qt-for-python) (LGPL v3) and [Python](https://www.python.org) (PSF). The description of each release links to the FFmpeg source code.
