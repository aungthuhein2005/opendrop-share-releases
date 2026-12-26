# OpenDrop Share — Desktop & CLI Downloads

**OpenDrop Share** is a free, local-first peer-to-peer app for sharing files, text, and links directly between nearby devices over Wi-Fi or LAN. There are no accounts, no cloud servers, and no tracking.

This repository hosts the official **Windows**, **Linux**, and **command-line (CLI)** installers for OpenDrop Share. It contains release downloads only — no source code.

## Downloads

Get the latest release here:

**[Download the latest OpenDrop Share release](https://github.com/aungthuhein2005/opendrop-share-releases/releases/latest)**

| Platform | File |
| --- | --- |
| Windows desktop app (installer) | `OpenDrop_*_x64-setup.exe` |
| Windows desktop app (MSI) | `OpenDrop_*_x64_en-US.msi` |
| Linux desktop app (AppImage, any distro) | `OpenDrop_*_amd64.AppImage` |
| Linux desktop app (Debian / Ubuntu) | `OpenDrop_*_amd64.deb` |
| CLI — Windows x64 | `opendrop-cli-*-windows-x64.zip` |
| CLI — Linux x64 | `opendrop-cli-*-linux-x64.tar.gz` |
| CLI — macOS Apple Silicon (arm64) | `opendrop-cli-*-macos-arm64.tar.gz` |

Each download has a matching `*.sha256` file for checksum verification.

> **Note:** These builds are currently **unsigned**, so Windows SmartScreen and some Linux desktops may show a warning before the first launch.

## Quick install

### Windows

1. Download `OpenDrop_*_x64-setup.exe` (or the `.msi`) and run it.
2. If SmartScreen shows **"Windows protected your PC"**, click **More info**, then **Run anyway**.

### Linux (AppImage)

```bash
chmod +x OpenDrop_*_amd64.AppImage
./OpenDrop_*_amd64.AppImage
```

If the AppImage does not start, install FUSE (`sudo apt install libfuse2` on Ubuntu/Debian), or run it with `--appimage-extract-and-run`.

### Linux (Debian / Ubuntu .deb)

```bash
sudo apt install ./OpenDrop_*_amd64.deb
```

### CLI

Extract the archive, then run the `opendrop` binary from a terminal. Quick start notes are included inside each archive.

### Firewall

OpenDrop Share discovers and transfers over your local network. If devices cannot find each other, allow **TCP 47820** and **UDP 5353** on private networks.

## Verify your download (SHA-256)

Compare the checksum of the file you downloaded with the one in its `.sha256` file.

**Windows (PowerShell):**

```powershell
Get-FileHash .\OpenDrop_0.1.0_x64-setup.exe -Algorithm SHA256
```

**Linux:**

```bash
sha256sum -c OpenDrop_0.1.0_amd64.AppImage.sha256
```

**macOS:**

```bash
shasum -a 256 -c opendrop-cli-v0.1.0-macos-arm64.tar.gz.sha256
```

## Links

- Website: <https://open-share-website.vercel.app/>
- Privacy Policy: <https://open-share-website.vercel.app/privacy>
- Support: <https://open-share-website.vercel.app/support>
- Contact: [aungthuhein.ath05@gmail.com](mailto:aungthuhein.ath05@gmail.com)
