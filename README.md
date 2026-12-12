# Tokyo Xanadu eX+ — Native Android Port (ARM64)

[![Version](https://img.shields.io/badge/Version-1.0-amber.svg)](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%2010%2B%20(ARM64)-brightgreen.svg)](#system-requirements)
[![Graphics](https://img.shields.io/badge/Graphics-Vulkan%20%2F%20Custom%20Turnip%20Drivers-blue.svg)](#features)
[![Telegram](https://img.shields.io/badge/Telegram-Betax24%20Updates-2CA5E0?logo=telegram)](https://t.me/betax2)

A native ARM64 Android port of **Tokyo Xanadu eX+** featuring hardware-accelerated Vulkan rendering, custom Adreno/Turnip GPU driver support, 60 FPS video/gameplay support, a full-storage folder browser, and built-in ZIP save backup and restore.

> **Join the Betax24 Telegram Channel for new ports, performance patches, and updates:**  
> 👉 **[https://t.me/betax2](https://t.me/betax2)**

---

## Screenshots

<!-- Replace the links below with your uploaded GitHub image URLs -->
| Main Launcher | In-Game Gameplay |
| :---: | :---: |
| ![Launcher Menu](https://via.placeholder.com/640x360?text=Upload+Launcher+Screenshot) | ![In-Game Gameplay](https://via.placeholder.com/640x360?text=Upload+Gameplay+Screenshot) |
| *Custom launcher with driver, resolution & save controls* | *Running natively on Android with Vulkan rendering* |

---

## Features

- **Native ARM64 Execution & Vulkan Renderer:** High-performance native runtime with configurable render resolution, async Vulkan pipeline compilation, and 60 FPS support.
- **Custom GPU Driver Loader:** Load custom Mesa Turnip / Adreno Vulkan drivers directly from storage without root.
- **Full-Storage Folder Browser:** Built-in file browser supporting **Main Internal Storage** and **SD Cards**—place your game data folder anywhere on your device.
- **One-Tap Setup:** Automatically detects `Tokyo Xanadu eX+.romfs` and unpacks the `spv.zip` Vulkan shader cache on first launch.
- **Complete Save Management:**
  - **Export Save ZIP:** Save a portable `.zip` backup directly to `Download/` or any folder on internal storage/SD card.
  - **Import Save ZIP:** Import saves from `.zip` archives (compatible with native backups, yuzu, Ryujinx, JKSV, EdiZon, and Checkpoint layouts).
  - **Local Backup & Restore:** One-tap on-device save snapshots before restoring or testing saves.
- **Customizable Controls:** Adjustable on-screen gamepad scale, vertical raise, edge inset, ABXY button swap, rumble gain, and full external Bluetooth/USB controller support.

---

## System Requirements

- **OS:** Android 10 (API 29) or newer (64-bit ARMv8-A only)
- **SoC / GPU:** Snapdragon 700/800 series or newer recommended (Vulkan 1.1+ required; Adreno GPUs support custom Turnip drivers)
- **RAM:** 6 GB minimum (8 GB+ recommended)
- **Storage:** ~8 GB free space for extracted game data and shader cache

---

## Installation Guide

1. **Install the App:** Download **`TokyoXanaduEXPlus-Port-v1.0.apk`** (~18 MB) from the **[Releases](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)** page and install it.
2. **Extract the Data Bundle:** Download **`TokyoXanaduEXPlus.zip`** (~6.8 GB) and extract it anywhere on your device's internal storage or SD card so the extracted **`TokyoXanaduEXPlus`** folder contains both **`Tokyo Xanadu eX+.romfs`** and **`spv.zip`**.
3. **Select Folder & Play:** Open the app, grant **All Files Access** when prompted, browse to and select the **`TokyoXanaduEXPlus`** folder, and tap **USE THIS FOLDER**—the game will automatically load the data, unpack the shaders, and start.

---

## Save Management (Export & Import)

- **Exporting Saves:** Open **SAVES → EXPORT SAVE ZIP**, choose `Download/` or any custom folder (you can also create a new folder inside the browser), and tap **EXPORT SAVE ZIP HERE**.
- **Importing Saves:** Open **SAVES → IMPORT SAVE ZIP**, browse to your `.zip` save file, and confirm restoration (your existing save is automatically backed up first).

---

## Community & Updates

- **Telegram Channel:** [https://t.me/betax2](https://t.me/betax2)
- **Bug Reports & Device Compatibility:** Open an issue in the **[Issues](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/issues)** tab with your device model, Android version, GPU/driver used, and a brief description.

---

## Disclaimer

This repository hosts the Android launcher/runtime wrapper and documentation only. No copyrighted game assets, ROMs, or proprietary files are distributed in this Git repository. Users must supply their own legally obtained copy of *Tokyo Xanadu eX+*.
