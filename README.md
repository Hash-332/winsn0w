# Lightbridge
Lightbridge (Legacy iOS Kit Port for windows) repo

# Winsn0w 1.1.0 "Bifrost"

**The All-in-One Windows Legacy iOS CLI Suite**

Winsn0w is a lightweight, menu-driven Batch utility for Windows designed to manage, diagnose, and maintain legacy iOS devices without relying on heavy bloatware. Built on top of `libimobiledevice`, `tsschecker`, and standard Windows CLI tools, it brings essential jailbreak, firmware, and device management features into a single terminal interface.

---

## Features

### 1. Device Info & Diagnostics
* **Live Dashboard:** View device name, model (`ProductType`), iOS version, build, CPU architecture, serial number, battery health/cycles, and available storage at a glance.
* **HTML Device Report:** Export a dark-themed hardware and battery summary report and open it directly in your browser.
* **Battery Watchdog:** Real-time charge monitor with audio alerts at **80%** and **100%**.
* **Battery Voltage Stress Test:** Monitor live PMU voltage (`mV`) and current for 15 seconds under load.
* **Hardware & Network Details:** Check UDID, ECID, Wi-Fi/Bluetooth MAC addresses, baseband version, IMEI, and sync device time with your PC.

### 2. Screen & Logs
* **USB Screen Mirroring:** View your device screen on Windows via `iproxy` + TightVNC (`tvnviewer`) *(requires a VNC server tweak like Veency on the device)*.
* **Screen Recording to MP4:** Capture mirrored VNC sessions directly into `.mp4` video files using `ffmpeg`.
* **Tweak Detective:** Automatically scan `.crash` and `.ips` logs to pinpoint third-party `.dylib` tweaks causing crashes.
* **Crash Log Manager:** Export or purge crash logs and diagnostic caches, capture screenshots (iOS 7+), and stream live system logs (`idevicesyslog`).

### 3. Apps & Files
* **Drag-and-Drop Support:** Drag any `.ipa` or `.mobileprovision` file directly onto `Winsn0w.bat` to install it immediately.
* **Batch & URL Installer:** Install a single `.ipa`, an entire folder of `.ipa` files, or download and install directly from a URL (e.g., Archive.org).
* **USB SSH Terminal:** One-click SSH over USB (`localhost:2222 -> 22`) using `iproxy` and OpenSSH.
* **AFC File Explorer:** Browse, download (`get`), and upload (`put`) files to `/Downloads` over USB.
* **App & Debug Management:** List user-installed apps, uninstall by Bundle ID, or launch apps with `idevicedebug`.

### 4. Backup & Media
* **Snapshot Backups:** Create and restore timestamped local backups (`idevicebackup2`) and toggle backup encryption.
* **Direct Media Dump:** Copy `/DCIM` (Camera Roll) and `/iTunes_Control/Music` straight to your PC.
* **Database Extractor:** Automatically extract `sms.sqlite` and `notes.sqlite` from your latest backup.

### 5. Recovery & Firmware
* **Recovery & DFU Utilities:** Pair/validate trust, restart device, enter/exit Recovery Mode, read ECID/chip info (`irecovery`), and mount developer disk images.
* **SHSH Blob Saver:** Save latest signed, specific iOS, or OTA SHSH blobs via `tsschecker`.
* **Signing Status Checker:** Verify if an iOS or OTA version is still being signed before restoring.
* **IPSW Downloader:** Fetch official firmware lists via the IPSW.me API and download with resume support (`curl`).

### 6. System & Tools
* **Safari SSL Fix:** Automatically download the Let's Encrypt `ISRG Root X1` certificate and push it to `/Downloads` for legacy iOS Safari compatibility.
* **GPS Location Spoofer:** Simulate any latitude/longitude or reset back to real GPS coordinates.
* **Device Utilities:** Check activation state, rename your device, or unpair trust records.

---

## Folder Structure

Place all required binaries inside a `bin\` folder next to the script. Winsn0w will automatically create its working directories when needed:

```text
Winsn0w/
├── Winsn0w.bat
├── bin/                 # Required CLI executables (libimobiledevice, tsschecker, etc.)
├── backups/             # Device backup snapshots
├── crashes/             # Exported .crash / .ips files
├── ipod_music/          # Extracted music library
├── ipsw_downloads/      # Downloaded IPSW & Time Machine IPAs
├── logs/                # HTML reports & extracted SQLite databases
├── media_dump/          # Camera Roll & AFC downloads
├── recordings/          # MP4 screen recordings
├── screenshots/         # Device PNG screenshots
├── shsh_blobs/          # Saved SHSH blobs
└── ssl_certs/           # Downloaded SSL root certificates
```

---

## Requirements

* **OS:** Windows 7 / 8.1 / 10 / 11 (PowerShell 3.0+ required for IPSW list parsing).
* **Drivers:** Apple Mobile Device Support (via iTunes or Apple Devices).
* **Binaries in `bin\` (or system `PATH`):**
  * `libimobiledevice` suite (`idevice_id`, `ideviceinfo`, `ideviceinstaller`, `idevicebackup2`, `idevicediagnostics`, `idevicedate`, `idevicesyslog`, `idevicescreenshot`, `idevicepair`, `idevicename`, `idevicecrashreport`, `ideviceactivation`, `ideviceprovision`, `ideviceenterrecovery`, `irecovery`, `idevicedebug`, `ideviceimagemounter`, `idevicesetlocation`, `afcclient`, `iproxy`)
  * `tsschecker`
  * `curl` & `ssh` (built into modern Windows 10/11)
  * `tvnviewer.exe` *(optional, for VNC screen mirroring)*
  * `ffmpeg.exe` *(optional, for VNC MP4 recording)*

> **Tip:** Press `[B]` in the main menu to run the built-in dependency checker and see which tools are detected or missing.

---

## Usage

1. Download or clone the repository.
2. Place the required `.exe` dependencies inside the `bin\` folder.
3. Connect your iOS device via USB, unlock it, and tap **Trust**.
4. Run `Winsn0w.bat` (or drag an `.ipa` file onto it for quick installation).

---

## Credits

* **Lead Developer:** Pedro (`u/SHSH_Nightmare`) — Brazil
* **Inspiration:** LukeZGD (Legacy iOS Kit)
* **Core Tools:** `libimobiledevice`, `tsschecker`, `curl`, `FFmpeg`, `TightVNC`
