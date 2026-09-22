# Search, Filters, and Duplicates

Search, filters, and duplicate detection answer different questions:

- Use **Search** after a scan when you want to find files or folders by name.
- Use **Filters** before a scan when you want to limit what WinDirStat reads.
- Use **Duplicate detection** during a scan when you want to find files with matching content.

## Search

Open **Edit > Search** or press `Ctrl+F`.

| Option | Meaning |
| --- | --- |
| **Search Term** | The name pattern to find. Search matches file or folder names, not full paths. |
| **Use Regular Expressions** | Treat the search term as a regular expression instead of a glob-style pattern. |
| **Case Sensitive Search** | Match uppercase and lowercase exactly. |
| **Search Whole Phrase** | Require the whole item name to match instead of searching within it. |

Without regex mode, `*` matches any number of characters and `?` matches one character.

Examples:

| Goal | Search term |
| --- | --- |
| Find ISO images | `*.iso` |
| Find log files | `*.log` |
| Find Visual Studio symbol files | `*.pdb` |
| Find files containing "backup" | `backup` |

The search result count is limited by the configured maximum. A plus sign beside the **Search Results** count
means the list is incomplete: the result limit was reached, the search was canceled, or results were removed
after a refresh. Run the search again after refreshing items to get an updated result list.

### Size, Item Type, and Owner

Combine the name pattern with any of these filters. Leave the search term empty to search by the other criteria alone.

| Option | Meaning |
| --- | --- |
| **Logical Size** | An inclusive minimum and maximum content size. |
| **Physical Size** | An inclusive minimum and maximum allocated size. |
| **Files / Folders** | Search files, folders, or both. The folder option also includes drive roots. |
| **Owner** | A case-insensitive substring of the owner name; this field does not use glob or regex syntax. |

Size fields accept whole numbers with units from bytes through TiB. Leave either bound blank for no limit in
that direction. Both size ranges apply when both are filled in. Folder ranges use the folder's scanned totals.
Owner lookups may take additional time and depend on permission to read the item's owner information.

For example, to find large ISO images, enter `*.iso`, select **Files**, clear **Folders**, and set the minimum
**Logical Size** to `4` GiB. To search for a user's items regardless of name, leave the search term empty and
enter part of the account name in **Owner**.

When the result limit is reached, WinDirStat retains the matches with the largest logical sizes.
The **Search Results** root shows logical and physical size totals for the displayed results, including the
contents of matching folders. Nested matches contribute only once, so a matching folder and its matching
children do not inflate these totals. Totals for a limited or canceled search do not represent every match.

## Search From the Extension List

Double-click an extension in the extension list, or right-click it and choose the extension search command.
WinDirStat searches for files with that extension and opens the **Search Results** tab. This shortcut searches
files without applying the size or owner criteria saved in the Search dialog.

Use this when the extension list shows a large file type and you want to inspect the matching files directly.

## Scan Filters

Open **Options > Settings > Filtering**, or use the filter button in the Select Drives dialog.

Put one pattern per line.

| Filter | What it matches |
| --- | --- |
| **Folder paths to include** | Full folder paths that should be scanned. Matching folders and descendants are included. Ancestors may be traversed so WinDirStat can reach the included folder. |
| **Folder paths to exclude** | Full folder paths that should be skipped. Matching folders and descendants are excluded. |
| **File name patterns to include** | File names that should appear in results. |
| **File name patterns to exclude** | File names that should be omitted. |
| **Exclude files by size** | Files with logical size less than or greater than the selected threshold are omitted. |
| **Exclude files by age** | Files with age less than or greater than the selected number of days since last modification are omitted. |

Excludes take precedence over includes. If the same item matches both, it is excluded. Changes to filtering
settings apply through a fresh scan; they are not just a display filter. You can also right-click a scanned
item and use **Add to Exclusion Filter**.

### Size and Age Comparisons

**Exclude files by size** and **Exclude files by age** each have a `<` or `>` selector. Size uses logical bytes;
age uses time since the file's last modification. The comparison is strict: a value equal to the threshold is
not excluded by that rule. Set the size or age threshold to `0` to disable that rule.

| Rule | Result |
| --- | --- |
| Size `< 10 MiB` | Exclude files smaller than 10 MiB. |
| Size `> 1 GiB` | Exclude files larger than 1 GiB. |
| Age `> 30 days` | Exclude files last modified more than 30 days ago. |
| Age `< 7 days` | Exclude files modified within the last 7 days. |

### Dropbox Exclusion

Enable **Settings > Advanced > Ignored by Dropbox** to omit files and folders carrying a nonempty
`com.dropbox.ignored` alternate data stream. This option is disabled by default and applies to both normal and
accelerated filesystem scans. It identifies the on-disk ignored marker, not general Dropbox sync status.
It is separate from skipping cloud-file reads during duplicate detection.

## Glob Filter Examples

By default, filters use glob-style patterns. Matching is case-insensitive.

Scan only one project folder and skip build output:

```text
Folder paths to include:
V:\Projects\WinDirStat

Folder paths to exclude:
V:\Projects\WinDirStat\build
V:\Projects\WinDirStat\intermediate

File name patterns to exclude:
*.obj
*.pdb
*.tmp
```

Scan only source files in a folder:

```text
Folder paths to include:
C:\Projects\Example

File name patterns to include:
*.cpp
*.h
*.rc
```

## Regex Filter Examples

Enable **Use regular expression instead of glob patterns** to use regular expressions. Folder filters match full folder paths and also apply to descendants. File filters match file names.

```text
Folder paths to include:
^V:\\Projects\\WinDirStat$

Folder paths to exclude:
^V:\\Projects\\WinDirStat\\(build|intermediate)$

File name patterns to include:
.*\.(cpp|h|rc)$

File name patterns to exclude:
.*\.(obj|pdb|tmp)$
```

In regex mode, plain Windows paths such as `V:\Folder` are accepted for path filters, but escaping backslashes as `V:\\Folder` is usually clearer in examples.

## Duplicate Detection

Enable **Scan for duplicate files** before starting a scan. WinDirStat groups candidate files by logical size, then hashes matching-size files to confirm duplicate content.

Duplicate results appear in the **Duplicate Files** tab. Parent rows are hash groups; child rows are the matching files.

Use duplicate detection when:

- You need to find repeated downloads, media files, installers, or archives.
- You want a duplicate CSV or JSON report.
- You are willing to trade scan time for content verification.

Avoid duplicate detection when you only need a quick space overview.

### Hash Algorithms

Choose **Settings > Advanced > Hash algorithm** to select MD5, SHA1, SHA256, SHA384, SHA512, or xxHash.
xxHash uses XXH3 and is the default. Applying a different algorithm while duplicate detection is enabled starts
a fresh scan so all candidates use the same algorithm.

### Sparse Hashes

**Settings > Advanced > Use sparse hashes for duplicate detection in files over 64 MiB** is disabled by default.
When enabled, the final duplicate check for these large files hashes four 1 MiB samples spread across the file,
including its beginning and end. Files of 64 MiB or less still receive a full-content hash.

Sampled matches appear as **Probable duplicates**. They may differ in the unexamined portions, and a sampled
hash is not a full-file checksum. **Deduplicate with Hardlink** is unavailable for selections containing sampled
matches. Disable sparse hashing and rescan to obtain full-content duplicate groups before deduplicating them.
Applying a changed sparse-hash setting while duplicate detection is enabled also starts a fresh scan.

## Cloud Files

Cloud placeholders can download when read. By default, WinDirStat skips cloud links during duplicate detection and can show a warning. This avoids unexpected downloads.

Change this only when you intentionally want WinDirStat to read cloud-backed files.

## Hashes and Hardlink Deduplication

Use **Edit > Compute Hash** or `Ctrl+H` to compute the available full-file hashes for the selected file.
This command shows progress and can be canceled. It remains a full-file operation when sparse duplicate
hashing is enabled.

Use **Clean Up > Deduplicate with Hardlink** from the Duplicate Files tab after the scan has settled, with at
least two duplicate files selected on the same logical volume. Selections must contain full-content matches;
sampled matches and MTP files are not eligible.

You can select files from more than one hash group. Within each group, the first selected file is retained as
the source, and the other selected paths become hardlinks to it. Groups with only one selected file are unchanged.

Hardlinks share one file record. Editing one hardlinked path changes the same underlying file seen through the other paths. Use this only for files that should remain identical.
