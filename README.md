# Unraid LincStation N1 LED Controller

A native, self-contained Unraid plugin for controlling the front-panel status LEDs, power button, and RGB light strip on the **LincPlus LincStation N1** (Intel Celeron N5105) directly over Intel SMBus/I2C (`i2c-i801`, address `0x26`)—replacing broken or CPU-incompatible vendor binaries (`go_8130_led_linux`).

## Features
- **Independent Hardware Toggles:** Separately enable or disable the **Power Button LED** (Solid White, Solid Red, or Off), **Front-Panel Drive/Network Indicators** (Live Auto-Detect or Stealth Off), and **RGB Light Strip** (On/Off).
- **Flicker-Free Live Indicator Polling:** Dynamically detects active Ethernet (`eth*`), SATA (2 bays), and NVMe (4 slots) hardware on a configurable interval and only writes to the I2C bus when a state actually changes—no `/boot/config/go` workarounds required.
- **Visual Multi-Colour & Gradient Studio:** Add, remove, and reorder unlimited hex colours with HTML5 colour pickers, a live CSS gradient preview bar, and one-click mood palettes.
- **Lighting Mood Presets & Speed/Brightness Sliders:**
  - **Slow Changing Rainbow:** Smooth software RGB spectrum cycling with full speed control.
  - **Fading In & Out:** Uses the N1 hardware breathing engine while stepping through your custom colour list.
  - **Custom Gradient Flow:** Smoothly morphs continuously between every colour in your palette without turning off.
  - **Hardware Rainbow Cycle:** Delegates directly to the N1 chip's built-in rainbow mode (`0x02`).
  - **Static Rainbow / Static Custom Gradient / Solid Single Colour / Off.**
- **Zero-Hassle Dependency Bundling:** Automatically downloads, validates (`tar -tJf`), caches on flash, and installs `i2c-tools` if missing on your Unraid server.
- **Live Telemetry & Built-In Docs:** Displays daemon PID, detected SMBus, and active hardware counts alongside embedded Setup Guides, Hardware Disclaimer, and Credits inside **Settings → User Utilities → LincStation N1 LED**.

---

## Setup Guide

### Step 1: Enable SMBus Access in Unraid Syslinux
The Intel Celeron N5105 SMBus is hidden by default ACPI resource enforcement on Linux.
1. In the Unraid WebUI, navigate to **Main → Flash → Syslinux Configuration**.
2. Locate your default boot entry (`Unraid OS`) and append `acpi_enforce_resources=lax` to the `append` line:
   ```text
   append initrd=/bzroot acpi_enforce_resources=lax
3. Click **Apply** and **Reboot** your server.

### Step 2: Install the Plugin
- **Via Community Applications**: Search for LincStation N1 LED Controller in the Apps tab and click Install.

- **Manual Install**: Open Plugins → Install Plugin, paste the raw .plg URL, and click Install:
  ```text
  [https://raw.githubusercontent.com/JhayceFrancis/unraid-lincstation-n1-led-plugin/main/lincstation-n1-led.plg](https://raw.githubusercontent.com/JhayceFrancis/unraid-lincstation-n1-led-plugin/main/lincstation-n1-led.plg)

### Step 3: Customise Your Lights
1. Go to Settings → User Utilities → LincStation N1 LED.
2. Confirm Intel SMBus displays `i2c-0 (0x26)` (or your detected bus number) in the top status bar.
3. Configure your Power Button, Front Indicators, and RGB Mood/Palette, then click **Apply** & **Restart** LED Service.
```
Hardware Note (Single-Zone RGB): The LincStation N1 (0x26) microcontroller drives a single-zone RGB bar rather than individually addressable ARGB diodes. Animated moods (Slow Changing Rainbow, Custom Gradient Flow, Fading In & Out) smoothly transition across the full spectrum/palette over time, whereas static gradient/rainbow presets populate both hardware anchor registers (0x92–0x97) and display a steady blended tone.
```
---

## Troubleshooting
- **SMBus Not Detected**: Run `i2cdetect -l | grep -i smbus` in the Unraid terminal. If blank, `verify acpi_enforce_resources=lax` is present in `cat /proc/cmdline`.

- **Check Plugin Logs**: Run `grep lincstation-n1-led /var/log/syslog`.

- **Plugin Download Stalls on IPv6 Networks**: Add `prefer-family = IPv4` to `/etc/wgetrc` (or switch Unraid's network protocol to IPv4-only if you do not route IPv6 WAN traffic).

---

## Disclaimer
**Unofficial Community Software**: This plugin is an independent open-source project and is not affiliated with, endorsed by, or supported by LincPlus or Lime Technology (Unraid).

**Direct Hardware I2C Access**: This software writes directly to SMBus device address 0x26 on the LincPlus LincStation N1. Do not install or execute it on unrelated motherboards or NAS appliances.

**No Warranty**: Provided strictly **"AS IS"** under the GNU GPLv3 licence without warranty of any kind. Users assume all responsibility for hardware configuration and operation.

---

## Credits & Acknowledgements
Maintained by JhayceFrancis, built upon the hardware reverse-engineering and I2C register discoveries of:

BigBobDalton (LincStation-N1-TrueNAS-LED) — Direct I2C hardware bypass concepts.

mluisbrown — LincStation N1 Unraid LED documentation and recovery references.

ffalt (led_control.md Gist) — Detailed 0x26 I2C register mapping for the RGB bar and front-panel status bitmasks.

tsew / fmiguelmmartins (lincstation_leds) — Community LED and reset daemon fixes for LincStation N1.

---

## Licence
Distributed under the GNU General Public License v3.0 (GPL-3.0). See LICENSE for full terms.
