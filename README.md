# Tokyo Xanadu eX+ — Native Android Port (ARM64)

[![Version](https://img.shields.io/badge/Version-1.0-amber.svg)](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%2010%2B%20(ARM64)-brightgreen.svg)](#system-requirements)
[![Graphics](https://img.shields.io/badge/Graphics-Vulkan%20%2F%20Custom%20Turnip%20Drivers-blue.svg)](#graphics--custom-gpu-driver-manager)
[![Telegram](https://img.shields.io/badge/Telegram-Betax24%20Updates-2CA5E0?logo=telegram)](https://t.me/betax2)

A native 64-bit ARM (`arm64-v8a`) Android port of **Nintendo Switch version Tokyo Xanadu eX+** featuring hardware-accelerated Vulkan rendering, custom Mesa Turnip / Adreno GPU driver injection, an interactive drag-and-drop touch layout editor, a live draggable performance OSD, and portable ZIP save export/import.

> **Join the Betax24 Telegram Channel for new ports, performance updates, and data links:**  
> 👉 **[https://t.me/betax2](https://t.me/betax2)**

---

## Screenshots

<!-- Replace the placeholder links below with your uploaded GitHub screenshot URLs -->
| Main Launcher | Settings & Driver Manager | In-Game Gameplay |
| :---: | :---: | :---: |
| ![Launcher Menu](<img width="2408" height="1080" alt="Screenshot_20261210_233447" src="https://github.com/user-attachments/assets/e3d545be-af40-491e-acbe-94a58afef6ac" />)
 | ![In-Game Gameplay](https://via.placeholder.com/640x360?text=Gameplay+Screenshot) |
| *Custom launcher with quick play, saves & folder browser* | *Resolution, Vulkan & custom Turnip driver controls* | *Native Vulkan rendering with customizable controls & OSD* |

---

## Features

### Graphics & Custom GPU Driver Manager
- **Native ARM64 & Vulkan Renderer:** Runs natively on 64-bit ARM devices (`arm64-v8a`) with immersive edge-to-edge fullscreen and display-cutout safe-area support.
- **Selectable Render Resolution:** Switch between **Auto**, **540p**, **720p**, **900p**, and **1080p** rendering targets.
- **Console / Handheld Mode:** Toggle between **Handheld** and **Docked (Console)** rendering profiles.
- **Vulkan Shader & Sync Controls:** Includes asynchronous shader pipeline compilation (**Fast Shader Loading**) to reduce stutter and configurable **Display Sync** presentation timing.
- **Custom Turnip / Adreno Driver Loader (`adrenotools`):**
  - Import custom Mesa Turnip `.zip` drivers directly from storage without root (validates `meta.json`/`metadata.json`, minimum Android API, and ARM64 ELF binaries).
  - **Automatic Fallback Protection:** Tracks driver startup health and automatically falls back to the stock system Vulkan driver if an incompatible custom driver fails to initialize.

### Real-Time Performance OSD & System Telemetry
- **Draggable In-Game Performance Overlay:** Toggleable floating HUD displaying live **FPS** (color-coded for ≥30 FPS), **App CPU %**, **GPU %** (via Qualcomm KGSL hardware counters or Vulkan GPU busy timers), **Battery Temperature (°C)**, and **Android Thermal Status**.
- **Persistent Custom Positioning:** Drag the OSD grip handle anywhere on screen—its position is saved automatically and can be reset anytime from the launcher.
- **Built-In FPS Limiter & Device Monitor:** Configure frame-rate caps and inspect live available/total RAM and thermal status directly in **Settings → System**.

### Touch Controls, Visual Layout Editor & Gamepad Support
- **Visual Drag-and-Drop Touch Layout Editor:** Pause the game anytime to drag and reposition all **12 control groups** (`Movement Stick`, `D-pad`, `ABXY`, `L`, `ZL`, `R`, `ZR`, `L3`, `R3`, `Minus`, `Plus`, and `Pause`) with real-time overlap collision prevention, plus one-tap **Save**, **Reset**, and **Cancel**.
- **Full On-Screen Gamepad Tuning:**
  - Adjust **Control Opacity** (`35%` to `100%`), **Pad Scale**, **Edge Inset**, and **Vertical Raise**.
  - Tune **Camera Sensitivity** (`0.75x`–`1.5x`), **Camera Dead Zone** (`0.04`–`0.16`), and **Invert X / Invert Y** axes.
  - Toggle individual **D-pad** and **L3 / R3** visibility, swap **ABXY** layout, customize **Rumble / Vibration Gain**, and use phone accelerometer shake detection.
- **Plug-and-Play Physical Controllers:** Automatically detects Bluetooth and USB controllers, hides the on-screen touch controls while a physical gamepad is active, and supports full controller navigation inside the in-game pause menu (`≡`).

### Storage Browser & Portable Save Management
- **Full-Storage Folder Browser:** Browse both **Main Internal Storage** and external **SD Cards** to select your game folder from anywhere on the device.
- **Automatic First-Run Setup:** Automatically detects `Tokyo Xanadu eX+.romfs` and unpacks the `spv.zip` Vulkan shader cache on launch.
- **Export Save ZIP:** Export portable `.zip` save backups directly to `Download/` or any custom folder (with built-in **+ New Folder** creation).
- **Import Save ZIP:** Browse and restore `.zip` save files supporting native backups as well as **yuzu (and forks), Ryujinx, JKSV, EdiZon, and Checkpoint** save structures.
- **Safe Atomic Restore & Local Snapshots:** Automatically creates a local backup of your current save before restoring an imported ZIP or local snapshot.

---

## System Requirements

- **OS:** Android 10 (API 29) or newer (64-bit `arm64-v8a` only)
- **Processor / GPU:** Snapdragon 700 / 800 series or newer recommended (Vulkan 1.1+ required; Qualcomm Adreno GPUs support custom Turnip drivers)
- **RAM:** 6 GB minimum (8 GB+ recommended)
- **Storage:** ~8 GB free space for extracted game data and unpacked shader cache

---

## Installation Guide

1. **Install the APK:** Download **`TokyoXanaduEXPlus-Port-v1.0.apk`** (`~17.3 MB`) from the **[Releases](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)** page and install it on your Android device.
2. **Extract the Game Data Bundle:** Download **`TokyoXanaduEXPlus.zip`** (`~6.8 GB`, link available on **[Telegram](https://t.me/betax2)**) and extract it anywhere on your internal storage or SD card so the extracted **`TokyoXanaduEXPlus`** folder contains both **`Tokyo Xanadu eX+.romfs`** and **`spv.zip`**.
3. **Select Folder & Launch:** Open **Tokyo Xanadu eX+ Port**, grant **All Files Access** when prompted, navigate to the extracted **`TokyoXanaduEXPlus`** folder, and tap **SELECT GAME FOLDER AND PLAY**—the launcher will load the data, unpack shaders automatically, and boot the game.

---

## Community & Support

- **Telegram Channel:** [https://t.me/betax2](https://t.me/betax2)
- **Issues & Compatibility Reports:** Open an issue in the **[Issues](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/issues)** tab with your phone model, Android version, GPU/Turnip driver version, and steps to reproduce.

---

## Disclaimer

This repository contains the Android launcher/runtime wrapper and documentation only. No copyrighted game files, ROMs, or proprietary assets are hosted in this repository. Users must provide their
