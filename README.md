# MGWR App

Multiscale GWR in a web portal on your own computer, on the CPU with
[`mgwr`](https://github.com/pysal/mgwr) or on the GPU with GPU-MGWR. It runs every model of MGWR
3.0: GWR or MGWR; Gaussian, Poisson (with an offset) or binomial; adaptive bisquare or fixed
Gaussian kernel; projected or great-circle distances; golden section, interval search or a given
bandwidth; AICc, AIC, BIC or CV.

> **Pre-release, for the members of the group.** No licence has been chosen yet: please do not
> redistribute these files.

This repository holds the releases only; the source code is elsewhere.

## Download

Click the file for your computer in the newest version's row; no GitHub account is needed. Each
version's **release page** has all of its files, including the Python, C++ and R packages, and its
installation notes.

**Newest version: [b1.20261201.233625.498](https://github.com/sdscfsu/mgwr-app/releases/tag/b1.20261201.233625.498)**, published 2026-12-02.

| Version | Published | Windows | Linux | macOS | Everything |
|---|---|---|---|---|---|
| **b1.20261201.233625.498** (newest) | 2026-12-02 | [Download (.zip, 531 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-windows-x64.zip) | [Download (.tar.gz, 570 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-linux-x64.tar.gz) | [Download (.tar.gz, 119 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.233625.498/mgwr-app-b1.20261201.233625.498-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr-app/releases/tag/b1.20261201.233625.498) |
| b1.20261201.155323.490 | 2026-12-02 | [Download (.zip, 531 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-windows-x64.zip) | [Download (.tar.gz, 570 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-linux-x64.tar.gz) | [Download (.tar.gz, 118 MB)](https://github.com/sdscfsu/mgwr-app/releases/download/b1.20261201.155323.490/mgwr-app-b1.20261201.155323.490-macos-arm64.tar.gz) | [Release page](https://github.com/sdscfsu/mgwr-app/releases/tag/b1.20261201.155323.490) |

## Run

| Your computer | File | Unpack, then run |
|---|---|---|
| Windows 10 or 11, x64 | `mgwr-app-<version>-windows-x64.zip` | right-click → *Extract All*, then `mgwr-app\mgwr-app.exe` |
| Linux x64 (Ubuntu 22.04 or newer) | `mgwr-app-<version>-linux-x64.tar.gz` | `tar -xzf mgwr-app-*.tar.gz && ./mgwr-app/mgwr-app` |
| macOS 14 or newer, Apple Silicon | `mgwr-app-<version>-macos-arm64.tar.gz` | double-click to unpack, then see *macOS* below |

Nothing is installed. The program opens the portal in your browser at `http://127.0.0.1:8765`;
stop it with **Quit** in the portal's header.

### A GPU is optional

| Your computer | What you need |
|---|---|
| Mac with Apple Silicon (M1 or newer) | nothing: Metal is part of macOS |
| Windows with an NVIDIA GPU | the NVIDIA driver 527.41 or newer |
| Linux with an NVIDIA GPU | the NVIDIA driver 525.60 or newer |
| no NVIDIA GPU, or an Intel Mac | nothing: the CPU engine works, the GPU engine shows "unavailable" |

The CUDA Toolkit is never needed: the CUDA runtime and cuBLAS are inside the program.

### If your computer refuses to open it

The builds are not yet code-signed (Windows) or notarized (macOS), so the operating system may
warn you. On a computer you manage yourself:

- **Windows**: at "Windows protected your PC", click *More info*, then *Run anyway*. If Smart App
  Control blocks the program or its GPU library, turn it off under *Windows Security → App & browser
  control → Smart App Control settings* (on an up-to-date Windows 11 it can be turned back on).
- **macOS**: in Terminal, in the folder where you unpacked it, run
  `xattr -dr com.apple.quarantine mgwr-app`, then `./mgwr-app/mgwr-app`. No admin rights needed.
- **Linux**: nothing to do.

On a computer that your institution manages, its IT policy decides; please do not work around it.

## The packages

Each version also has the GPU-MGWR packages for Python (`mgwr_gpu-…whl`), C++ (`mgwr_gpu-…`) and
R (`mgwrgpu_…`) for each platform, and `georgia.csv` to check an installation. Its release page
says how to install and test them.

---

*This page is rewritten automatically each time a version is published.*
