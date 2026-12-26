<div align="center">
  <img src="assets/banner.svg" alt="LynkDriveCheck project banner" width="100%" />
  <p><strong>Windows and macOS local storage diagnostics</strong> for Lynk & Co 07 / 08 four-channel dashcam storage</p>
  <p>
    <a href="https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/Gitee-primary%20mirror-C62828?style=flat-square&logo=gitee" alt="Gitee" /></a>
    <a href="https://github.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/GitHub-backup%20mirror-181717?style=flat-square&logo=github" alt="GitHub" /></a>
    <img src="https://img.shields.io/badge/Windows-8%2F8.1%2F10%2F11-2674D9?style=flat-square&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/macOS-13%2B-1D1D1F?style=flat-square&logo=apple" alt="macOS" />
    <img src="https://img.shields.io/badge/.NET%20Framework-4.5%2B-512BD4?style=flat-square&logo=dotnet" alt=".NET Framework" />
  </p>
</div>

> **Unofficial reference tool.** Back up important files before testing. A speed result cannot replace an in-car recording test or guarantee long-term reliability.

## Latest release

Windows **v1.3.6.28** · macOS **v1.3.6.27** · [中文版](README.md)

### Windows

[Download for Windows from Gitee](https://gitee.com/GoodWay0223/lynk-drive-check-releases/raw/master/LynkDriveCheck-1.3.6.28.exe) · [Download for Windows from GitHub](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.28/LynkDriveCheck-1.3.6.28.exe)

Both links serve the same 849,408-byte executable. Save it to a writable folder on your computer, outside the drive you want to test. If you already have the app, click the version number in the bottom-right corner to check for updates.

SHA-256

```text
B3392390812220117334CBDD272795B8CAD1364A86884B3C55E117BF5A37DDF6
```

### macOS

**December 26, 2026.** Both DMGs were repackaged to keep the installation steps visible when Finder shows hidden files. The app is unchanged. If you already installed it, you can keep using it.

Requires macOS 13 or newer. Open Apple menu → **About This Mac** to see which chip you have.

| Your Mac | Gitee | GitHub |
| --- | --- | --- |
| Apple silicon (M1 or later) | [DMG for Apple silicon](https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.27/LynkDriveCheck-1.3.6.27-mac-arm64.dmg) | [DMG for Apple silicon](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.27/LynkDriveCheck-1.3.6.27-mac-arm64.dmg) |
| Intel | [DMG for Intel](https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.27/LynkDriveCheck-1.3.6.27-mac-x64.dmg) | [DMG for Intel](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/download/v1.3.6.27/LynkDriveCheck-1.3.6.27-mac-x64.dmg) |

The app is free and is not notarized by Apple, so macOS blocks it the first time you open it.

1. Open the DMG, drag the app to Applications and double-click it there.
2. When macOS says that the app was not opened, click **Done**. Do not move it to the Trash.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, click **Open Anyway** and confirm.
4. When macOS asks whether the app may access files on a removable volume, click **Allow**. The app cannot test the card without it.

![Allow the app in System Settings after the first launch was blocked](assets/mac-first-open.gif)

The Mac version uses the same test and the same rules as the Windows version. It is in Chinese and only tests external storage. Deep capacity verification, formatting, image reports and automatic updates are not included yet. The Apple silicon build was tested in full with a memory card. **The Intel build has not been run on an Intel Mac yet.** Only its architecture and signature were checked.

SHA-256

```text
65242279082932BD81E591B3BF5942042FD2C6AF158F82062D35F40A3D2F9F4D  LynkDriveCheck-1.3.6.27-mac-arm64.dmg
DF7E07245E66B4B6256D5F611B98E9C04CE28095059AFA2DDF60F1A09BBD2F8F  LynkDriveCheck-1.3.6.27-mac-x64.dmg
```

## What's new in v1.3.6.28

The Windows app now shows the feedback contact “遇到问题可反馈@熊猫长得像钢琴” in both update dialogs and below the Douyin QR code. The tests and rating criteria are unchanged.

### Changes in v1.3.6.27

- There is now a Mac version for Apple silicon and Intel. The Windows files have not changed.
- A short disconnection no longer ends the test. The app waits until the same volume is back, repeats the request and counts the dropout separately. A dropout points to the port, cable, card reader or card contact. It is no longer treated as slow storage. If the connection keeps dropping, the app stops writing to protect the files on the drive. This applies to speed tests and capacity checks.
- After an interruption, one click on **重新识别** (identify again) is enough to test again. The confirmation added in v1.3.6.26 is gone.
- The rules were checked against about 43 minutes of real recordings. The four channels average 2.60 MB/s in total, and the car collects 16 MiB per channel in memory before it writes. A single pause of one second is now only reported. If the slowest ten-second window does not exceed 10 MB/s, the app suggests another run. The recording simulation now writes like the car, in batches of 16 MiB per channel, and fails if a batch is not stored within 12 seconds. Both average write speeds must still exceed 10 MB/s.
- If the computer only connects at USB 1.1 speed, the app asks you to try another port or cable. If the computer sleeps during a test, the app says so and gives no verdict. It no longer blames the drive in either case.

### Changes in v1.3.6.26

- When a device fault stops a test, the app now checks that the space used by its temporary files has been freed. If some of it is still in use, the home screen, the details and the report show how much. Earlier versions could still say that the files had been cleaned up. This applies to speed tests and capacity checks.
- Identifying the drive again no longer hides the last fault. The home screen keeps showing it, and the app asks whether you have backed up and checked the drive before it writes again.
- Messages after an interrupted write now include the next steps. For Windows error 1110, they mention poor contact or a device fault as possible causes.

### Changes in v1.3.6.25

- Fixed a message that said copying had failed even when you could paste the report. This affected both text and image reports for speed tests and capacity checks.
- The app retries briefly when the clipboard is busy. If you copy something else during that time, the app leaves your newer content intact.

### Changes in v1.3.6.24

- The quick-format dialog now wraps long device names and adapts to the available window size. The warning, input field and action buttons stay visible.
- Verify the drive letter, model and capacity, then tick the backup checkbox. Type **确认** to enable the button. Formatting starts only after you click the button bearing the target drive letter. This erases all files on the selected volume.

### Changes in v1.3.6.23

- Both modes now run the same four-channel test. The home screen reports the slower of the two aggregate write averages. Results from previous versions use a different workload.
- If another copy is using the volume, the app waits and checks the device again. Start the test manually once the volume is free.
- Switching back to simple mode clears internal drives from the list and keeps the report for the same external drive.
- Copy the report as text, or use the image menu to copy the picture or save a PNG. Speed tests and capacity checks support both options.
- Device details show the hardware information reported by Windows. The app does not infer flash type from transfer speeds.

## How the test works

Allow about 3½ to 4 minutes. The app writes to four files in turn for 90 seconds, switches to smaller writes for 60 seconds and simulates 60 seconds of recording using frame sizes from a Lynk & Co 07 EM-P sample. It then reads back samples from all eight benchmark files and cleans up temporary files. Slow or unresponsive devices may take longer.

The vehicle recommends exFAT, at least 64 GB and at least 10 MB/s. Both aggregate averages must exceed 10 MB/s. The app also reports the slowest ten-second window, pauses, dropouts, recording delays and sample integrity. The 10 MB/s threshold is for all four channels combined. In the recordings we analysed, the car needs about 2.6 MB/s on average and 3.2 MB in the busiest second. The single-view estimate uses the front camera from the four-channel sample.

## Screenshots

These examples use simulated devices and test data.

![Result and report buttons](assets/report-buttons.png)

![Copy an image or save a PNG](assets/image-options.png)

![Four-channel test in professional mode](assets/pro-live.png)

![Quick-format confirmation for a simulated drive](assets/format-confirm.png)

## Safety and privacy

Back up important files before testing. Use the default mode for external USB drives. Professional mode also shows eligible internal data volumes. Deep capacity verification writes to most of the available space. It can put existing files at risk on a counterfeit drive. Quick formatting erases the selected volume and requires separate confirmation and elevation.

A crash, disconnection or loss of power may leave temporary files behind, or space that stays in use after the files are gone. If that happens, back up your files and check the drive with Windows before you use it again. The app analyses recording folders locally and does not upload recordings. Test the drive in your vehicle before relying on it.

## Platform and updates

The single-file WPF app targets Windows 8, 8.1, 10 and 11 with .NET Framework 4.5 or newer. It requires no extra drivers or AI services. The app checks Gitee and GitHub for updates, prefers Gitee for matching versions, and verifies the size and SHA-256 of a download before replacing the current file. The executable is not commercially code-signed.
