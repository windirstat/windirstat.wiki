# Filtering

WinDirStat can filter a scan before the result tree is built. This is useful when you want to inspect only part of a drive, ignore known noisy folders, or export a smaller CSV with `/SaveToCSV`.

Open the **Filtering** page from the drive selection dialog or from the Options dialog. Put one pattern per line in any of these boxes:

| Setting | What it matches |
| :------ | :-------------- |
| Folder paths to include | Folder paths that should be scanned. Matching folders and their descendants are included. Ancestor folders may be traversed only so WinDirStat can reach the included folder. |
| Folder paths to exclude | Folder paths that should not be scanned. Matching folders and their descendants are skipped. |
| File name patterns to include | File names that should appear in the results. Folders are still shown as needed to contain matching files. |
| File name patterns to exclude | File names that should not appear in the results. |
| Exclude files less than | Files smaller than the selected size are omitted. |

Excludes always take precedence over includes. If the same folder or file matches both an include and an exclude, it is excluded.

## Glob Patterns

By default, filters use glob-style patterns. Use `*` for any number of characters and `?` for one character. Matching is case-insensitive. For folder filters, write full paths. For file filters, write file names or file-name patterns.

Example: scan only `V:\Folder`, but ignore build output and temporary files:

| Setting | Value |
| :------ | :---- |
| Folder paths to include | `V:\Folder` |
| Folder paths to exclude | `V:\Folder\bin`<br>`V:\Folder\obj` |
| File name patterns to exclude | `*.tmp`<br>`*.log` |

Expected behavior:

- WinDirStat scans `V:\Folder` and its descendants.
- Sibling folders under `V:\` are not scanned just because the scan target is `V:\`.
- A sibling such as `V:\Folder2` is not included by the exact `V:\Folder` include rule.
- `V:\Folder\bin`, `V:\Folder\obj`, and everything below them are skipped.
- Files ending in `.tmp` or `.log` do not appear in the results.

More glob examples:

```text
Folder paths to include:
C:\Users\Alice\Documents
C:\Projects\WinDirStat*

Folder paths to exclude:
C:\Users\Alice\Documents\Archive
C:\Projects\WinDirStat*\build

File name patterns to include:
*.cpp
*.h

File name patterns to exclude:
*.obj
*.pdb
```

## Regular Expressions

Enable **Use regular expression instead of glob patterns** to treat filter entries as regular expressions. Regex matching is case-insensitive.

For folder filters, the expression is matched against the full folder path and also applies to descendants. For file filters, the expression is matched against the file name.

Example regex filters:

```text
Folder paths to include:
^V:\\Folder$

Folder paths to exclude:
^V:\\Folder\\(bin|obj)$

File name patterns to include:
.*\.(cpp|h)$

File name patterns to exclude:
.*\.(obj|pdb|tmp)$
```

In regex mode, ordinary Windows paths such as `V:\Folder` are accepted for folder filters, but escaping backslashes as `V:\\Folder` is also valid and often clearer in examples. Other regex metacharacters still have regex meaning, so escape characters such as `.`, `[`, `]`, `(`, and `)` when you want them to be literal.

## Command Line Scans

Filtering settings are saved settings. Command-line scans such as `/SaveToCSV` use the current filtering settings:

```text
windirstat.exe /SaveToCSV C:\Reports\folder-scan.csv V:\
```

If the include folder filter is `V:\Folder`, the CSV contains results for `V:\Folder` and matching descendants, not unrelated folders elsewhere on `V:\`. Excluded folders and excluded files should not appear in the CSV.
