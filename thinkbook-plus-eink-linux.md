# Lenovo ThinkBook Plus Gen 1 — E Ink lid display on Linux

**Machine:** Lenovo ThinkBook Plus (type **20TG**, 2020)
**OS:** CachyOS (Arch-based), kernel 7.3.8
**Date:** 2026-12-08

---

## 1. Summary

The laptop is a **ThinkBook Plus Gen 1 (20TG)**. Its lid contains a **10.8″, 1920×1080, 16-level grayscale E Ink panel** driven by an **ITE IT8951** timing controller over USB.

Linux does not expose this panel as a normal monitor (no DRM connector, no framebuffer). However, the IT8951 protocol is documented and the panel works with the open-source driver:

- **thinkbook-eink** — https://github.com/LizardKing00/thinkbook-eink
- **rust-it8951** (USB protocol library) — https://github.com/faassen/rust-it8951

Everything below was installed and verified on this machine.

---

## 2. Hardware identification

Commands used:

```bash
cat /sys/class/dmi/id/product_name          # 20TG
cat /sys/class/dmi/id/product_version       # Lenovo ThinkBook Plus
lsusb | grep -i 8951                        # 048d:8951 ITE T-CON
```

Controller info reported by the driver:

```
Vendor:     Generic
Product:    Storage RamDisc
Revision:   1.00
Resolution: 1920x1080
Firmware:   v65538
```

The USB device presents four interfaces:

| Interface | Purpose |
|---|---|
| 0 | Vendor-specific bulk IN/OUT — IT8951 display commands (SCSI-over-USB) |
| 1 | HID — extra buttons / controls |
| 2 | HID boot keyboard + touchpad/mouse (pass-through) |
| 3 | HID touch/pen digitizer (`INPUT_PROP_DIRECT`) |

The e-ink panel is **not** listed under `/sys/class/drm`; only the internal eDP panel and DP/HDMI outputs are.

---

## 3. What was installed

### Binaries

Installed to `/usr/local/bin/`:

| Command | What it does |
|---|---|
| `eink-info` | Prints controller/firmware/resolution info |
| `setbackside <image>` | Shows an image (JPEG/PNG/BMP/WebP/TIFF); auto-resize/crop/grayscale |
| `eink-clock` | Large HH:MM clock, updates once per minute |
| `eink-server` | System/Nextcloud dashboard (optional; not enabled) |
| `eink-meme-cycle` | Internal helper used by the meme timer |

### Source

```
~/src/thinkbook-eink     # driver + CLI tools (our build)
~/src/rust-it8951        # path dependency required by Cargo.toml
```

Build artifacts:

```
~/src/thinkbook-eink/target/release/
```

### Permissions (udev)

`/etc/udev/rules.d/99-thinkbook-eink.rules`:

```udev
# Lenovo ThinkBook Plus Gen 1 E-ink lid display (ITE IT8951 controller)
SUBSYSTEM=="usb", ATTRS{idVendor}=="048d", ATTRS{idProduct}=="8951", MODE="0660", GROUP="wheel"
```

The user `altan` is in `wheel`, so the display is writable without `sudo`.

> Note: Arch/CachyOS has no `plugdev` group (the upstream installer assumes Ubuntu). That is why this rule uses `wheel` and why `~/src/thinkbook-eink/install-arch.sh` was used instead of `install.sh`.

### Rust

A minimal rustup toolchain was installed in `~/.cargo` to build the driver. If it is not wanted, remove it with:

```bash
rustup self uninstall
```

The compiled binaries stay installed. A normal system-wide Rust package also builds the project fine.

---

## 4. Everyday usage

```bash
eink-info                            # verify the panel is detected
setbackside ~/Pictures/photo.jpg     # put an image on the lid
eink-clock                           # live clock (Ctrl+C leaves the last frame)
eink-server                          # dashboard (optional)
```

Accepted image formats: JPEG, PNG, BMP, WebP, TIFF. Images are resized/cropped to 1920×1080 and converted to grayscale.

The E Ink panel is **non-volatile**: the last image stays visible after shutdown, suspend, or reboot.

---

## 5. Configuration

Optional config file: `/etc/thinkbook-eink/server.toml`

**This machine is configured with `flip = true`** because the lid panel is viewed from the back/upside-down relative to the internal screen.

```toml
# Rotate the image 180 degrees if the lid is viewed upside down.
flip = true

# Used by eink-clock / eink-server only.
theme = "light"   # or "dark" (default)
```

Create it with:

```bash
sudo mkdir -p /etc/thinkbook-eink
sudo nano /etc/thinkbook-eink/server.toml
```

`setbackside` and `eink-meme-cycle` respect `flip`; `eink-clock` and `eink-server` respect both `flip` and `theme`.

---

## 6. Brainrot meme slideshow

### Image folder

```
~/Pictures/eink-memes/
├── 01-Leo-Gelato-Chitarro-made-by-me.png
├── 02-Whalanino-Whalala-Azulino-Whalalero.png
├── ...
├── 17-is-this-tuff.png
└── CREDITS.txt
```

- 17 static, SFW images from `r/ItalianBrainrot` and `r/brainrot`, fetched via `meme-api.com`.
- Source links and authors are recorded in `CREDITS.txt`.
- To add memes, just drop `.png` / `.jpg` / `.jpeg` / `.webp` / `.bmp` files into the folder.
- To remove one, delete the file. The rotation adapts automatically.

### How the rotation works

`/usr/local/bin/eink-meme-cycle`:

1. Lists the images in `~/Pictures/eink-memes` in sorted order.
2. Reads the next index from `~/.local/state/eink-meme-index`.
3. Shows that image with `setbackside`.
4. Writes the following index back to the state file.

This gives a deterministic full cycle with no repeats until every image has been shown once.

### systemd units

`/etc/systemd/system/eink-meme.service` — oneshot job:

```ini
[Unit]
Description=Show a rotating brainrot meme on the ThinkBook Plus E-ink lid
After=multi-user.target
ConditionPathExists=/home/altan/Pictures/eink-memes

[Service]
Type=oneshot
User=altan
Group=wheel
Environment=HOME=/home/altan
ExecStart=/usr/local/bin/eink-meme-cycle
TimeoutStartSec=120
Nice=10
```

`/etc/systemd/system/eink-meme.timer` — every 4 minutes, first run 2 minutes after boot:

```ini
[Unit]
Description=Rotate brainrot memes on the ThinkBook Plus E-ink lid

[Timer]
OnBootSec=2min
OnUnitActiveSec=4min
AccuracySec=30s
Unit=eink-meme.service

[Install]
WantedBy=timers.target
```

The timer is **enabled** and **active**, so it starts automatically after every reboot (no login required).

**Verified on 2026-12-08 at 18:21:** the first service run displayed image 01 (`Leo-Gelato-Chitarro`), wrote index `1` to the state file, and the timer scheduled the next run for 18:25. The panel showed the memes correctly at 1920×1080.

### Controlling it

```bash
# Status
systemctl status eink-meme.timer
systemctl status eink-meme.service

# Show the next image immediately
sudo systemctl start eink-meme.service
# or, as your user:
/usr/local/bin/eink-meme-cycle

# Pause / resume the automatic rotation
sudo systemctl stop eink-meme.timer
sudo systemctl start eink-meme.timer

# Follow the log
journalctl -u eink-meme.service -f

# Change the interval (e.g. 10 minutes)
sudo systemctl edit --full eink-meme.timer   # edit OnUnitActiveSec=10min
sudo systemctl daemon-reload
sudo systemctl restart eink-meme.timer

# Disable the slideshow completely
sudo systemctl disable --now eink-meme.timer
```

The rotation state is stored in:

```
~/.local/state/eink-meme-index
```

Delete that file to restart the cycle at image 01.

---

## 7. Reboot behaviour

After a reboot:

1. systemd starts `eink-meme.timer`.
2. `OnBootSec=2min` triggers `eink-meme.service` once the USB device and udev permissions are ready.
3. Every `OnUnitActiveSec=4min`, the next meme is displayed.
4. Because the service runs as `altan:wheel`, it can open `/dev/bus/usb/...` without root.

The last image also remains on the panel while the machine is off.

Verify after a reboot with:

```bash
systemctl list-timers eink-meme.timer
journalctl -u eink-meme.service -n 20 --no-pager
```

---

## 8. Troubleshooting

### `Access denied (insufficient permissions)`

```bash
ls -l /dev/bus/usb/*/*      # find the 048d:8951 device
```

Expected:

```
crw-rw---- 1 root wheel ... 
```

If it is still `root:root 0664`:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --action=change --subsystem-match=usb
```

Then confirm you are in `wheel`:

```bash
id
```

A reboot always re-applies the rule.

### Image is upside down

Set `flip = true` in `/etc/thinkbook-eink/server.toml` (see section 5).

### Rotation is not running

```bash
systemctl status eink-meme.timer
systemctl list-timers eink-meme.timer
journalctl -u eink-meme.service -n 50 --no-pager
```

Common causes: image folder missing, no supported images, or the USB device not yet present at boot. The next 4-minute tick retries automatically.

### Image has ghosting / looks washed out

`setbackside` uses a full GC16 refresh, which is the highest-quality mode but flashes. Very frequent updates accelerate E Ink wear. If you want slower rotation, raise `OnUnitActiveSec` to 10–30 minutes.

---

## 9. Limitations

- **Not a second monitor.** The panel is not a DRM/KMS output, so Wayland/X11 cannot use it as an extended desktop or mirror. Content must be pushed as static frames.
- **Static images only.** Full-screen refreshes take well under a second, but this is not suitable for video or smooth animation.
- **Touch/pen mismatch.** The lid digitizer is detected as an absolute input device, but because the panel is not a mapped display output, touch coordinates do not correspond to it. It can move the cursor on the main screen; disable/ignore the device if that is annoying.
- **Third-party support.** Lenovo only shipped a Windows e-ink application. The Linux driver is MIT-licensed community work and may break on BIOS/firmware changes.
- **Meme images:** fetched from Reddit for personal/offline use; attribution is in `CREDITS.txt`.

---

## 10. Rebuilding from source

```bash
cd ~/src/thinkbook-eink
cargo build --release
```

Important: `Cargo.toml` references the sibling checkout:

```toml
rust-it8951 = { path = "../rust-it8951" }
```

So keep this layout:

```
~/src/thinkbook-eink
~/src/rust-it8951
```

Reinstall the binaries:

```bash
sudo install -m755 target/release/{setbackside,eink-clock,eink-info,eink-server} /usr/local/bin/
```

The full Arch/CachyOS installer used here is `~/src/thinkbook-eink/install-arch.sh`. It installs the four original binaries plus the udev rule.

To update the meme helper after editing it:

```bash
sudo install -m755 ~/src/thinkbook-eink/eink-meme-cycle /usr/local/bin/eink-meme-cycle
```

---

## 11. Sources

- Driver: https://github.com/LizardKing00/thinkbook-eink
- IT8951 USB library: https://github.com/faassen/rust-it8951
- ITE IT8951 documentation / Waveshare IT8951 controllers
- Meme API: https://meme-api.com
- Subreddits: `r/ItalianBrainrot`, `r/brainrot`

---

## 12. Quick reference

```bash
eink-info
setbackside ~/Pictures/eink-memes/01-Leo-Gelato-Chitarro-made-by-me.png
eink-clock
sudo systemctl start eink-meme.service
systemctl list-timers eink-meme.timer
journalctl -u eink-meme.service -f
```
