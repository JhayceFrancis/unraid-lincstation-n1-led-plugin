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
