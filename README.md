# Tokyo Xanadu eX+ — Native Android Port

![Version](https://img.shields.io/badge/version-1.0-b51d40)
![Android](https://img.shields.io/badge/Android-10%2B-3DDC84)
![Architecture](https://img.shields.io/badge/architecture-ARM64-30343b)
![Graphics](https://img.shields.io/badge/graphics-Vulkan-b51d40)

**Developed by [Betax24](https://github.com/Betax24)**

An unofficial Android port of the **Nintendo Switch version of Tokyo Xanadu eX+**, combining ARM64 binary rewriting (recompilation-based adaptation), an integrated compatibility runtime, Vulkan rendering and a dedicated game-themed Android frontend.

The game executes adapted ARM64 code on Android without requiring a separate emulator application. This is a binary adaptation and compatibility-layer project, not an official source-code port or a claim of full static recompilation.

## Features

- **Dedicated frontend:** Tokyo Xanadu eX+ themed landscape launcher, artwork, application icon and settings.
- **Vulkan rendering:** Adjustable resolution with Auto, 540p, 720p, 900p and 1080p options.
- **Frame pacing:** 30, 45 and 60 FPS limits, plus the original unrestricted mode. These are limits, not guaranteed frame rates.
- **Display modes:** Original aspect ratio, Balanced Fullscreen and Standard Fullscreen. Balanced Fullscreen fills the usable screen with reduced center distortion while retaining the original game image.
- **Touch controls:** Custom Switch-style buttons, camera swipe controls, editable button positions, opacity, size, sensitivity and dead zone.
- **In-game menu:** Dedicated pause interface with performance and control options.
- **Graphics drivers:** System Vulkan by default, with optional compatible Turnip driver imports on Adreno.
- **Performance display:** FPS, application CPU activity, estimated application GPU activity, battery temperature and thermal status where available.
- **Audio:** Real-time audio pacing independent of the selected FPS limit.
- **Game data and saves:** External game-data selection and save-management interface.

## Technical architecture

```mermaid
flowchart TD
    A[User-provided Switch game data] --> B[Adapted ARM64 game code]
    C[Android launcher and touch frontend] --> D[Integrated compatibility runtime]
    B --> D
    D --> E[Graphics translation to Vulkan]
    D --> F[Android audio, input and filesystem services]
    E --> G[System Vulkan or compatible Adreno Turnip]
```

The Nintendo Switch and supported Android devices share the AArch64 instruction set. The project adapts the game's executable modules and bridges platform-specific APIs to Android. Graphics operations are translated to Vulkan rather than relying on a Windows compatibility environment.

## Device requirements

| Component | Requirement |
| --- | --- |
| Android | Android 10 (API 29) or later |
| CPU | ARM64 / AArch64 |
| GPU | Compatible Vulkan-capable GPU |
| Graphics API | Vulkan 1.1 |
| RAM | 6 GB suggested as a starting point; minimum not established |
| Game data | Compatible, legally obtained Nintendo Switch base game data (v1.0.0) |
| APK | Approximately 21.17 MiB, excluding the full RomFS |

### GPU compatibility

| GPU | System Vulkan | Custom driver |
| --- | --- | --- |
| Adreno | Tested on Adreno 619 | Compatible Turnip packages |
| Mali / Immortalis | Intended system-driver support; hardware testing pending | Not currently implemented |

System Vulkan is the recommended default. Custom drivers are optional, and compatibility varies with device, Android firmware and driver version.

## Balanced defaults

| Setting | Default |
| --- | --- |
| GPU driver | System Vulkan |
| Resolution | 720p |
| FPS limit | 30 FPS |
| Console mode | Handheld |
| Screen mode | Original |
| Shader loading | Fast |
| Display sync | Enabled |
| Graphics cache | Automatic |
| Performance display | Off |
| Audio pacing | Real time |

Existing user settings are preserved during updates. Higher settings may be suitable for more powerful devices.

## Installation

1. Install the signed APK when it is available in [Releases](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases).
2. Open **Tokyo Xanadu eX+ Port**.
3. Select the compatible extracted `RomFS.img` game-data file from your legally obtained Nintendo Switch copy. Do not assume raw NSP/XCI import is supported.
4. Select **Play** after game data is accepted.
5. Adjust graphics and touchscreen settings if necessary.

The application does not bundle the full RomFS. Compatibility with other game revisions or updates has not been established.

## Tested device

| Component | Test device |
| --- | --- |
| Phone | iQOO Z6 5G |
| SoC | Snapdragon 695 |
| GPU | Adreno 619 |
| RAM | 6 GB |
| OS | Android 14 |

Gameplay, original and balanced display modes, touch controls and audio corrections were tested on earlier playable builds. The final v1.0 APK was compiled, signed, installed and transferred successfully. Final launcher lifecycle, clean-install onboarding and cross-device compatibility are not yet fully runtime-verified.

## Screenshots

Gameplay and launcher screenshots will be added here.

## Release v1.0

| Item | Value |
| --- | --- |
| Application | Tokyo Xanadu eX+ Port |
| APK filename | `TokyoXanaduEXPlus-Port-v1.0.apk` |
| Package | `com.betax24.tokyoxanaduexplus` |
| Size | 21.17 MiB |
| Build status | Signed and installation verified |

SHA-256 of the final local build:

```text
259f62073d3361e6311732d178fa1b018a0ba9df00a3079dc7e8a04d979dde92
```

[View releases](https://github.com/Betax24/Tokyo-Xanadu-eX-Plus-Native-Android-Port/releases)

## Known limitations

- Not all Android devices or Vulkan drivers have been tested.
- Custom Mali drivers are not supported in v1.0.
- FPS limits do not guarantee equivalent performance on every device.
- Some graphics options require restarting the game.
- The final launcher return flow and fresh-install data-selection workflow need device verification.

## Credits and legal notice

The custom Android frontend and project integration are developed by Betax24. The integrated runtime builds on [nxnative-android](https://github.com/RogelioLB/nxnative-android) and its contributors; upstream components remain subject to their respective licenses. Required license and copyright notices must be retained in any distribution.

Tokyo Xanadu eX+ and its associated characters, game code, artwork, fonts and trademarks belong to their respective rights holders. This unofficial project is not affiliated with or endorsed by Nihon Falcom or Nintendo. The full game data is not distributed here. Any distribution of proprietary executable modules or other assets requires appropriate authorization. Users must supply legally obtained compatible game data.
