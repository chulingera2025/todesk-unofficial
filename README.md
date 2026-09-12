# todesk-unofficial

Unofficial Arch Linux package for ToDesk (remote control and teamwork software), packaged from the latest upstream x86_64 Debian release.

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

Start the service:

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
- **Supported Architecture**: `x86_64`
- **Provides**: `todesk`
- **Conflicts**: `todesk`, `todesk-bin`, `todesk-appimage`
- **Runtime Dependencies**:
  - `gtk3`
  - `libappindicator-gtk3`
  - `libpulse` (audio support)
  - `libxtst` (input injection for remote control)
  - `nss` (network security and cryptography)
  - `xcb-util`, `xcb-util-wm`, `xcb-util-keysyms` (X11 window and key symbols handling)
  - `noto-fonts-cjk` (CJK character display)

## Wayland Considerations

ToDesk upstream currently only provides native support for X11 sessions. Under Wayland sessions (such as GNOME Wayland, KDE Plasma Wayland, Sway, or Hyprland), the application will run via Xwayland using `GDK_BACKEND=x11`. Full remote desktop control capabilities (such as screen capture and remote input injection) may have limitations under pure Wayland compositors.

## License

This package repackages proprietary software. The upstream license agreement is installed to `/usr/share/licenses/todesk-unofficial/license.html`.
