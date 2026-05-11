# Troubleshooting

Use this page when results look incomplete, scans are slow, or cleanup actions do not behave as expected.

## A Scan Misses Files or Shows Access Problems

Try these steps:

1. Run **File > Run Elevated** and rescan.
2. Keep **Settings > Advanced > Use Backup / Restore Privileges** enabled.
3. Check whether filters are active.
4. Check whether hidden or protected file and directory exclusions are enabled.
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

If accelerated scanning cannot read the MFT, WinDirStat uses the normal scanner.

## Scans Are Slow

Common reasons:

- Duplicate detection is enabled.
- The target is a network drive.
- Antivirus or backup software is inspecting reads.
- The drive is slow, busy, or failing.
- Reparse-point exclusions were disabled.
- Many tiny files are present.

For a quick overview, disable duplicate scanning, scan a smaller folder, and keep the default reparse-point exclusions enabled.

## Cloud Files Download Unexpectedly

Duplicate detection reads file contents for hashing. Cloud placeholders may download when read.

Keep **Settings > Advanced > Skip reading cloud links during duplicate detection** enabled if you do not want WinDirStat to download cloud files.

## Duplicate Files Are Missing

Check these points:

- Duplicate detection must be enabled before the scan starts.
- Files must have the same logical size and matching content hash.
- Cloud placeholders may be skipped.
- Files that cannot be read cannot be hashed.
- Changing the hash algorithm requires a rescan when duplicate detection is enabled.

## Search Does Not Find an Expected File

Search matches file names, not full paths. If you need path-level control, use scan filters instead.

Also check:

- Regex mode is off unless you intentionally wrote a regex.
- **Search Whole Phrase** is not too strict.
- Case sensitivity is set correctly.
- The result limit was not reached.

## A Cleanup Action Did Not Update the View

Run **File > Refresh Selected** on the affected folder or **File > Refresh All** for the full target. External tools and some Windows operations may change files after WinDirStat's scan snapshot was created.

## Delete or Move Fails

Possible causes:

- The file is open in another program.
- Administrator rights are required.
- The file is protected by Windows, antivirus, sync software, or permissions.
- The path no longer exists because it changed after the scan.

Try selecting the item in Explorer, closing the owning program, then refreshing the WinDirStat result.

## Settings Seem Broken

Use **Settings > Advanced > Reset All Preferences** to restart WinDirStat with preferences cleared. In portable mode, settings are stored in `WinDirStat.ini` beside the executable; otherwise they are stored under the user's WinDirStat registry settings.

## Still Need Help

Open [[Report Bugs and Feedback|Report-Bugs]] and include the scan target type, whether WinDirStat was elevated, whether accelerated scanning or duplicate detection was enabled, and the exact steps that led to the problem.
