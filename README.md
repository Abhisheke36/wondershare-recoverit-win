<h1 align="center">Wondershare Recoverit - Data Recovery Utility for Windows 10/11</h1>

<p align="center"><i>Wondershare Recoverit scans local drives, memory cards and removable media for deleted or formatted files. The Windows build adds video repair and partition recovery alongside standard file restoration. Recovery runs against a selected volume and writes results to a destination you choose.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0891b2?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Wondershare Recoverit on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://abhisheke36.github.io/wondershare-recoverit-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Wondershare Recoverit is a data recovery application for Windows that reads storage volumes at the sector level to locate files that the filesystem no longer indexes. The Windows build installs a shell-integrated launcher, a disk scanning engine that operates on physical and logical drives, and a preview pane for inspecting recoverable file entries before saving them to a separate location. It works with internal HDDs and SSDs, USB drives, SD cards and memory cards mounted as drive letters.

On Windows the application requests elevation through the standard UAC prompt to open raw device handles, then presents candidate volumes through the same device enumeration that Disk Management uses. The product pre-configures scan scope (quick versus deep), file type filters and the default destination folder, while the user chooses the source volume, whether to run a quick or full scan, which file types to filter for, and where recovered output is written. Video repair and partition recovery are separate modes the user invokes explicitly rather than default behaviours applied at launch.

## Capabilities

* Opens raw device handles through elevated UAC to read sectors below the filesystem layer on physical disks and mounted volumes.
* Enumerates attached drives and removable media through the Windows device list and shows each candidate with its filesystem label and capacity.
* Scans by file signature so that entries missing from the $MFT and FAT directory tables can still be located and listed.
* Filters scan output by file extension and provides a preview pane for images, video and documents before any write occurs.
* Restores selected files to a user-chosen destination on a different volume, leaving the source drive untouched during the save step.
* Includes a video repair mode that rebuilds headers of damaged video files and a partition recovery mode that searches for lost partition tables.
* Writes a scan session log and resume state under the local application data folder so an interrupted scan can be continued.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.4 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 1024x768 display, no dedicated GPU | DirectX 11 capable display adapter |
| Storage | 300 MB for installation | 500 MB free plus space for recovered output on a separate drive |
| Source media | One attached drive or memory card | Source volume plus a separate destination volume for recovery |

## Edition Comparison

| Edition | Scans per licence | File types recovered | Video repair | Partition recovery | When to pick |
|---|---|---|---|---|---|
| Free trial | Unlimited preview | Preview only, no save | No | No | Evaluating scan results before purchase |
| Standard (annual) | Unlimited | All supported types | No | No | Deleted file and formatted drive recovery on one PC |
| Professional (annual) | Unlimited | All supported types | Yes (limited clips) | Yes | Recovering damaged video files or lost partitions |
| Ultimate (annual) | Unlimited | All supported types plus add-on toolkit | Yes (unlimited clips) | Yes | Office data rescue across multiple drive failures |

Pick the Standard edition for ordinary deleted-file work, and step up to Professional when video repair or partition table search is needed. Ultimate applies when recovery spans several drives or includes the extra repair toolkit.

## Configuration Reference

Wondershare Recoverit stores scan sessions, caches and logs under the user profile and the shared program data folder.

| Path | Purpose |
|---|---|
| `%APPDATA%\Wondershare\Recoverit` | Per-user settings, scan history and saved recovery session metadata |
| `%LOCALAPPDATA%\Wondershare\Recoverit\Cache` | Thumbnail cache and preview render cache for scanned files |
| `%LOCALAPPDATA%\Wondershare\Recoverit\Logs` | Application and scanning engine logs |
| `%PROGRAMDATA%\Wondershare\Recoverit` | Shared configuration, licence activation state and installed module registry |
| `%PROGRAMDATA%\Wondershare\Recoverit\Repair` | Working files for the video repair module |
| `%LOCALAPPDATA%\Wondershare\Recoverit\Temp` | Temporary extraction buffers used during save and repair operations |

## Everyday Usage

* Launch the application from the Start menu, accept the UAC prompt, and pick the source drive from the device list before starting a scan.
* Choose Quick Scan for recently deleted files or switch to Deep Scan when the filesystem index no longer holds the entries.
* Apply the file type filter in the left panel and use the preview pane to confirm which entries are intact before selecting them.
* Set the output path to a different volume than the source, then press Recover to write the selected files to that destination.

## FAQ

### Does Recoverit write anything to the drive being scanned?

The scanning engine reads the source volume through a raw device handle and does not write to it. The save step is directed to a destination folder you select, and the application warns when that destination sits on the same physical disk as the source.

### Can it recover files from a drive that Windows no longer assigns a letter to?

The device list includes volumes without a mounted drive letter as long as the physical disk is detected. Partition recovery mode can search an unlettered disk for former partition boundaries and present a candidate volume for scanning.

### What does the video repair mode actually fix?

It rebuilds container and codec headers of damaged video files, such as clips truncated by a power loss or camera write error. It works on the file itself, so the damaged copy is read and a repaired output is written to a separate path.

### Do I need to keep the licence active to open files I already recovered?

Recovered files are written to disk in their original formats and are not wrapped in a proprietary container. Once saved, they open in any application that supports the file type without Recoverit being installed or licensed.

## Notes

Wondershare and Recoverit are trademarks of Wondershare Technology Group. Windows is a trademark of Microsoft Corporation. This page describes the Windows build of Wondershare Recoverit and is not an official product document.