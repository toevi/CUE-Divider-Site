# CUE Divider

Splits one-file album images with a CUE sheet into separate FLAC tracks. Cuts are exact to the sample, and every
track is read back and compared with the original. FLAC, WAV, APE and WavPack in, FLAC out. Free, offline, no ads.

Website: <https://toevi.github.io/CUE-Divider-Site/> ([po polsku](https://toevi.github.io/CUE-Divider-Site/pl.html))

![CUE Divider window with an album, its tracks and cover](screenshots/en/1-album.png)

## Get it

| Platform | Where |
|---|---|
| **Windows 11** (x64) | [![Get it from the Microsoft Store](https://img.shields.io/badge/Microsoft_Store-get_it-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NPGD35441F4) |
| **Linux** (amd64, `.deb`) | [![Download from GitHub Releases](https://img.shields.io/badge/GitHub_Releases-download_.deb-2E9E5B?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/toevi/CUE-Divider-Linux-Releases/releases/latest) |

The Windows version is distributed **only through the Microsoft Store**, the Linux version **only through [its Releases page](https://github.com/toevi/CUE-Divider-Linux-Releases/releases) and APT repository**. A copy from anywhere else may have been altered.

## What it does

- Reads album images in FLAC, WAV, APE (Monkey's Audio) and WavPack, also high resolution and multichannel
- Reads CUE files and CUE sheets stored inside FLAC, APE and WavPack files
- Cuts to the exact sample and never changes the sound; writes FLAC in the same quality as the original
- Reads every track back and compares it with the original before it appears in the folder
- Fills in title, artist, album, year, genre, track number and cover, which you can correct first
- Handles many albums in one go, also from shared folders on your home network
- Never changes or deletes your original files

Want to try it without your own music? Download the [sample album](cue-divider-sample-album.zip) (2 MB, generated music, free to use).

## This repository

It holds the website only (GitHub Pages). The app's source code is not public.

- End User License Agreement: [Windows](legal/EULA_EN.txt) ([po polsku](legal/EULA_PL.txt)), [Linux](legal/linux/EULA_EN.txt) ([po polsku](legal/linux/EULA_PL.txt))
- [Privacy policy](https://toevi.github.io/CUE-Divider-Site/#privacy): the app collects nothing and works offline
- Third-party licences: [Windows](legal/third-party/), [Linux](legal/linux/third-party/)

## Contact

Tomasz Masłowski, <tomek.maselko@gmail.com>. When you report a problem, write which format the album is in and the
exact message the app shows. Attaching the `.cue` file helps. Please do not send music.

© 2026 Tomasz Masłowski
