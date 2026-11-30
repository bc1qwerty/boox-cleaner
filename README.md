# Boox Cleaner (v2.3)

Windows tool that removes bloatware from Onyx Boox E-ink devices over ADB and changes a few system
settings for faster response. GUI and CLI.

![Windows](https://img.shields.io/badge/Windows-11-blue) ![Python](https://img.shields.io/badge/Python-3.13-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

## Files

- `boox_cleaner_gui.py`: GUI (v2.3, needs `customtkinter`).
- `boox_cleaner.py`: CLI (v2.3).
- `release/BooxCleaner/BooxCleaner_v2.2.exe`: the only packaged build in this repo, v2.2. It has the
  package protection below but not the v2.3 performance settings. Bundled `platform-tools/adb.exe`.

## v2.3 changes (2026-04-24, 2026-04-28)

- Performance settings
  - Animation scale 0.0x: turns off window and transition animations, which cuts ghosting and lag.
  - Log buffer 16M: reduces CPU load from system logging.
- Palma 2 Pro: Android 13-15 firmware, more Palma-specific bloatware (camera, telephony apps).
- Package protection: packages in `KEEP_PACKAGES` (`com.onyx.kreader`, `com.onyx.android.ksync`,
  `com.onyx.dict`) are skipped even when selected. v2.2 already removed them from the removal list.

## Devices

Tested on:
- Boox Leaf3 (D60, Android 11)
- Boox Palma2 Pro (Palma2_Pro_C, Android 15)

Other Android-based Boox models (Palma, Page, Poke, Note, Max) show the packages common to all
models.

## Usage

### 1. Turn on USB debugging
- On the device, open Settings > About > Build number and tap it 7 times to enable developer options.
- Settings > Developer options > USB debugging: on.
- Connect by USB and allow the "USB debugging" prompt on the device.

### 2. GUI
- Run `BooxCleaner_v2.2.exe`, or `py boox_cleaner_gui.py` for v2.3.
- Performance tab: check "window animation off", "log buffer" and so on, then press Apply.
- Apps tab: select the apps to remove and press Remove Selected.

### 3. CLI

```bash
py boox_cleaner.py            # interactive menu: list, remove, performance settings, restore
py boox_cleaner.py --list     # show removal targets
py boox_cleaner.py --clean    # remove them
py boox_cleaner.py --restore  # reinstall removed apps
```

## Recovery from a boot loop

v2.1 and earlier removed `kreader`, `ksync` and `dict`, which puts the device in a boot loop. With ADB
connected, run:

```bash
adb shell cmd package install-existing --user 0 com.onyx.kreader
adb shell cmd package install-existing --user 0 com.onyx.android.ksync
adb shell cmd package install-existing --user 0 com.onyx.dict
adb reboot
```

## License
MIT License. Removal uses `pm uninstall -k --user 0` (user level only), so a factory reset restores
every removed app.
