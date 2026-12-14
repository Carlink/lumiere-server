# Lumiere Server

*[Leer en español](README.es.md)*

The server for **Lumiere**, a photo and video viewer for Mac, iPhone and iPad. Install it on the
computer or NAS that holds your photos and Lumiere can browse them fast, at home or away, without
uploading anything to a cloud: your photos go straight from your server to your devices.

This repository only holds the installers. **[Download the latest version](https://github.com/Carlink/lumiere-server/releases/latest)**.

## Pick yours

| Where your photos live | Download |
|---|---|
| Mac (Apple silicon, macOS 14 or later) | `Lumiere-Server-<version>.pkg` |
| Windows 10 or 11 (x64) | `Lumiere-Server-<version>-windows-x64-setup.exe` |
| Linux (x86_64, aarch64) | `.deb`, `.rpm`, or the `.tar.gz` for any distribution |
| Docker | `ghcr.io/carlink/lumiere-server` or `carliink/lumiere-server` on Docker Hub; `compose.yaml` in each release |
| Synology (DSM 7.2 or later) | `Lumiere-Server-<version>-synology-x86_64.spk` / `-aarch64.spk` |

None of them needs an administrator on a Mac or Windows: the server installs just for your user.
When it is done its page opens in your browser: give it a name, choose the folders to share, and
connect your devices by typing a **6-digit code** in Lumiere (Settings → Servers → Add Server).

**First launch.** The Mac and Windows installers aren't signed by a developer yet. On a Mac,
right-click → Open (on macOS 15 or later: System Settings → Privacy & Security → “Open Anyway”).
On Windows, “Windows protected your PC” → More info → Run anyway.

## Updating

The server checks here for a new version (when it starts, when you open its page, and when you
ask) and installs it with one click from its page or its icon. Versions 0.3.0 and earlier don't
find new ones by themselves: install the latest one by hand once.

## Uninstalling

- **Mac:** menu-bar icon → “Uninstall Lumiere Server…”. If the server's app is gone, use
  `Uninstall-Lumiere-Server.zip` (`Desinstalar-Lumiere-Server.zip` up to 0.5.0).
- **Windows:** Settings → Apps → Lumiere Server, or “Uninstall Lumiere Server…” in its icon.
- **Linux:** `sudo apt remove lumiere-server` (or `sudo dnf remove`); the `.tar.gz` one,
  `lumiere-server uninstall`.
- **Synology:** Package Center → Lumiere Server → Uninstall.

It asks before removing anything and can keep your settings. Your photos and videos are never touched.

## What it does and doesn't do

- It only **reads** the folders you choose. It never changes or deletes your photos. Adding,
  moving and renaming from Lumiere, and “Move to Trash”, exist only if you turn them on, and the
  Trash is that computer's own.
- Each device has its own key, which you can remove at any time, and Lumiere checks the server's
  identity on every connection.
- Your photos never pass through anyone else's servers.

## Checking a download

Every release has `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

Includes FFmpeg (LGPL 2.1 or later), unmodified, for thumbnails of some video formats; its license
and exact version are inside each package, and its source code is at <https://ffmpeg.org/releases/>.

© 2026 Carlos Castro & Claude
