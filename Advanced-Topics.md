# Advanced Topics

This page explains terms that appear in WinDirStat results, settings, and cleanup commands.

## Logical Size and Physical Size

**Logical Size** is the file's content length. It is the size most applications report.

**Physical Size** is the disk allocation used by the file. It can be smaller or larger than logical size because of compression, sparse allocation, cluster size, hardlinks, deduplication, or file-system metadata.

Use physical size when you want to understand actual disk pressure. Use logical size when you want to compare content sizes independent of storage behavior.

## Free Space and Unknown Space

`<Free Space>` is space Windows reports as free.

`<Unknown>` is space WinDirStat cannot account for by summing scanned files. Common causes include:

- File-system metadata.
- Volume Shadow Copy storage.
- Files skipped because of permissions or filters.
- Files changed while the scan was running.
- Reparse points and hardlinks.
- Protected operating system data.

If unknown space is unexpectedly high, try running elevated, clearing filters, enabling the default reparse-point exclusions, and rescanning.

## Elevated Privileges

Elevation lets WinDirStat request administrative access. When **Use Backup / Restore Privileges** is enabled, an elevated WinDirStat can read more protected file metadata than a normal process.

Elevation also enables accelerated scanning and several cleanup tools. It does not make every file safe to delete.

## Accelerated MFT Scanning

The accelerated scanner reads the NTFS Master File Table (MFT) directly for full local NTFS drive scans. The MFT is NTFS's main file index.

Benefits:

- Faster full-drive scans.
- Better access to metadata on NTFS volumes.
- Less overhead than opening every directory through the normal API.

Limits:

- Requires an elevated process.
- Applies to local NTFS drive scans, not ordinary folder-only scans.
- Falls back to normal scanning if the MFT cannot be read.
- Does not replace duplicate detection; duplicate detection still reads file contents for hashing.

## Reparse Points

Reparse points are file-system links or special entries. Common examples are symbolic links, junctions, and volume mount points.

WinDirStat excludes many reparse points by default because following them can double-count data or create scan loops. Disable these exclusions only when you deliberately want to follow those links.

## Hardlinks

Hardlinks are multiple file names that point to one underlying file record. The file's data is stored once, but it can appear in several directories.

When hardlink processing is enabled, WinDirStat can avoid counting the same physical allocation repeatedly and can show hardlink information. If you deduplicate duplicate files with hardlinks, all selected paths become names for the same file data.

## Cloud Files

Cloud providers can leave placeholder files on disk. Reading placeholder contents may download the file.

WinDirStat can skip cloud links during duplicate detection to prevent accidental downloads. A skipped cloud file may still appear in the normal scan, but it is not hashed for duplicate matching.

## Hibernate File

`hiberfil.sys` stores hibernation state on the system drive. Windows can also use it for Fast Startup.

**Disable Hibernate File** disables hibernation and removes this file. This can free significant space, but Hibernate and Fast Startup stop working until hibernation is re-enabled outside WinDirStat.

## Volume Shadow Copies

Volume Shadow Copies are snapshots used by System Restore, Previous Versions, backup tools, and other Windows services.

They can use noticeable disk space but may not appear as ordinary files. **Remove Volume Shadow Copies** deletes existing shadow copies. This can remove restore points and previous-version recovery data.

**Create Shadow Copy** creates a new client-accessible snapshot for a selected drive. It is an administrative maintenance action, not a backup by itself.

## Mark-of-the-Web

Mark-of-the-Web (MOTW) is usually stored in a `Zone.Identifier` alternate data stream. Windows and applications use it to identify files downloaded from the internet.

**Remove Mark-Of-The-Web Tags** deletes those streams under the selected items. This can stop downloaded-file warnings, but it also removes a useful safety signal. Use it only for trusted files.

Removing MOTW does not scan a file, verify its publisher, or make it safe. It only removes the metadata Windows uses to remember where the file came from.

## NTFS Compression

Compression can reduce physical size without changing logical size.

| Algorithm | Typical use |
| --- | --- |
| **LZNT1** | Standard NTFS compression with broad compatibility. |
| **XPRESS4K/8K/16K** | Modern Windows compression options with different block sizes. |
| **LZX** | Stronger compression, best for rarely changed files. |
| **No compression** | Remove compression or external backing. |

Compressed files may be slower to read or write. Files that are already compressed, encrypted, or random-looking may not shrink much.

Compression is most useful for files that are rarely modified. It is usually a poor fit for active databases, frequently written logs, virtual machine disks, source-control working trees, and files that are already compressed such as `.zip`, `.7z`, `.jpg`, `.mp4`, and many installers.

## Sparse Files

Sparse files store long zero-byte ranges without allocating disk clusters for them. This is useful for some virtual disks, databases, logs, and generated files.

**Sparsify File** scans selected files for large zero ranges and deallocates those ranges. The logical size stays the same, but physical size can drop.

## VHDX Optimization

**Optimize VHD Files** compacts selected `.vhdx` files. It can reduce the host file's physical size when free space inside the virtual disk has been released, zeroed, or trimmed.

It does not delete files inside the virtual disk. It compacts the container file.
