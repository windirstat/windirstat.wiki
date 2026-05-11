# WinDirStat Wiki

WinDirStat is a disk usage analyzer and cleanup assistant for Microsoft Windows. It scans drives or folders, shows where space is used, and gives you tools to inspect, export, and clean up files safely.

Start with the pages below. They are ordered for end users first, then reference material, then developer and contributor information.

## User Guide

| Page | Use it for |
| --- | --- |
| [[Getting Started|Getting-Started]] | Install WinDirStat, run your first scan, and understand the main window. |
| [[Scanning|Scanning]] | Choose scan targets, use accelerated scanning, enable duplicate detection, and refresh results. |
| [[Reading Results|Reading-Results]] | Understand the file tree, treemap, extension list, largest files, duplicate files, search results, and file watcher. |
| [[Search, Filters, and Duplicates|Search-Filters-and-Duplicates]] | Find files, filter scans, compute hashes, and use duplicate detection. |
| [[Cleaning Up|Cleaning-Up]] | Delete, move, compress, deduplicate, remove Mark-of-the-Web tags, and use Windows cleanup tools. |

## Reference

| Page | Use it for |
| --- | --- |
| [[Advanced Topics|Advanced-Topics]] | Plain-language explanations of physical size, hardlinks, hibernation files, shadow copies, MFT scanning, sparse files, compression, and related topics. |
| [[Settings|Settings]] | A page-by-page reference for WinDirStat settings. |
| [[Command Line and CSV|Command-Line-and-CSV]] | Run scans from a command line, save CSV reports, load saved results, and export duplicate reports. |
| [[Keyboard Shortcuts|Keyboard-Shortcuts]] | Common menu and navigation shortcuts. |
| [[Troubleshooting|Troubleshooting]] | Fix common problems with access, unknown space, slow scans, cloud files, duplicate detection, and cleanup actions. |

## Developers and Contributors

| Page | Use it for |
| --- | --- |
| [[Developers|Developers]] | Build, test, and contribute code. |
| [[Translations|Contribute-Translation]] | Update or test language files. |
| [[Report Bugs and Feedback|Report-Bugs]] | File useful issue reports and feature requests. |

## Safety

A scan only reads file system information. Cleanup commands can delete files, change compression, remove alternate data streams, delete shadow copies, or change Windows features. Prefer reviewing selected items in Explorer before deleting them, and use **Delete (to Recycle Bin)** unless you are certain.

## Downloads

WinDirStat's popularity has led to unofficial download sites. Install only through the package managers listed in [[Getting Started|Getting-Started]], the official [GitHub releases](https://github.com/windirstat/windirstat/releases), or links from [windirstat.net](https://windirstat.net/).

## Official Links

- [Website](https://windirstat.net/)
- [Blog](https://blog.windirstat.net/)
- [GitHub repository](https://github.com/windirstat/windirstat)
- [GitHub releases](https://github.com/windirstat/windirstat/releases)
