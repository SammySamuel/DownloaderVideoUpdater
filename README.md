**English** | [Polski](README.pl.md)

# DownloaderVideo: releases

This repository holds only the installers of DownloaderVideo, a Windows program that downloads videos from YouTube, X and other sites.

## Installation

1. Download `DownloaderVideo-Setup-<version>.exe` from the [latest release](https://github.com/SammySamuel/DownloaderVideoUpdater/releases/latest).
2. Run it. Windows may show “Unknown publisher”: the certificate is the author's own, not bought from a company.

From version 3.1.0.0 the program offers newer versions itself. It installs them only after you agree and only when they are signed with the author's key.

## Checking the installer by hand

```powershell
(Get-AuthenticodeSignature .\DownloaderVideo-Setup-3.1.0.0.exe).SignerCertificate.Thumbprint
```

The result must be one of these:

- `956452E1C78F3423D5FAD0B0A366D305CD63DE02` (main key)
- `8A73C933C51AB9299CCB5DDD7B5ABE5E265EECA3` (backup key)

## Network

To check for updates and download them, the program needs `github.com` and `release-assets.githubusercontent.com` (HTTPS). You can switch the check off in **Settings → Check for updates at start**.

## Third-party software

The installer contains [FFmpeg](https://ffmpeg.org) (GPL v3), [Deno](https://deno.com) (MIT), [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [Qt / PySide6](https://www.qt.io/qt-for-python) (LGPL v3) and [Python](https://www.python.org) (PSF). The description of each release links to the FFmpeg source code.
