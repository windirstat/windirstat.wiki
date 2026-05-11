# Search, Filters, and Duplicates

Search, filters, and duplicate detection answer different questions:

- Use **Search** after a scan when you want to find files by name.
- Use **Filters** before a scan when you want to limit what WinDirStat reads.
- Use **Duplicate detection** during a scan when you want to find files with matching content.

## Search

Open **Edit > Search** or press `Ctrl+F`.

| Option | Meaning |
| --- | --- |
| **Search Term** | The file-name pattern to find. Search matches file names, not full paths. |
| **Use Regular Expressions** | Treat the search term as a regular expression instead of a glob-style pattern. |
| **Case Sensitive Search** | Match uppercase and lowercase exactly. |
| **Search Whole Phrase** | Require the whole file name to match instead of searching within it. |

Without regex mode, `*` matches any number of characters and `?` matches one character.

Examples:

| Goal | Search term |
| --- | --- |
| Find ISO images | `*.iso` |
| Find log files | `*.log` |
| Find Visual Studio symbol files | `*.pdb` |
| Find files containing "backup" | `backup` |

The search result count is limited by the configured maximum. If the Search Results root shows a plus sign, more matches existed than the limit allowed.

## Search From the Extension List

Right-click an extension in the extension list and choose the extension search command. WinDirStat searches for files with that extension and opens the **Search Results** tab.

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
| **Exclude files less than** | Files smaller than the selected size are omitted. |

Excludes take precedence over includes. If the same item matches both, it is excluded.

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
- You want a duplicate CSV report.
- You are willing to trade scan time for content verification.

Avoid duplicate detection when you only need a quick space overview.

## Cloud Files

Cloud placeholders can download when read. By default, WinDirStat skips cloud links during duplicate detection and can show a warning. This avoids unexpected downloads.

Change this only when you intentionally want WinDirStat to read cloud-backed files.

## Hashes and Hardlink Deduplication

Use **Edit > Compute Hash** or `Ctrl+H` to compute common hashes for the selected file.

Use **Clean Up > Deduplicate with Hardlink** only from the Duplicate Files tab, with at least two duplicate files selected on the same logical volume. The first selected file is kept as the source, and the other selected paths are replaced with hardlinks to it.

Hardlinks share one file record. Editing one hardlinked path changes the same underlying file seen through the other paths. Use this only for files that should remain identical.
