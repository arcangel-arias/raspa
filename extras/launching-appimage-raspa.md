## Launching an AppImage on Raspberry Pi — Detailed Guide

### 1. Pick the Right Architecture

First, check your Pi's architecture:

```bash
uname -m
```

| Output              | AppImage you need              |
| ------------------- | ------------------------------ |
| `aarch64` / `arm64` | **aarch64** or **arm64** build |
| `armv7l`            | **armhf** build                |

An x86_64 AppImage **will not run** natively. If only an x86_64 version exists, you can try running it under [box64](https://github.com/ptitSeb/box64) (works best on 64-bit Pi 4/5), which transparently emulates x86_64 binaries.

### 2. Install FUSE Dependencies

Most AppImages need **FUSE 2** to mount themselves at runtime. On Raspberry Pi OS (Bookworm):

```bash
sudo apt update
sudo apt install fuse libfuse2
```

> **Note:** On newer Debian/Ubuntu-based systems (24.04+), the package is renamed to `libfuse2t64`. On Raspberry Pi OS Bookworm, `libfuse2` is still the correct name.

If you see the error `dlopen(): error loading libfuse.so.2`, this is the fix.

### 3. Make It Executable

```bash
cd ~/Downloads
chmod +x yourapp-arm64.AppImage
```

Or via the GUI: right-click the file → **Properties** → **Permissions** → check _Allow executing file as program_.

### 4. Launch It

```bash
./yourapp-arm64.AppImage
```

Run it from a terminal so you can see any error messages. If it launches from a file manager and shows nothing, the terminal will reveal what's missing.

### 5. Common Troubleshooting

| Symptom                                         | Fix                                                                                                                                                      |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dlopen(): error loading libfuse.so.2`          | `sudo apt install libfuse2`                                                                                                                              |
| `cannot execute binary file: Exec format error` | Wrong architecture — you downloaded an x86_64 or armhf AppImage on a 64-bit system (or vice versa)                                                       |
| App crashes silently on Bookworm                | Set locale to **UTF-8**: _Raspberry Pi Configuration → Localization → Character Set → UTF-8_, then reboot                                                |
| GPU/rendering issues                            | Add `--disable-gpu --no-sandbox` to the launch command                                                                                                   |
| Missing shared libraries                        | Run `ldd` on the extracted contents (`./yourapp.AppImage --appimage-extract`) to identify the missing `.so` file, then install the corresponding package |

### 6. Run Without FUSE (Fallback)

If FUSE is problematic, you can extract and run the AppImage without mounting:

```bash
./yourapp-arm64.AppImage --appimage-extract-and-run
```

This unpacks the contents to a temp directory and runs the binary directly — no FUSE needed.

### 7. Autostart at Boot (Systemd User Service)

Create `~/.config/systemd/user/myapp.service`:

```ini
[Unit]
Description=My App
After=graphical.target
Wants=graphical.target

[Service]
Type=simple
Environment=DISPLAY=:0
ExecStart=/home/pi/Downloads/yourapp-arm64.AppImage
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Then enable it:

```bash
systemctl --user daemon-reload
systemctl --user enable myapp
systemctl --user start myapp
```

To make it survive logout, also enable lingering:

```bash
sudo loginctl enable-linger pi
```

### 8. Organise Your AppImages

A good convention is to keep them in a dedicated folder (e.g. `~/AppImages`) with a version-free name, and create a `.desktop` file in `~/.local/share/applications/` so they appear in the application menu.
