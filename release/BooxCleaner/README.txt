Boox Cleaner
============

This folder holds the packaged build BooxCleaner_v2.2.exe.
v2.3 has no packaged build yet. To run v2.3, use the source:
    py boox_cleaner_gui.py

v2.3 (2026-04-28)
  Packages in KEEP_PACKAGES (kreader, ksync, dict and other boot-critical
  apps) are now skipped during removal even if you select them.

v2.2 (2026-04-12)
  Cleaning with v2.1 or older could crash the device at boot and drop it
  into recovery. These three packages are now never removed:
  - com.onyx.kreader       Built-in reader. Provides
                           com.onyx.content.database.ContentProvider.
                           Without it, ContentBrowser crashes in
                           FilesChangedReceiverAction (SecurityException)
                           and the device boot-loops.
  - com.onyx.android.ksync KSync. Provides the cloudstorage/group/
                           KReaderRecord/KSyncRecord providers and 6 services.
  - com.onyx.dict          Dictionary. Provides DictionaryProvider and
                           OnyxNewWordProvider, used when you select a word
                           while reading.

  If a device cleaned with v2.1 or older is stuck in a crash loop:
    platform-tools\adb.exe shell cmd package install-existing --user 0 com.onyx.kreader
    platform-tools\adb.exe shell cmd package install-existing --user 0 com.onyx.android.ksync
    platform-tools\adb.exe shell cmd package install-existing --user 0 com.onyx.dict
    platform-tools\adb.exe reboot

Tested devices
  Boox Leaf3       D60, firmware D60_SMT_V02_2022_0309, Android 11 (API 30),
                   Qualcomm Bengal, security patch 2024-02-01
  Boox Palma2 Pro  Palma2_Pro_C, firmware 4.1.1-rel (2025-12-27),
                   Android 15 (API 35), Qualcomm Lito, security patch 2025-10-01
  Other Boox models also connect and show the common packages.

Usage
  1. Turn on USB debugging:
     - Install Activity Launcher from Google Play.
     - Activity Launcher > Settings > DeviceInfoSettings.
     - Tap the build number 7 times until "You are now a developer!".
     - Activity Launcher > Settings > DevelopmentSettings > USB debugging on.
  2. Connect the device to the PC with a USB cable.
  3. Allow the "USB debugging" prompt on the device.
  4. Run BooxCleaner_v2.2.exe.
  5. When the device is detected, select apps and click the remove button.

Notes
  - Only the device and firmware combinations above were tested.
  - Removal uses pm uninstall -k --user 0 (per-user removal).
  - A factory reset brings removed apps back.
  - The restore button in the program also brings apps back.
  - Packages in KEEP_PACKAGES are excluded from removal.

Folder layout
  BooxCleaner/
    BooxCleaner_v2.2.exe   main program
    platform-tools/        ADB (adb.exe, AdbWinApi.dll, AdbWinUsbApi.dll)
    README.txt             this file

Manual restore
  From a command prompt:
    platform-tools\adb.exe shell cmd package install-existing --user 0 <package>
