<div align="center">

# RESIDENT EVIL REVELATIONS
### Unofficial Native ARM64 Android Port

<p>
  <a href="https://github.com/Betax24/Resident-Evil-Revelations-Native-Android-Port/releases/tag/v1.0"><img src="https://img.shields.io/badge/RELEASE-v1.0-008090?style=for-the-badge" alt="Release v1.0"></a>
  <img src="https://img.shields.io/badge/ABI-arm64--v8a-0d2233?style=for-the-badge" alt="ARM64">
  <img src="https://img.shields.io/badge/RENDERER-VULKAN_1.1+-0b5563?style=for-the-badge" alt="Vulkan 1.1+">
  <a href="https://t.me/betax2"><img src="https://img.shields.io/badge/TELEGRAM-%40BETAX2-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p>
  Return aboard the <em>Queen Zenobia</em> directly on Android—running natively on ARM64 with Vulkan rendering, tuned thermal controls, patched SDK 1.x audio, and a custom navy/teal survival-horror UI.
</p>

<p>
  <a href="#gallery">Gallery</a> &nbsp;•&nbsp;
  <a href="#build-dossier">Build Dossier</a> &nbsp;•&nbsp;
  <a href="#what-this-build-packs">Capabilities</a> &nbsp;•&nbsp;
  <a href="#thermal--performance-presets">Tuning Presets</a> &nbsp;•&nbsp;
  <a href="#deployment">Setup</a> &nbsp;•&nbsp;
  <a href="#field-guide--faq">FAQ</a>
</p>

</div>

---

## Gallery

<p align="center">
  <img src="screenshots/launcher.jpg" alt="Resident Evil Revelations Android Launcher" width="100%">
  <br>
  <sub><b>Custom Navy/Teal Frontend</b> — Direct launch, settings, save backups, and full-storage data selection</sub>
</p>

| Ship Corridors | Water & Lighting | Bulkhead Interiors |
| :---: | :---: | :---: |
| ![Corridor Gameplay](https://github.com/user-attachments/assets/5a2a14ef-074e-406e-8420-22a116388fdf) | ![Water and Storage Room](https://github.com/user-attachments/assets/23730350-c5db-430b-a257-6a9d69ea964b) | ![Ship Interior Lighting](https://github.com/user-attachments/assets/ae29c5bd-1f1c-484b-bb08-efe016d32edf) |
| <sub>Translucent touch layout with minimap & partner rendering</sub> | <sub>Real-time water leaks, shadows & aiming stance</sub> | <sub>Atmosphere, lighting & textured ship geometry</sub> |






## Build Dossier

| Specification | Detail |
| :--- | :--- |
| **Latest Release** | `v1.0` — `ResidentEvilRevelations-Port-v1.0.apk` (`~25 MB`) |
| **APK SHA-256** | `b7da14e88f501ae06d4629ce6e909ace23c66eeca1cb5d611bf31a174a4b54c1` |
| **Source Version** | Nintendo Switch edition (MT Framework) |
| **Target OS / ABI** | Android 10 (API 29) or newer · 64-bit `arm64-v8a` only |
| **Graphics Stack** | Vulkan 1.1+ · Custom Mesa Turnip loader (`adrenotools`) |
| **Audio Path** | Native SDK 1.x audio renderer fix |
| **Memory** | 6 GB RAM minimum (8 GB+ recommended) |
| **Free Storage** | ~14 GB+ recommended (~12 GB game data + unpacked shader cache) |
| **Updates & Support** | [t.me/betax2](https://t.me/betax2) · [GitHub Issues](../../issues) |

---

## What This Build Packs

| Subsystem | Implementation |
| :--- | :--- |
| **Resolution Scaling** | Patched directly into *Resident Evil Revelations*' Handheld/Docked profile table: **Auto**, **540p**, **720p**, **900p**, and **1080p** |
| **Display & Framing** | Immersive edge-to-edge fullscreen with display-cutout safe-area awareness + **Handheld / Docked** mode toggle |
| **Thermal Control** | Built-in **Cooling mode** adjusting CPU spin-wait polling, thread yield backoff, and Vulkan command-chunk memory headroom |
| **GPU Bandwidth Tuning** | **Texture detail** (`mipLodBias`) lets you soften distant mip levels to lower GPU load and keep sustained sessions cooler |
| **Shader Pipeline** | Asynchronous shader compilation (**Fast Shader Loading**) and configurable **Display Sync** to curb frame pacing spikes |
| **Driver Swapping** | Rootless Mesa Turnip / Adreno `.zip` import (checks `meta.json` / `metadata.json`, API level, and ARM64 ELF binaries) with automatic fallback to stock Vulkan if startup fails |
| **Telemetry HUD** | Draggable floating OSD showing **FPS** (color-coded for ≥30 FPS), **App CPU %**, **GPU %** (KGSL / Vulkan timers), **Battery °C**, and **Thermal Status**, plus saved position & live RAM monitor in **Settings → System** |
| **Frame Limiter** | Optional FPS cap (**Off**, **30**, **45**, **60**) — defaults to **Off** |
| **Custom Frontend** | Dedicated navy/teal launcher (`PLAY`, `SETTINGS`, `SAVE MANAGEMENT`, `GAME DATA`, `EXIT`) and matching semi-transparent touch controls |

---

## Thermal & Performance Presets

By default, v1.0 ships tuned for **cooler sustained play and lower RAM overhead** on mid-range Snapdragon/Adreno hardware (Handheld · `720p` · Cool Battery · Sharp Textures · Vibration Off · FPS Limit Off).

| Profile | Spin Poll | Yield Backoff | Vulkan Chunks | Best For |
| :--- | :---: | :---: | :---: | :--- |
| **Cool (Battery)** *(Default)* | `200 µs` | `500:250` | `8` | 6 GB RAM phones, longer handheld sessions, lower heat |
| **Balanced** | `500 µs` | `350:750` | `8` | Slight responsiveness boost with controlled memory footprint |
| **Performance** | `2000 µs` | `250:2000` | `12` | High-headroom chipsets prioritizing raw thread wake speed |

> **Tip for lower thermals:** Pair **Cool (Battery)** with **540p** resolution and set **Texture detail** to **Balanced** (`0.5`) or **Cool (Light)** (`1.0`). If your display runs at 90 Hz / 120 Hz, capping **FPS limit** to **30** or **60** avoids unnecessary GPU work.

---

## Deployment

### 1. Prepare Your Extracted Game Folder
Place your legally obtained Switch copy's extracted contents anywhere on **Main Internal Storage** or an **SD Card**:

```text
ResidentEvilRevelations/
├── RomFS/      # Extracted game assets
├── ExeFS/      # Extracted executable files
└── spv.zip     # External Vulkan shader cache (unpacked automatically)
```

### 2. Install & Verify
1. Download **`ResidentEvilRevelations-Port-v1.0.apk`** from the [Releases](../../releases) tab and install it on an Android 10+ (`arm64-v8a`) device.
2. *(Optional)* Verify the download matches the SHA-256 checksum listed in the [Build Dossier](#build-dossier).

### 3. Point to Game Data & Boot
1. Open **Resident Evil Revelations** and grant **All Files Access** when prompted.
2. Tap **GAME DATA**, browse to your folder containing `RomFS`, `ExeFS`, and `spv.zip`, and confirm selection.
3. Return to the menu and hit **PLAY**—shaders unpack automatically on first launch.

> Setup notes, updates, and community help are posted on Telegram: **[t.me/betax2](https://t.me/betax2)**

---

## Field Guide & FAQ

<details>
<summary><b>Touch Controls & Physical Gamepad Support</b></summary>

<br>

- **Interactive Layout Editor:** Pause anytime (`||`) to drag and reposition all **12 control groups** (`Movement Stick`, `D-pad`, `ABXY`, `L`, `ZL`, `R`, `ZR`, `L3`, `R3`, `Minus`, `Plus`, `Pause`) with overlap collision prevention plus one-tap **Save**, **Reset**, and **Cancel**.
- **Fine Tuning:** Control opacity (`35%`–`100%`), pad scale, edge inset, vertical raise, camera sensitivity (`0.75x`–`1.5x`), dead zone (`0.04`–`0.16`), **Invert X / Y**, optional **D-pad** and **L3 / R3** visibility, **ABXY** layout swap, and **Rumble / Vibration Gain** (defaults to **Off**).
- **External Controllers:** Bluetooth and USB gamepads are detected automatically—on-screen buttons hide while a controller is active, and pause menu navigation works natively on the pad.

</details>

<details>
<summary><b>Save Management & Cross-Emulator ZIP Portability</b></summary>

<br>

- **Export (`SAVE MANAGEMENT`):** Saves a portable `.zip` snapshot to `Download/` or any custom directory (built-in `+ New Folder` support).
- **Import:** Reads native backup ZIPs alongside save layouts from **yuzu** (and forks), **Ryujinx**, **JKSV**, **EdiZon**, and **Checkpoint**.
- **Safety Net:** A local backup of your active save is taken automatically before any imported ZIP or snapshot overwrites it.

</details>

<details>
<summary><b>Troubleshooting (Drivers, Black Screen & Heat)</b></summary>

<br>

- **Black screen or crash after loading a Turnip driver:** Restart the app—startup health tracking automatically reverts to the stock system Vulkan driver if an imported custom driver fails to initialize.
- **Custom driver ZIP rejected:** Ensure the archive targets ARM64, meets your Android API level, and contains a valid `meta.json` or `metadata.json`.
- **First launch feels slow:** The launcher unpacks `spv.zip` and compiles Vulkan pipelines asynchronously on first entry into new areas; stutters settle as shaders cache.
- **Device warming up:** Switch **Console mode** to **Handheld**, **Cooling mode** to **Cool (Battery)**, **Resolution** to **540p**, and **Texture detail** to **Balanced** or **Cool (Light)**.

</details>

---

## Reporting Issues

When opening a [GitHub Issue](../../issues) or messaging **[@betax2](https://t.me/betax2)**, please include:

```text
Device / SoC:
Android Version:
RAM:
GPU Driver (Stock or Turnip zip name):
Settings (Resolution / Console Mode / Cooling Mode / Texture Detail):
What happened (+ steps to reproduce):
```

---

<div align="center">

**Legal Notice**

*This repository hosts launcher documentation and release notes only—no copyrighted game files, ROMs, keys, or proprietary assets are distributed here. Users must supply their own legally obtained copy of **Resident Evil Revelations**. All game titles, assets, and trademarks belong to **Capcom Co., Ltd.***

<br>

Built & maintained by **Betax24** · [Telegram Channel](https://t.me/betax2)

</div>
