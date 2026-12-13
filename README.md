# Tokyo Xanadu eX+ — Native Android Port (ARM64)

[![Version](https://img.shields.io/badge/Version-1.1-amber.svg)](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%2010%2B%20(ARM64)-brightgreen.svg)](#system-requirements)
[![Graphics](https://img.shields.io/badge/Graphics-Vulkan%20%2F%20Adreno%2C%20Mali%20%26%20Xclipse%20Drivers-blue.svg)](#graphics--smart-gpu-driver-manager)
[![Telegram](https://img.shields.io/badge/Telegram-Betax24%20Updates-2CA5E0?logo=telegram)](https://t.me/betax2)

A native 64-bit ARM (`arm64-v8a`) Android port of **Nintendo Switch version Tokyo Xanadu eX+** featuring hardware-accelerated Vulkan rendering, a **Smart GPU Driver Manager** supporting **Adreno, Mali, and Samsung Xclipse** custom drivers, an interactive drag-and-drop touch layout editor, configurable touch control modes (`Auto`, `Always On`, `Off`), a live draggable performance OSD, and portable ZIP save export/import.

> **Join the Betax24 Telegram Channel for new ports, performance updates, data links, and bug/graphics issue reports:**  
> 👉 **[https://t.me/betax2](https://t.me/betax2)**

---

## Screenshots

| Main Launcher | In-Game Gameplay |
| :---: | :---: |
| ![Main Launcher](https://github.com/user-attachments/assets/e3d545be-af40-491e-acbe-94a58afef6ac) | ![In-Game Gameplay](https://github.com/user-attachments/assets/c6741de2-765b-43a3-bc29-3f0a6bd920ed) |
| *Custom launcher with quick play, saves & folder browser* | *Native Vulkan rendering with customizable controls & OSD* |

---

## What's New in v1.1

- **Smart GPU Driver Manager (Mali & Xclipse Support Added):** Automatic hardware detection (`/dev/mali0`, `/dev/kgsl-3d0`, `panfrost`/`panthor`, and `amdgpu`/`sgpu`) with custom driver import support for **Mali** (`MaliSX2` / `PanVK`), **Adreno** (`Turnip` / `Qualcomm`), and **Samsung Xclipse** (`RADV`) GPUs.
- **Touch Controls Visibility Modes (`Auto` / `Always On` / `Off`):** Choose whether on-screen controls auto-hide when a physical controller connects, stay always visible, or remain completely off—accessible from both **Settings → Controls** and the **in-game Quick Menu**.
- **Touchscreen Input & Focus Fixes:** Improved touch overlay focus restoration, gesture/inset handling, and external controller detection stability.
- **Expanded Mali GPU Telemetry:** Added live GPU utilization readout support for Mali `utilisation`, MediaTek GED, and ARM `devfreq` counters in the performance OSD.

---

## Features

### Graphics & Smart GPU Driver Manager
- **Native ARM64 & Vulkan Renderer:** Runs natively on 64-bit ARM devices (`arm64-v8a`) with immersive edge-to-edge fullscreen and display-cutout safe-area support.
- **Screen Modes:** Switch between **Original**, **Balanced fullscreen**, and **Standard fullscreen** scaling.
- **Selectable Render Resolution:** Switch between **Auto**, **540p**, **720p**, **900p**, and **1080p** scene rendering targets while keeping output and HUD crisp at 1080p.
- **Console / Handheld Mode:** Toggle between **Handheld** and **Docked (Console)** rendering profiles.
- **Vulkan Shader, Sync & Cache Controls:** Includes asynchronous shader pipeline compilation (**Fast Shader Loading**), configurable **Display Sync** presentation timing, and **Graphics Cache** memory management (**Automatic** or **Keep in memory**).
- **Smart GPU Driver Manager (Adreno, Mali & Samsung Xclipse):**
  - Automatically detects your device's GPU family and lets you import custom AdrenoTools `.zip` driver packages directly from storage without root (validates `meta.json`/`metadata.json`, minimum Android API, and ARM64 ELF binaries).
  - Supports **Turnip / Qualcomm** (Adreno), **MaliSX2 / PanVK** (Mali), and **RADV** (Samsung Xclipse) packages.
  - **Automatic Fallback Protection:** Tracks driver startup health and automatically falls back to the stock system Vulkan driver if an incompatible custom driver fails to initialize.

### Real-Time Performance OSD & System Telemetry
- **Draggable In-Game Performance Overlay:** Toggleable floating HUD displaying live **FPS** (color-coded for ≥30 FPS), **App CPU %**, **GPU %** (via Qualcomm KGSL, ARM Mali / MediaTek GED / devfreq counters, or Vulkan GPU busy timers), **Battery Percentage & Temperature (°C)**, and **Android Thermal Status**.
- **Persistent Custom Positioning:** Drag the OSD grip handle anywhere on screen—its position is saved automatically and can be reset anytime from **Settings → Performance**.
- **Built-In FPS Limiter & Device Monitor:** Cap frame rates (**Off**, **30 FPS**, **45 FPS**, **60 FPS**) live in-game or from the launcher, and inspect live available/total RAM and thermal status in **Settings → System**.

### Touch Controls, Visual Layout Editor & Gamepad Support
- **Touch Controls Modes (`Auto` / `Always On` / `Off`):** Switch between **Auto** (hides touch buttons when a physical gamepad is connected), **Always On** (keeps touch controls active even with an external controller/accessory connected), and **Off** directly from **Settings → Controls** or the **in-game Quick Menu**.
- **Visual Drag-and-Drop Touch Layout Editor:** Pause the game anytime to drag and reposition all **12 control groups** (`Movement Stick`, `D-pad`, `ABXY`, `L`, `ZL`, `R`, `ZR`, `L3`, `R3`, `Minus`, `Plus`, and `Pause`) with real-time overlap collision prevention, plus one-tap **Save**, **Reset**, and **Cancel**.
- **Full On-Screen Gamepad Tuning:**
  - Adjust **Control Opacity** (`20%`–`100%`), **Size** (`Small`, `Standard`, `Large`), **Side Spacing**, and **Button Height**.
  - Tune **Camera Sensitivity** (`75%`–`150%`), **Camera Dead Zone** (`4%`–`16%`), and **Invert Horizontal / Vertical Camera** axes.
  - Toggle individual **D-pad** and **L3 / R3** visibility, customize **Vibration** and **Vibration Strength** (`Low`, `Normal`, `High`), switch **Controller Mapping** (`Position` vs. `Button labels`), and use phone accelerometer shake detection.
- **Plug-and-Play Physical Controllers:** Automatically detects Bluetooth and USB controllers and supports full controller navigation inside the in-game pause menu (`≡`).

### Storage Browser & Portable Save Management
- **Full-Storage Folder Browser:** Browse both **Main Internal Storage** and external **SD Cards** to select your game folder from anywhere on the device.
- **Automatic First-Run Setup:** Automatically detects `Tokyo Xanadu eX+.romfs` and unpacks the `spv.zip` Vulkan shader cache on launch.
- **Export Save ZIP:** Export portable `.zip` save backups directly to `Download/` or any custom folder (with built-in **+ New Folder** creation).
- **Import Save ZIP:** Browse and restore `.zip` save files supporting native backups as well as **yuzu (and forks), Ryujinx, JKSV, EdiZon, and Checkpoint** save structures.
- **Safe Atomic Restore & Local Snapshots:** Automatically creates a local backup of your current save before restoring an imported ZIP or local snapshot.

---

## System Requirements

- **OS:** Android 10 (API 29) or newer (64-bit `arm64-v8a` only)
- **Processor / GPU:** Qualcomm Snapdragon (Adreno), MediaTek Dimensity / Helio (Mali), Google Tensor (Mali), or Samsung Exynos (Mali / Xclipse) with Vulkan 1.1+ support
- **RAM:** 6 GB minimum (8 GB+ recommended)
- **Storage:** ~8 GB free space for extracted game data and unpacked shader cache

---

## Installation Guide

1. **Install or Update the APK:** Download **`TokyoXanaduEXPlus-Port-v1.1.apk`** (`~26.4 MB`) from the **[Releases](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)** page and install it on your Android device (can be installed directly over `v1.0` without losing saves or game data).
2. **Extract the Game Data Bundle:** Download **`TokyoXanaduEXPlus.zip`** (`~6.8 GB`, link available on **[Telegram](https://t.me/betax2)**) and extract it anywhere on your internal storage or SD card so the extracted **`TokyoXanaduEXPlus`** folder contains both **`Tokyo Xanadu eX+.romfs`** and **`spv.zip`**.
3. **Select Folder & Launch:** Open **Tokyo Xanadu eX+ Port**, grant **All Files Access** when prompted, navigate to the extracted **`TokyoXanaduEXPlus`** folder, and tap **SELECT GAME FOLDER AND PLAY**—the launcher will load the data, unpack shaders automatically, and boot the game.

---

## Community, Bug Reports & Support

Encountered any bugs, crashes, or graphical glitches? Join our Telegram channel or open a GitHub issue to report it:

- **Telegram Channel (Bug Reports & Updates):** [https://t.me/betax2](https://t.me/betax2)
- **GitHub Issues:** [https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/issues](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/issues)

When reporting a bug or graphical issue, please include your **device model**, **SoC / GPU** (Adreno, Mali, or Xclipse), **Android version**, **selected GPU driver**, and steps to reproduce.

---

## Disclaimer

This repository contains the Android launcher/runtime wrapper and documentation only. No copyrighted game files, ROMs, or proprietary assets are hosted in this repository. Users must provide their own legally obtained copy of *Tokyo Xanadu eX+*.

