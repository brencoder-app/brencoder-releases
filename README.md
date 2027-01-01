# BREncoder releases

Official downloads of **BREncoder**: capture, restore, mix, encode, stream, and author and burn BD, UHD BD
and DVD discs, in one app. Website: **https://brencoder.com**

> This repository holds release builds only. BREncoder's source code is not public.

## Download

Get the current version from the **[Releases page](../../releases)** (only the current release is listed):

| Platform | File |
|---|---|
| Windows 10/11 (64-bit), installer | `BREncoder-Windows-x64-Setup.exe` |
| macOS 15+ (Apple Silicon) | `BREncoder-macOS-AppleSilicon.dmg` |
| macOS 15+ (Intel Macs) | `BREncoder-macOS-Intel.dmg` |
| Linux (x86_64; Ubuntu 22.04+, Debian 12+, Fedora 41+, RHEL 10+), AppImage | `BREncoder-Linux-x86_64.zip` |
| Linux (Ubuntu 22.04+ / Debian 12+, x86_64), .deb | `BREncoder-Linux-amd64.deb` |
| Linux (Fedora 41+ / RHEL 10+, x86_64), .rpm | `BREncoder-Linux-x86_64.rpm` |
| Checksums | `SHA256SUMS.txt` |

## Documentation

- **[User Guide](https://brencoder.com/userguide/)**: every window, tab and option, in the order you see them.
- **[Known Issues](https://brencoder.com/userguide/known-issues/)**: what BREncoder doesn't do yet, and
  what to do instead.

Both are updated with each release.

## Requirements

BREncoder needs **FFmpeg**, which is free and open source, installed separately. Setup takes a few minutes; see
[Installing FFmpeg](https://brencoder.com/userguide/#installing-ffmpeg) in the User Guide.
BREncoder installs on Ubuntu 22.04+, Debian 12+, Fedora 41+ and RHEL 10+ (x86_64, glibc 2.35 or newer).
**Supported** (FFmpeg 8.0+ from the package manager): Windows 10 / 11, macOS 15+ (Homebrew; on Intel Macs it builds FFmpeg
from source, which can take a long time), Ubuntu 26.04+, Arch, Fedora 44+ with RPM Fusion free.
**Supported · static build**: other glibc 2.35+ Linux (Ubuntu 22.04-25.10, Mint 21 / 22, Debian 12 / 13,
Fedora 41-43, RHEL / Alma / Rocky 10, openSUSE Leap and Tumbleweed). It is our pinned BtbN GPL build (no nonfree parts), checked by SHA-256; GPU acceleration (VAAPI / NVENC / QSV) is best-effort on it, CPU encoding and discs are fully supported. Unsupported: systems older than glibc 2.35, or your own FFmpeg older than 8.0.

Features vary by computer: some need particular hardware or an operating system (for example RTX Video needs an
NVIDIA RTX card and Windows; AI Restore needs a Vulkan-capable graphics card). BREncoder shows only the options your
computer can use, so try the free trial first.

## Install

**Windows, installer:** run `BREncoder-Windows-x64-Setup.exe`. It installs for your user only (no administrator
prompt), adds a Start-menu entry, and can be removed in Settings → Apps. Your settings and license are kept.

**macOS:** use `BREncoder-macOS-AppleSilicon.dmg` on a Mac with an Apple M chip and `BREncoder-macOS-Intel.dmg` on an Intel Mac; Apple menu → **About This Mac** shows **Chip: Apple M…** or **Processor: Intel…**. Open the DMG and drag BREncoder to Applications.

**Linux:** unzip, then either run `BREncoder-x86_64.AppImage` directly, or run `./install_linux.sh` to add
BREncoder to your applications menu (`./install_linux.sh --uninstall` removes it).

**Linux, .deb (Ubuntu 22.04+ / Debian 12+):** `sudo apt install ./BREncoder-Linux-amd64.deb` (not `dpkg -i`,
which doesn't fetch what it needs). It installs to `/opt/brencoder`, adds the menu entry and opens `.bre` and
`.bredisc` files. `sudo apt remove brencoder` uninstalls it; your settings and license in `~/.local/share/brencoder` are kept
(to remove them too, run `brencoder --reset-settings --also-presets` first). To let VLC play the menus of BD-J
discs, also install a Java runtime and `libbluray-bdj` (`sudo apt install default-jre-headless libbluray-bdj`).

**Linux, .rpm (Fedora 41+ / RHEL 10+):** `sudo dnf install ./BREncoder-Linux-x86_64.rpm`. The same layout as the .deb
(`/opt/brencoder`, the menu entries, `.bre` / `.bredisc` files); `sudo dnf remove brencoder` uninstalls it and keeps
`~/.local/share/brencoder`. BREncoder's FFmpeg window then sets up FFmpeg:
from RPM Fusion free on Fedora 44+, or the static build on the others. BREncoder needs these
fuller builds for their H.264 and H.265 encoders, which Fedora's `ffmpeg-free` leaves out.

## Verify your download

```
sha256sum -c SHA256SUMS.txt                       # Linux
shasum -a 256 -c SHA256SUMS.txt                   # macOS
certutil -hashfile BREncoder-Windows-x64-Setup.exe SHA256   # Windows
```

## Licensing

The free trial has no time limit. Videos carry a watermark and stop at 10 minutes, and a few tools need a license.
A license removes these limits.

- Editions: Personal (1 computer, personal non-commercial use only), Professional (2 computers) and Studio
  (5 computers). All editions have the same features (what runs still depends on the computer, above).
- Licenses run for 30 days, 1 year or 5 years, or, where offered, Lifetime (for the current major version).
- No automatic renewal: nothing is billed again.
- Your time starts when you **first activate** your key, which must be within 12 months of purchase.
- To activate: **Settings → License → Enter Key**.
- Kickstarter backers get their key by email: https://www.kickstarter.com/projects/zjd/brencoder

Each download includes `LICENSE.txt` (Terms of Sale / End User License Agreement) and `THIRD_PARTY_NOTICES.txt`.
Details: https://brencoder.com

## Help

**Report a problem:** [open an issue](https://github.com/brencoder-app/brencoder-releases/issues/new/choose)
(free GitHub account; everything there is public).

---
Copyright © Zebadiah J. Drinkwater. BREncoder is a trademark of Zebadiah J. Drinkwater.
Blu-ray Disc™ is a trademark of the Blu-ray Disc Association. BREncoder is not affiliated with or endorsed by the
Blu-ray Disc Association.
