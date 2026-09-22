# Advanced Topics

This page explains terms that appear in WinDirStat results, settings, and cleanup commands.

## Logical Size and Physical Size

**Logical Size** is the file's content length. It is the size most applications report.

**Physical Size** is the disk allocation used by the file. It can be smaller or larger than logical size because of compression, sparse allocation, cluster size, hardlinks, deduplication, or file-system metadata.

Use physical size when you want to understand actual disk pressure. Use logical size when you want to compare content sizes independent of storage behavior.

For MTP portable devices, both sizes use the content size reported by the device. **Physical Size** does not measure
its underlying disk allocation. See [Scanning](Scanning) for device-specific limits.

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

MFT record loading can be cancelled from the scan controls.

## Reparse Points

Reparse points are file-system links or special entries. Common examples are symbolic links, junctions, and volume mount points.

WinDirStat excludes many reparse points by default because following them can double-count data or create scan loops. Disable these exclusions only when you deliberately want to follow those links.

## Hardlinks

Hardlinks are multiple file names that point to one underlying file record. The file's data is stored once, but it can appear in several directories.

When hardlink processing is enabled, WinDirStat can avoid counting the same physical allocation repeatedly and can
show hardlink information. Files joined with **Deduplicate with Hardlink** share their data: modifying one linked
path changes the content visible through the others. Deleting one name does not free the data while other links remain.
See [Cleaning Up](Cleaning-Up#storage-actions) for selection requirements.

Deduplication handles each selected hash group separately, retaining a source within each group.

## Cloud Files

Cloud providers can leave placeholder files on disk. Reading placeholder contents may download the file.

WinDirStat can skip cloud links during duplicate detection to prevent accidental downloads. A skipped cloud file may still appear in the normal scan, but it is not hashed for duplicate matching.

## Permissions Scanning

After the disk scan finishes, choose **Tools > Scan Permissions** to open the Permissions tab and scan the file tree.
This reads allow and deny entries in each accessible item's discretionary access control list (DACL).

- Scan roots include inherited and explicit entries; descendants list only explicit entries.
- Columns identify the path, account, allow/deny access, summarized rights, and the scope the entry applies to.
- **Inherited** reports whether inheritance is enabled on the item. It does not identify whether an individual row
  was inherited. **No** indicates a protected DACL with inheritance disabled.
- Rights are summarized as Full Control, Modify, Read & Execute, Read, Write, or Special. Special entries also show
  the access mask in the view; exported reports include a separate **Access Mask** field.

These are permission entries, not an effective-access calculation for a user. Entries that cannot be read are absent,
so an empty result does not prove that every path has no permissions. Elevation may expose additional accessible items.

Under **Options > Settings > Permissions**, configure up to five highlight rules by account pattern, permission level,
and color. Account patterns use case-insensitive regular-expression searches; the first matching rule supplies the
color. A permission level matches entries containing those rights, while **Any** matches any permission level.
The separate exclusion expression omits matching accounts from new permission scans and reports. Rescan after changing
that exclusion.

Use **File > Save Permissions To CSV/JSON...** to export the results, or `/SavePermsTo` for automation.
See [Command Line and Export](Command-Line-and-CSV#save-permissions) for examples and report fields.

Permissions scanning applies to file-system paths; MTP shell items are skipped.

## Storage Analytics and Cost Estimates

After scanning, choose **Tools > Storage Analytics**. The view groups files into **Hot**, **Cool**, **Cold**, and
**Archive** tiers by time since their last change and shows file counts, logical sizes, and estimated monthly costs.
Age is based on modification time, not the last time someone read the file.

1. Enter increasing age thresholds in days for the cooler tiers. Leave a threshold blank to disable that tier.
2. Choose KiB, MiB, GiB, or TiB and enter a nonnegative cost per selected unit per month for each active tier.
3. Select **Recalculate** after changing thresholds or prices.

Each file goes into the oldest active tier whose threshold it meets; remaining files stay in Hot. The view compares
the cost of storing everything in Hot with the total of the configured tier costs, and displays the estimated savings.
Changing the unit rescales the entered prices.

Use your own prices and retention assumptions. This is a model based on scanned logical bytes; it does not move files,
configure a storage service, or include retrieval, transaction, or other charges. Filters and missing scan data affect
the estimate.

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
