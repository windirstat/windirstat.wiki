# Scanning

Scanning builds the result tree that all other views use. Good scan choices make the results faster, more accurate, and easier to understand.

## Choose a Target

| Target | Use it when |
| --- | --- |
| **All Local Drives** | You want a whole-PC overview of local storage. Network and SUBST drives are not included in this option. |
| **Individual Drives** | You want one or more specific drives, including removable, network, optical, or RAM drives shown in the list. |
| **Individual Folder** | You already know which folder or UNC path you want to inspect. |
| Command-line path | You want to start a scan from a script, shortcut, terminal, or Explorer context menu. |

The drive list shows each accessible drive's total space, free space, and used percentage. Double-clicking a drive in the list starts a scan for that drive.

## Elevated Scans

Running elevated can improve scan completeness and enables features that require administrative access. WinDirStat can prompt you to relaunch elevated, and **File > Run Elevated** can relaunch the current scan target with administrator rights.

Use elevation when:

- You are scanning protected system folders.
- You want accelerated scanning on local NTFS drives.
- You need cleanup actions that require administrative rights.
- You want WinDirStat to enable Backup and Restore privileges for more complete reads.

When WinDirStat is elevated, it can also copy user drive mappings so mapped network drives remain available.

## Accelerated Scanning

**Use accelerated scanning** reads the NTFS Master File Table directly for drive scans. This can be much faster than walking every folder through normal directory enumeration.

Use accelerated scanning when:

- The target is a local NTFS drive.
- WinDirStat is running elevated.
- You want the fastest full-drive scan.

WinDirStat falls back to normal scanning if accelerated scanning cannot be used. Folder-only scans, network scans, and non-NTFS volumes use the normal scanner.

## Duplicate Scans

Enable **Scan for duplicate files** in the Select Drives dialog before starting the scan. Duplicate detection first groups files by logical size, then hashes matching-size files to confirm duplicate content.

Duplicate scanning can be expensive on large drives. If cloud-file skipping is enabled, WinDirStat avoids reading cloud placeholders so duplicate detection does not force files to download.

## Filters

Filters are scan-time rules. They can include or exclude folder paths, include or exclude file names, and exclude files below a minimum size. Filters are saved settings, so remember to clear them before a broad scan.

Use the filter button in the Select Drives dialog, or open **Options > Settings > Filtering**. See [[Search, Filters, and Duplicates|Search-Filters-and-Duplicates]] for examples.

## Reparse Points and Exclusions

By default, WinDirStat excludes volume mount points, junctions, directory symbolic links, and file symbolic links. This avoids double-counting and prevents scans from following paths that can loop back into already-scanned locations.

Only disable these exclusions when you understand the folder structure and want WinDirStat to follow those links.

## Scan Controls

| Command | Use it for |
| --- | --- |
| **Suspend** | Pause scan worker threads temporarily. |
| **Resume** | Continue a suspended scan. |
| **Stop** | Cancel the current scan. |
| **Refresh Selected** | Rescan the selected item or subtree. |
| **Refresh All** | Rescan the full target. |

Refresh after cleanup actions when you want the tree, extension list, and treemap to reflect current disk contents.
