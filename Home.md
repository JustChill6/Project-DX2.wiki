# Welcome to the Project-DX2 Wiki

**Project-DX2 (VTech MOD Station)** is a Windows desktop utility for customizing, backing up, and managing files on the **VTech KidiZoom Smartwatch DX2** (`54-193800-A03-000-S00` and regional variants) safely over standard USB Mass Storage.

---

## 1. Quick Start Guide

1. **Extract the Release:** Download the latest `M0D V4.zip` from the [Releases](../../releases) page and extract the entire folder to your PC (keep `VTech MOD Station.exe` alongside the `DATA\` folder).
2. **Power On Your Watch:** Slide the **Master Power Switch** on the back of your VTech KidiZoom DX2 to **ON**.
3. **Connect via Data Cable:** Plug the watch into your PC using a **Micro-USB data cable**. *(Note: Charge-only cables will power the watch without mounting storage.)*
4. **Launch the App:** Open **`VTech MOD Station.exe`**. Once detected, the top status bar turns green and displays `Connected: <Drive> (100VTECH)`.
5. **Back Up First:** Always run **Full Watch Backup** on Tab 1 before injecting faces, apps, or media.
6. **Safely Eject:** Always use Windows **Safely Remove Hardware** before unplugging the Micro-USB cable.

---

## 2. Tab-by-Tab Feature Reference

### Tab 1: Watch Faces & Core
* **Install Custom Gallery Logo:** Converts any image to a strict `240×240` Baseline JPEG (`100_0001.JPG`) so it appears first in the watch's gallery for setting as a custom clock background.
* **Inject / Back Up `PCF_0001.BIN`:** Installs or backs up custom Photo Clock Face binary layouts in `VTE_DATA`.
* **Full Watch Backup & Restore:** Mirrors `DCIM`, `VOICE`, and `VTE_DATA` to `DATA\Backups\` with one click.
* **Clean System Junk:** Removes hidden Windows/macOS metadata files (`._*`, `.DS_Store`, `Thumbs.db`) that cause slowdowns or thumbnail errors on the watch.
* **Reset Stock Clock:** Restores the default factory clock configuration.

### Tab 2: Apps, Games & Saves
* **Inject Learning Lodge Apps:** Copies compatible `.VTA` / Learning Lodge app packages into `VTE_DATA\LL\APPS`.
* **Export / Import `LL_SAVE`:** Backs up and restores game progress, star counts, and pedometer history without wiping your media.
* **Storage Inspector:** Displays real-time used and available storage space on the watch's internal flash drive.

### Tab 3: Audio & Media USB
* **Single & Batch `.WAV` Injector:** Copies compatible PCM `.WAV` voice clips and sound effects directly into `VOICE\100VTECH`.
* **Batch `240×240` Photo Converter:** Automatically resizes, crops, and encodes standard photos into DX2-compatible Baseline JPEGs (`100_XXXX.JPG`)—preventing the *"Unsupported File"* error caused by progressive JPEGs.
* **Auto-Renumber `DCIM`:** Fixes broken sequence numbering so every imported photo shows up in the watch gallery.

### Tab 4: DX2 Emulator
* **Live `240×240` Screen Preview:** Simulates the DX2 display on your PC so you can preview clock overlays, gallery images, and `PCF_0001.BIN` status before unplugging your watch.

### Tab 5: Availability
* **Hardware & COM Port Scanner:** Detects connected DX2 USB drives and MediaTek COM ports, matching your watch against the board revision compatibility table (`1938/1938A`, `1938B`, `1938C UK/EU`, and `DX3/DX4`).

---

## 3. Folder Layout (`M0D V4`)

```text
M0D V4/
├── VTech MOD Station.exe      # Main application executable
├── Guide.txt                  # Quick reference text file
└── DATA/
    ├── App_Themes/            # Date-based UI themes (halloween, christmas, spring, etc.)
    ├── Backups/               # Local watch, app, and save backups
    ├── Clock_Screen/          # Photo Clock Face files (PCF_0001.BIN)
    ├── Custom_Apps/           # Staging folder for Learning Lodge apps
    └── Logo/                  # Default 240x240 gallery logo (100_0001.jpg)
```

---

## 4. Troubleshooting

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| **Watch not detected** | Master switch is OFF or cable is charge-only | Flip the rear switch to **ON** and try a verified Micro-USB data cable. |
| **Photo shows "Unsupported File"** | Progressive JPEG or resolution above `240×240` | Re-import the image using **Tab 1** or **Tab 3** to force strict `240×240` Baseline encoding. |
| **Windows Defender warning** | Executable is unsigned | Click **More info -> Run anyway** |
| **Seasonal theme didn't change** | `DATA\App_Themes\` was moved or renamed | Keep the `DATA\` folder in the exact same directory as `VTech MOD Station.exe`. |

