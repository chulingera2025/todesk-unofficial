# todesk-unofficial

Unofficial Arch Linux package for ToDesk (remote control and teamwork software), packaged from the latest upstream Debian release for both `x86_64` and `aarch64`.

## Upstream and Credits

This package is an unofficial continuation and fork of the AUR package [todesk-bin](https://aur.archlinux.org/packages/todesk-bin) previously maintained by `yjun` and `witt`. It tracks and packages the latest upstream releases from [ToDesk](https://www.todesk.com/).

## Current Status and AUR Notice

New user registration on the Arch User Repository (AUR) is currently suspended by the Arch Linux infrastructure team due to spam prevention measures. As a result, this package cannot be published directly to AUR at this moment.

However, the package is fully functional and can be cloned, built, and installed locally via Git and `makepkg` or your preferred AUR helper.

## Prerequisites

Ensure base development tools and Git are installed on your Arch Linux system:

```bash
sudo pacman -S --needed base-devel git
```

## Installation

### Method 1: Local Build with makepkg (Recommended)

1. Clone this repository (or navigate to your local checkout):

   ```bash
   git clone https://github.com/chulingera2025/todesk-unofficial.git
   cd todesk-unofficial
   ```

2. Build and install the package with dependencies:

   ```bash
   makepkg -si
   ```

   Alternatively, to build without auto-installing:

   ```bash
   makepkg -Cfs
   sudo pacman -U ./todesk-unofficial-*.pkg.tar.zst
   ```

   *Note: If `todesk` or `todesk-bin` is already installed, `pacman` will detect the conflict and prompt you to replace it. Enter `y` to proceed.*

### Method 2: Using an AUR Helper (Local Directory)

If you use `yay` or `paru`, you can install directly from the local directory:

```bash
cd todesk-unofficial
yay -Bi .
# or
paru -Bi .
```

## Usage

### 1. Enable and Start the Background Daemon

ToDesk requires its background daemon service (`todeskd.service`) to be active before the client can connect:

```bash
sudo systemctl start todeskd.service
```

Enable the service to start automatically on system boot:

```bash
sudo systemctl enable todeskd.service
```

Check the service status:

```bash
systemctl status todeskd.service
```

### 2. Launch the Application

You can launch ToDesk from your desktop application launcher (under Network / Internet) or from the terminal:

```bash
todesk
```

If you encounter display backend or hardware acceleration issues, run with explicit X11 and VA-API parameters:

```bash
env LIBVA_DRIVER_NAME=iHD LIBVA_DRIVERS_PATH=/opt/todesk/bin GDK_BACKEND=x11 /opt/todesk/bin/ToDesk
```

## Package Details

- **Package Name**: `todesk-unofficial`
- **Supported Architectures**: `x86_64`, `aarch64`
- **Provides**: `todesk`
- **Conflicts**: `todesk`, `todesk-bin`, `todesk-appimage`
- **Runtime Dependencies**:
  - `gtk3`
  - `libappindicator-gtk3`
  - `libpulse` (audio support)
  - `libxtst` (input injection for remote control)
  - `nss` (network security and cryptography)
  - `noto-fonts-cjk` (CJK character display)

### Bundled Fallback Libraries

Since ToDesk 5.x the upstream deb ships fallback copies of the libraries the
client links against in `/opt/todesk/lib`:

- `libxcb-keysyms.so.1`, `libxcb-icccm.so.4`, `libxcb-xkb.so.1`, `libxcb-util.so.1`
- `libpipewire-0.3.so.0`

The binaries resolve them through `RPATH=$ORIGIN` (`/opt/todesk/bin`), so the
install script symlinks a bundled copy into `bin/` only when the system does
not already provide the same library for the same ELF architecture. This keeps
the package working on minimal systems without overriding distribution
libraries, and it is why `xcb-util`, `xcb-util-wm` and `xcb-util-keysyms` are
no longer hard dependencies.

## Wayland Considerations

Since ToDesk 5.2.3.0 the Linux client supports screen capture under Wayland
sessions (GNOME/KDE, Ubuntu, Fedora, Kylin and UOS) through the desktop portal
and PipeWire. The packaged launcher still exports `GDK_BACKEND=x11`, so the
client itself starts through Xwayland; screen capture of native Wayland windows
is handled by the portal-based capture path, and remote input injection works
on both X11 and Wayland sessions. If a connection shows a black screen, verify
that the portal implementation (`xdg-desktop-portal` plus the desktop-specific
backend) and PipeWire are running on the controlled machine.

## License

This package repackages proprietary software. The upstream license agreement is installed to `/usr/share/licenses/todesk-unofficial/license.html`.
