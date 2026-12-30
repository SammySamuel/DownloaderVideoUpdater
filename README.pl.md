[English](README.md) | **Polski**

# DownloaderVideo: wydania

W tym repozytorium są tylko instalatory DownloaderVideo, programu dla Windows do pobierania filmów z YouTube, X i innych stron.

## Instalacja

1. Pobierz `DownloaderVideo-Setup-<wersja>.exe` z [najnowszego wydania](https://github.com/SammySamuel/DownloaderVideoUpdater/releases/latest).
2. Uruchom go. Windows może pokazać „Nieznany wydawca”: certyfikat jest własny, nie kupiony od firmy.

Od wersji 3.1.0.0 program sam proponuje nowsze wersje. Instaluje je tylko po Twojej zgodzie i tylko wtedy, gdy są podpisane kluczem autora.

## Ręczne sprawdzenie instalatora

```powershell
(Get-AuthenticodeSignature .\DownloaderVideo-Setup-3.1.0.0.exe).SignerCertificate.Thumbprint
```

Wynik musi być jednym z tych dwóch:

- `956452E1C78F3423D5FAD0B0A366D305CD63DE02` (klucz główny)
- `8A73C933C51AB9299CCB5DDD7B5ABE5E265EECA3` (klucz zapasowy)

## Sieć

Do sprawdzania i pobierania aktualizacji program potrzebuje `github.com` i `release-assets.githubusercontent.com` (HTTPS). Sprawdzanie można wyłączyć: **Ustawienia → Sprawdzaj aktualizacje przy starcie**.

## Oprogramowanie innych autorów

Instalator zawiera [FFmpeg](https://ffmpeg.org) (GPL v3), [Deno](https://deno.com) (MIT), [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [Qt / PySide6](https://www.qt.io/qt-for-python) (LGPL v3) i [Python](https://www.python.org) (PSF). Opis każdego wydania ma link do kodu źródłowego FFmpeg.
