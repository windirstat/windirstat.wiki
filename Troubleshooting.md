# Troubleshooting

Use this page when results look incomplete, scans are slow, or cleanup actions do not behave as expected.

## A Scan Misses Files or Shows Access Problems

Try these steps:

1. Run **File > Run Elevated** and rescan.
2. Keep **Settings > Advanced > Use Backup / Restore Privileges** enabled.
3. Check whether path, name, logical-size, or last-modified-age filters are active.
4. Check whether hidden or protected file and directory exclusions are enabled. Also check
   **Settings > Advanced > Ignored by Dropbox** if Dropbox-marked items are missing.
5. For full local NTFS drive scans, enable **Use accelerated scanning**.

Some files remain inaccessible even with elevation because they are locked, protected by another driver, or changing during the scan.

## Unknown Space Is Large

`<Unknown>` means WinDirStat could not map all used drive space to scanned files.

Common causes:

- Volume Shadow Copy storage.
- File-system metadata.
- Inaccessible protected folders.
- Filters or exclusions.
- Reparse points and mounted volumes.
- Files created or deleted during the scan.
- Hardlinks and other allocation behavior.

To investigate, rescan elevated, clear filters, leave hardlink processing enabled, and compare physical size with logical size. If shadow copies are the cause, review [[Advanced Topics|Advanced-Topics]] before deleting them.

## Accelerated Scanning Is Unavailable

Accelerated scanning needs an elevated process and a local NTFS drive scan. It does not apply to network locations, non-NTFS volumes, or ordinary folder-only scans.

If accelerated scanning cannot read the MFT, WinDirStat uses the normal scanner. MTP portable devices use their
own scanner and do not support NTFS acceleration. **Stop** can cancel an accelerated scan while MFT records are
still loading.

## Scans Are Slow

Common reasons:

- Duplicate detection is enabled.
- The target is a network drive.
- Antivirus or backup software is inspecting reads.
- The drive is slow, busy, or failing.
- Reparse-point exclusions were disabled.
- Many tiny files are present.

For a quick overview, disable duplicate scanning, scan a smaller folder, and keep the default reparse-point exclusions enabled.

Check the process priority in **Settings > Advanced**. Lower CPU and I/O priority can reduce interference with
other work but may lengthen scans. Optional sparse duplicate hashing reduces large-file reads, but produces
probable matches; see [[Search, Filters, and Duplicates|Search-Filters-and-Duplicates]].

## Cloud Files Download Unexpectedly

Duplicate detection reads file contents for hashing. Cloud placeholders may download when read.

Keep **Settings > Advanced > Skip reading cloud links during duplicate detection** enabled if you do not want WinDirStat to download cloud files.

## Duplicate Files Are Missing

Check these points:

- Duplicate detection must be enabled before the scan starts.
- Files must have the same logical size and matching content hash.
- Cloud placeholders may be skipped.
- Files that cannot be read cannot be hashed.
- **Probable duplicates** are sampled matches. Disable sparse hashing and rescan when you need full-content
  verification. Applying a changed algorithm or sparse-hash setting starts a fresh scan when duplicate detection is enabled.

If **Deduplicate with Hardlink** is disabled, wait for scanning to settle, select at least two duplicate files
on the same logical volume, and check that the selection contains no sampled matches or MTP files.
Each selected hash group needs at least two selected files for a replacement to occur.

## Search Does Not Find an Expected File

Search matches file or folder names, not full paths. If you need path-level control, use scan filters instead.
It searches the scanned results, so items excluded from the scan cannot appear.

Also check:

- Regex mode is off unless you intentionally wrote a regex.
- **Search Whole Phrase** is not too strict.
- Case sensitivity is set correctly.
- The result limit was not reached.
- The **Files / Folders**, logical-size, physical-size, and **Owner** criteria allow the item.
  Saved size and owner criteria continue to apply when you reopen the Search dialog.

A plus sign marks incomplete results after a limit, cancellation, or pruning after a refresh. WinDirStat keeps
the largest logical-size matches when limited. Run the search again after refreshing the scan.
The size totals cover the displayed results and matching folders' contents, with nested matches counted once;
they are not totals for omitted matches.

## Portable Device Results or Commands Are Unavailable

MTP support requires the device to be visible and accessible through Windows. Connect and unlock the device,
enable its file-transfer mode if needed, and check that you can browse its files in Explorer. Reopen the Select
Drives dialog and choose it under **Individual Drives**; **All Local Drives** does not include portable devices.

Keep the device connected during scanning and file operations. Refresh the containing folder or device if an
MTP file changed. MTP physical size uses the device's reported file size; allocation details and capacity
information may differ from a local filesystem. Filesystem-only actions such as compression, hardlinks,
permissions scanning, and console launch are unavailable for these items.

## Remote Volume Statistics Are Unavailable

Volume and free-space queries for administrative shares such as `\\server\C$` depend on access to the remote
share and on the information returned by Windows. Check that the same account can access the share in Explorer.
Other network folders may not expose whole-volume statistics.

## A Cleanup Action Did Not Update the View

Run **File > Refresh Selected** on the affected folder or **File > Refresh All** for the full target. External tools and some Windows operations may change files after WinDirStat's scan snapshot was created.

## Delete or Move Fails

Possible causes:

- The file is open in another program.
- Administrator rights are required.
- The file is protected by Windows, antivirus, sync software, or permissions.
- The path no longer exists because it changed after the scan.

Try selecting the item in Explorer, closing the owning program, then refreshing the WinDirStat result.

## Deleted-File Recovery Is Unavailable or Incomplete

**Tools > Recover Deleted Files** requires **File > Run Elevated**. Its drive list includes accessible local NTFS, exFAT, and FAT drives; network shares and MTP devices are not recovery sources. Deleted files may be absent or unusable when metadata or data has been overwritten, trimmed, or is unsupported. See [[Recovering Deleted Files|Recovering-Files]] for the workflow, assessments, and filesystem limits.

## Settings Seem Broken

Use **Settings > Advanced > Reset All Preferences** to restart WinDirStat with preferences cleared. In portable mode, settings are stored in `WinDirStat.ini` beside the executable; otherwise they are stored under the user's WinDirStat registry settings.

## Still Need Help

Open [[Report Bugs and Feedback|Report-Bugs]] and include the exact WinDirStat version, scan target type, whether WinDirStat was elevated, whether accelerated scanning or duplicate detection was enabled, and the exact steps that led to the problem.
