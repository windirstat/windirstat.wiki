# Cleaning Up

WinDirStat can launch Explorer actions, delete files, move files, change NTFS storage features, and start Windows maintenance tools. Review selected paths carefully before running any cleanup command.

## Safe Cleanup Workflow

1. Scan the relevant drive or folder.
2. Sort by **Physical Size** or use the treemap to identify large items.
3. Select a suspicious item and use **Select in Explorer** or **Properties** to verify it.
4. Prefer **Delete (to Recycle Bin)** for ordinary files.
5. Use **Refresh Selected** after deleting, moving, compressing, or changing files.

Do not delete files from Windows, Program Files, application data, or profile folders unless you know what owns them.

## What Not to Delete

Do not use WinDirStat as a substitute for an uninstaller or Windows cleanup tool. Large files under system and application folders often belong to Windows, drivers, games, development tools, package managers, virtual machines, or cloud sync software.

For common space recovery, prefer these approaches before manual deletion:

| Situation | Safer first action |
| --- | --- |
| Installed applications are large | Use **Launch Program & Features** or Windows Settings to uninstall them. |
| Windows component storage is large | Use **Component Store Cleanup**. |
| Recycle Bin is large | Use **Empty Recycle Bin**. |
| Downloads or media are large | Review in Explorer, then move or delete known files. |
| Virtual disks are large | Clean space inside the VM first, then use **Optimize VHD Files** for `.vhdx` files. |

## Basic Item Actions

| Command | Shortcut | Use it for |
| --- | --- | --- |
| **Open** | `Enter` | Open the selected file or folder. |
| **Select in Explorer** | `Ctrl+E` | Open Explorer and select the item. |
| **Copy Path** | `Ctrl+C` | Copy selected path or paths to the clipboard. |
| **Command Prompt** | `Ctrl+P` | Open Command Prompt at the selected item's folder. |
| **PowerShell** | `Ctrl+S` | Open PowerShell at the selected item's folder. |
| **Properties** | `Alt+Enter` | Open Windows file properties. |
| **Move to** | `Ctrl+M` | Move selected items to a chosen folder. |
| **Delete (to Recycle Bin)** | `Delete` | Move selected items to the Recycle Bin. |
| **Delete Permanently** | `Shift+Delete` | Delete selected items without using the Recycle Bin. |
| **Empty Folder** | | Delete the contents of selected folders while leaving the folders. |

Permanent deletion is not easily reversible. Use it only when Recycle Bin deletion is inappropriate.

## Windows Cleanup Tools

| Command | What it does | Notes |
| --- | --- | --- |
| **Empty Recycle Bin** | Empties Recycle Bins for local drives. | WinDirStat updates Recycle Bin entries afterward when possible. |
| **Disable Hibernate File** | Disables Windows hibernation and removes `hiberfil.sys` from the system drive. | Do not use this if you rely on Hibernate or Fast Startup. Administrative rights may be required. |
| **Run Windows Disk Cleanup Utility** | Starts `cleanmgr.exe`. | Use it for Windows-managed cleanup categories. |
| **Launch Program & Features** | Opens the Windows app removal control panel. | Use it to uninstall software instead of deleting application folders manually. |
| **Component Store Cleanup** | Runs DISM cleanup commands. | `/AnalyzeComponentStore` reports. `/StartComponentCleanup` cleans. `/ResetBase` is more aggressive and prevents uninstalling existing component updates. |
| **Remove Cached Roaming Profiles** | Removes roaming user profiles that are not loaded. | Intended for managed machines. Review policy and user impact first. |
| **Remove Local Profiles** | Removes unloaded, non-special local user profiles. | Use with care on shared systems. |
| **Remove Volume Shadow Copies** | Deletes existing Volume Shadow Copies. | This can remove restore points and previous-version data. |

## Storage Actions

| Command | What it does | Use with care because |
| --- | --- | --- |
| **Compress > LZNT1** | Applies standard NTFS compression. | Best for ordinary NTFS compression compatibility. |
| **Compress > XPRESS4K/8K/16K** | Applies modern Windows file compression. | Useful for read-mostly files; compatibility and CPU cost vary. |
| **Compress > LZX** | Applies stronger modern compression. | Best for rarely changed files; can be slower to access. |
| **Compress > No compression** | Removes compression or external backing. | Physical size may increase. |
| **Sparsify File** | Converts long zero-byte ranges into sparse ranges. | Some tools copy sparse files as fully allocated files. |
| **Optimize VHD Files** | Compacts selected `.vhdx` files. | Works best after free space inside the virtual disk has been zeroed or trimmed. |
| **Remove Mark-Of-The-Web Tags** | Deletes `Zone.Identifier` alternate data streams. | This removes Windows "downloaded from the internet" warnings. Only use it for files you trust. |
| **Deduplicate with Hardlink** | Replaces duplicate files with hardlinks to the first selected file. | Hardlinked paths share one underlying file; edits affect all links. |

Compression and sparse operations are file-system features. They reduce physical allocation only when the file system and file contents allow it.

## Tools Menu

The **Tools** menu includes maintenance actions by drive:

| Command | What it does |
| --- | --- |
| **Start File Watcher** | Shows a tab that records created, deleted, modified, and renamed files under the scanned target. |
| **Create Shadow Copy** | Creates a client-accessible Volume Shadow Copy for the selected drive. |
| **Defragment Volume** | Runs `DEFRAG.EXE <drive>: /O`. |
| **Check Disk** | Runs `CHKDSK.EXE <drive>: /F`. |

These tools may require elevation. Check Disk and defragmentation can take time and may affect system responsiveness.

## Custom Cleanups

Open **Options > Settings > Cleanups** to define custom cleanup commands. A custom cleanup can be enabled for drives, folders, files, or UNC paths.

Useful placeholders:

| Placeholder | Meaning |
| --- | --- |
| `%p` | Full path |
| `%n` | File or directory name without path |
| `%sp` | Subdirectory full path when recursing |
| `%sn` | Subdirectory name without path when recursing |

Enable confirmation prompts for commands that delete or modify files. Choose a refresh policy when the command changes the scanned tree.
