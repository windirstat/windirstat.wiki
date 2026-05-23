# Getting Started

This page covers the normal first-use flow: install WinDirStat, choose a target, scan it, and read the main window.

## Install

Use an official source whenever possible:

- [Microsoft Store](https://apps.microsoft.com/detail/9ph1gl95p3wf)
- `winget install -e --id WinDirStat.WinDirStat`
- `choco install windirstat`
- `scoop install extras/windirstat`
- Download an installer or portable archive from the [GitHub releases page](https://github.com/windirstat/windirstat/releases).

If you are not sure which release asset to choose, use the 64-bit MSI installer on a modern Intel or AMD Windows PC. Use ARM64 only for Windows on ARM devices.

Avoid unofficial download sites that copy the WinDirStat name or logo. They may host outdated, modified, or unsafe downloads.

## Update

If you installed with a package manager, update with the same tool:

```text
winget upgrade -e --id WinDirStat.WinDirStat
choco upgrade windirstat
scoop update windirstat
```

If you installed from the Microsoft Store, update WinDirStat through the Store. If you installed manually, download the current installer or portable archive from the official GitHub releases page.

## First Scan

1. Start WinDirStat.
2. In **Select Drives**, choose one target:
   - **All Local Drives** scans local non-network drives.
   - **Individual Drives** scans the selected drives from the list.
   - **Individual Folder** scans one folder or UNC path.
3. Leave **Use accelerated scanning** enabled when it is available. It is fastest on elevated scans of local NTFS drives.
4. Enable **Scan for duplicate files** only when you need duplicate detection. It can make scans slower because WinDirStat must hash file contents.
5. Use the filter button only when you intentionally want to include or exclude paths, names, or small files.
6. Select **OK** and wait for the scan to finish.

During a scan, the toolbar can suspend, resume, or stop the scan. The status bar shows progress and current memory use.

## Main Window

WinDirStat links several views together. Selecting an item in one view updates the others.

| View | What it shows |
| --- | --- |
| **All Files** | A sortable tree of scanned drives, folders, and files. |
| **Largest Files** | The largest files found during the scan. |
| **Duplicate Files** | Groups of same-size files with matching hashes, shown only when duplicate scanning is enabled. |
| **Search Results** | File-name search results, shown after you run a search. |
| **File Watcher** | File system changes under the scanned target, shown after you start it from **Tools**. |
| **Extension list** | File types by extension, size, file count, description, and treemap color. |
| **Treemap** | A visual map where larger files take more area and colors correspond to file extensions. |

## Common Actions

- Sort a list by selecting a column header.
- Expand or collapse folders in **All Files** to investigate large branches.
- Select a file or folder, then right-click for common cleanup and Explorer actions.
- Use **Edit > Search** or `Ctrl+F` to find files by name.
- Use **File > Refresh Selected** after deleting or moving a subset of results.
- Use **File > Save Results To CSV** if you need a report or want to reopen the scan later.

## Before Cleaning Up

WinDirStat can make destructive changes when you use cleanup commands. Review the selected path, file type, size, and location before deleting or changing anything. Be especially careful with Windows folders, application folders, profile folders, and files whose purpose you do not recognize.
