# Unraid LincStation N1 LED Controller

A lightweight, native Unraid plugin for controlling the front-panel status LEDs and RGB light strip on the **LincPlus LincStation N1** (Intel Celeron N5105) directly over SMBus/I2C (`i2c-i801`, chip `0x26`)—bypassing incompatible or frozen vendor daemons.

## Features
- **Dedicated Unraid WebUI:** Accessible under **Settings → User Utilities → LincStation N1 LED**.
- **Hardware-Aware Front Panel:** Automatically lights up solid white LEDs only for active Network (`eth0`) and populated SATA/NVMe bays, keeping empty slots dark.
- **Custom RGB Breathing Loops:** Supports ordered multi-color hex lists, brightness scaling (`0–255`), and adjustable cycle timing.

## Prerequisites
1. **`i2c-tools`** installed on Unraid (via `/boot/extra` or NerdTools).
2. **`acpi_enforce_resources=lax`** appended to your Unraid Syslinux boot parameters (**Main → Flash → Syslinux Configuration**) so the kernel exposes the Intel SMBus.

## Installation
1. Open Unraid WebUI → **Plugins** → **Install Plugin**.
2. Paste the raw `.plg` URL:
   `https://raw.githubusercontent.com/JhayceFrancis/unraid-lincstation-n1-led-plugin/main/lincstation-n1-led.plg`
3. Click **Install**.

## Credits & Acknowledgements
This plugin builds directly upon the I2C register mapping and community reverse-engineering work from:
- **BigBobDalton** (`LincStation-N1-TrueNAS-LED`) — Hardware I2C workaround concepts.
- **mluisbrown** — LincStation N1 Unraid LED documentation and files.
- **ffalt** (`led_control.md` Gist) — Detailed `0x26` I2C register documentation for the LED bar and front-panel switches.
- **tsew / fmiguelmmartins** (`lincstation_leds`) — Community LED and reset service fixes for LincStation N1.

## License
Distributed under the **GNU General Public License v3.0 (GPL-3.0)**. See `LICENSE` for details.
