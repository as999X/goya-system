# goya-system

The system layer of **debian4goya**: what makes Debian 13 (armhf) run on the Samsung Galaxy Tab 3 Lite
(SM-T110, "goyawifi") with the 4.19 kernel. It is kept apart from the desktop
([touchwiz-next](https://github.com/as999X/touchwiz-next)) so it is easy to read, to port to another distribution, and
for other developers to update.

| File | What it does |
|---|---|
| `system/tabwiz-fixes` | **The fixes file**: every fix, each with SINCE / PROBLEM / CAUSE / FIX. New fixes go here only. |
| `system/goya-firmware` (+ .service) | Wi-Fi/Bluetooth firmware (Marvell 88W8777) taken from the tablet's own Android partitions at boot; the Wi-Fi driver bound again so it works at the first start. |
| `system/goya-drm-setup`, `62-goya-kms.rules`, `goya-mesa.sh`, `goya-session` | Display (mmp-drm) + GPU (GC1000, etnaviv) setup and the environment every session gets. |
| `system/goya-touch-calibrate`, `61-goya-touch.rules` | Touch screen (Zinitix) calibration. |
| `system/goya-zram`, `goya-perf`, `90-goya-perf.conf` | Memory (zram) and CPU/GPU settings for 512 MB. |
| `system/goya-camera-share` | The camera (marvell_ccic, read() only) copied to a v4l2loopback device for every program. |
| `system/goya-report` | A report of the start (boot, Wi-Fi, login) written to the boot partition. |
| `system/tabwiz-desktops`, `tabwiz-setup-helper`, `tabwiz-sys` | Install other desktops; helpers for the setup screen and Settings. |
| `system/tabwiz-update` | Brings the tablet up to date: Debian, this repository, then TouchWiz Next. |
| `system/tabwiz-expand` | Grows the system to the whole card at the first start. |
| `data/tabwiz-session` | Starts the desktop chosen on the login screen (Wayland or X11). |
| `data/phosh`, `49-tabwiz-power.rules`, `65-goya-backlight.rules`, `90-goya-render.sh` | Phosh power apps, polkit and udev rules, render settings. |

Installed paths: scripts in `/usr/local/sbin`, `goya-session` and `tabwiz-session` in `/usr/local/bin`, units in
`/etc/systemd/system`; this repository is kept on the card in `/usr/local/src/goya-system`.

Copyright (c) 2026 as999 (github.com/as999X), MIT License.
