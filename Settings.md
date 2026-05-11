# Settings

Open **Options > Settings** to configure WinDirStat. Settings are saved between sessions. Some changes affect only future scans; others refresh or restart the interface.

## General

| Setting | Use it for |
| --- | --- |
| **Show sizes in GiB/MiB/KiB/bytes format** | Use binary size suffixes instead of raw byte counts. |
| **Run in portable mode** | Store settings in `WinDirStat.ini` beside the executable instead of the user registry. |
| **Automatically elevate on startup** | Relaunch with administrator rights when possible. |
| **Automatically resize columns** | Resize list columns after view changes. |
| **Add WinDirStat to Explorer right-click context menu** | Add WinDirStat to drive and folder context menus. This requires elevation to change the registration. |
| **List Style** | Toggle full-row selection, grid lines, and alternating stripes. |
| **Dark Mode** | Use dark mode, light mode, or the Windows setting. |
| **Language** | Choose the display language. A restart may be required. |
| **Use Windows settings for date, time, and number formatting** | Use Windows regional formatting for displayed values. |

## Filtering

Filters apply during scanning. They are persistent settings and also affect command-line CSV scans.

| Setting | Use it for |
| --- | --- |
| **Folder paths to exclude** | Skip matching folders and descendants. |
| **File name patterns to exclude** | Skip matching file names. |
| **Folder paths to include** | Scan only matching folders and descendants, while traversing needed ancestors. |
| **File name patterns to include** | Include only matching file names. |
| **Use regular expression instead of glob patterns** | Interpret entries as regex patterns instead of glob patterns. |
| **Exclude files less than** | Omit files smaller than the selected threshold. |

See [[Search, Filters, and Duplicates|Search-Filters-and-Duplicates]] for examples.

## Folder List

| Setting | Use it for |
| --- | --- |
| **Pacman Animation** | Show or hide scan animation in the tree. |
| **Show time spent during scan** | Display scan time information. |
| **Optional Columns** | Show or hide items, physical size, logical size, file count, folder count, last change, attributes, and owner. |
| **Size Proportion Color** | Choose the colors used for nested size bars in the file tree. |

## Treemap

| Setting | Use it for |
| --- | --- |
| **Brightness** | Adjust overall treemap brightness. |
| **Cushion Shading** | Adjust depth shading. |
| **Height** | Adjust the apparent height of cushions. |
| **Scale Factor** | Adjust treemap scaling. |
| **Style** | Choose **KDirStat** or **SequoiaView** rendering style. |
| **Show Grid** | Draw borders between rectangles. |
| **Grid Color** | Set grid color. |
| **Highlighting Border Color** | Set selection/highlight border color. |
| **Light Incidence** | Change the virtual light direction. |

Treemap menu commands also control visibility, logical-size mode, extension labels, and zoom.

## Cleanups

Custom cleanup entries add commands under **Clean Up > Custom Cleanup**.

| Setting | Use it for |
| --- | --- |
| **Enabled** | Show or hide the custom cleanup command. |
| **Title** | Menu text for the command. |
| **Command Line** | Program or command to run. |
| **Works for** | Limit the command to drives, folders, files, or UNC paths. |
| **Recurse into Subdirectories** | Run the command for each descendant item using `%sp` and `%sn`. |
| **Ask for Confirmation** | Prompt before running. Recommended for destructive commands. |
| **Show Console Window** | Show the console for command-line tools. |
| **Wait for Completion** | Wait before returning control to WinDirStat. Required for refresh policies. |
| **Refresh Policy** | Refresh nothing, the selected entry, or the parent after the command finishes. |

Placeholders:

| Placeholder | Meaning |
| --- | --- |
| `%p` | Full path |
| `%n` | File or directory name without path |
| `%sp` | Subdirectory full path |
| `%sn` | Subdirectory name without path |

## Prompts

| Setting | Use it for |
| --- | --- |
| **Show warning message before deleting files** | Confirm destructive deletes. Keep this enabled unless you have another safeguard. |
| **Show privileges elevation prompt** | Ask whether WinDirStat should relaunch elevated. |
| **Show cloud links warning prompt during duplicate detection** | Warn before cloud placeholders are skipped. |
| **Show Microsoft progress dialogs when moving or deleting files** | Use standard Windows progress UI for file operations. |

## Advanced

| Setting | Recommended default | Use it for |
| --- | --- | --- |
| **Use Backup / Restore Privileges** | On | Let elevated scans read more protected metadata. |
| **Skip reading cloud links during duplicate detection** | On | Avoid downloading cloud placeholders during hashing. |
| **Scan drives and display hardlink information** | On | Improve physical-size accounting for hardlinked files. |
| **Directory Scanning Exclusions: Volume Mount Points** | On | Avoid scanning mounted volumes through another path. |
| **Directory Scanning Exclusions: Junctions** | On | Avoid duplicate paths and loops. |
| **Directory Scanning Exclusions: Symbolic Links** | On | Avoid following linked directories by default. |
| **Directory Scanning Exclusions: Hidden** | Off | Skip hidden directories when enabled. |
| **Directory Scanning Exclusions: Protected** | Off | Skip hidden system directories when enabled. |
| **File Scanning Exclusions: Symbolic Links** | On | Avoid counting linked files by default. |
| **File Scanning Exclusions: Hidden** | Off | Skip hidden files when enabled. |
| **File Scanning Exclusions: Protected** | Off | Skip hidden system files when enabled. |
| **Threads per drive** | 4 | Control scan worker threads per volume. Higher is not always faster. |
| **Large files display count** | 50 | Control how many files appear in **Largest Files**. |
| **Folder history entries count** | 10 | Control saved folder history in the Select Drives dialog. |
| **Hash algorithm** | SHA512 | Choose the algorithm used by duplicate detection. |
| **Reset All Preferences** | | Restart WinDirStat with preferences cleared. |

Leave the default reparse-point exclusions enabled unless you specifically need to follow linked directories or mounted volumes.
