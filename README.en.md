<div align="center">
  <img src="assets/banner.svg" alt="LynkDriveCheck project banner" width="100%" />
  <p><strong>Windows local storage diagnostics</strong> for Lynk & Co 07 / 08 four-channel dashcam storage</p>
  <p>
    <a href="https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/Gitee-primary%20mirror-C62828?style=flat-square&logo=gitee" alt="Gitee" /></a>
    <a href="https://github.com/GoodWay0223/lynk-drive-check-releases/releases/latest"><img src="https://img.shields.io/badge/GitHub-backup%20mirror-181717?style=flat-square&logo=github" alt="GitHub" /></a>
    <img src="https://img.shields.io/badge/Windows-8%2F8.1%2F10%2F11-2674D9?style=flat-square&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/.NET%20Framework-4.0%2B-512BD4?style=flat-square&logo=dotnet" alt=".NET Framework" />
  </p>
</div>

> **Unofficial reference tool.** Back up important files before testing. A speed result cannot replace an in-car recording test or guarantee long-term reliability.

## Latest release

**v1.3.6.18** · [Gitee download](https://gitee.com/GoodWay0223/lynk-drive-check-releases/releases/tag/v1.3.6.18) · [GitHub download](https://github.com/GoodWay0223/lynk-drive-check-releases/releases/tag/v1.3.6.18)

SHA-256

```text
367FF411BA2D1AA17DFA30E48258DB6758A2C22F1D20654AF745257D65626AD9
```

## Features

- exFAT, capacity, free-space and USB connection checks
- Sustained write, four-way alternating write and full-view cadence simulation
- Sampled readback verification with stall, disconnect and suspected expansion-disk warnings
- Full-view and main-view recording-time estimates
- Professional mode for safe, explicitly labelled internal data disks
- Deep capacity verification and one-click diagnostic report
- Confirmed quick format to exFAT for eligible removable single-partition volumes
- Local-only operation without AI services, drivers or Python

## Screenshots

![Home and speed curves](assets/hover.png)

![Professional mode](assets/pro-live.png)

![Diagnostics](assets/dialog-Details.png)

## Stack

C# and .NET Framework 4, WPF, Windows Storage WMI/CIM, Win32 native I/O, SHA-256 verification and PowerShell build scripts. Releases use Gitee as the mainland China source and GitHub as a fallback source.

## Safety and scope

The tool writes temporary files only during a test and cleans them on normal completion. A crash, power loss or device disconnect can leave temporary files behind. Deep capacity verification writes substantially more data. Formatting erases the selected volume and requires a separate administrator confirmation.

Supported targets are Windows 8, 8.1, 10 and 11. The executable is not commercially code-signed.
