# Command Line and CSV

WinDirStat can scan targets from the command line, save scan results to CSV, load saved CSV results, and export duplicate reports.

## Scan Targets

```text
WinDirStat.exe C:\PathToScan
WinDirStat.exe C:\ D:\
WinDirStat.exe "\\server\share\folder"
```

Quote paths that contain spaces. Multiple paths can be supplied to scan more than one target.

## Save Scan Results

```text
WinDirStat.exe /SaveToCSV C:\Reports\scan.csv C:\PathToScan
```

This runs a scan, writes the scan tree to a CSV file, and exits. Duplicate detection is disabled for this mode.

The scan uses current saved settings, including filtering, hidden/protected exclusions, reparse-point exclusions, thread count, and accelerated scanning when available.

## Save Duplicate Results

```text
WinDirStat.exe /SaveDupesToCSV C:\Reports\duplicates.csv C:\PathToScan
```

This runs a scan with duplicate detection enabled, writes duplicate groups to CSV, and exits.

Use this when you want a duplicate report for automation or later review. It can take much longer than a normal scan because file contents must be hashed.

## Load Saved Results

```text
WinDirStat.exe /LoadFromCSV C:\Reports\scan.csv
```

This loads a previously saved scan result without rescanning the disk. Loaded results are a snapshot. They do not update automatically when files change.

## Exit Codes

CSV save modes exit with:

| Code | Meaning |
| --- | --- |
| `0` | The CSV was written successfully. |
| `1` | The scan or CSV write failed. |

## CSV Contents

Saved scan CSV files include paths, file and folder counts, logical size, physical size, attributes, last change time, WinDirStat item attributes, file index, and owner when the owner column is enabled.

Duplicate CSV files include hash, path, logical size, physical size, last change time, and attributes.

CSV files are reports. They are not backups of file contents.

## Filtering and Automation

Filters are saved settings. Command-line CSV scans use the currently configured filters.

Example: if **Folder paths to include** contains `V:\Projects\WinDirStat`, then this command writes only that included subtree and matching descendants:

```text
WinDirStat.exe /SaveToCSV C:\Reports\windirstat-project.csv V:\
```

Clear filters before running broad automated scans.
