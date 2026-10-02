# WinDirStat Wiki

WinDirStat is a disk usage analyzer and cleanup assistant for Microsoft Windows. It scans drives or folders, shows where space is used, and gives you tools to inspect, export, and clean up files safely.

## User Guide

| Goal | Guide |
| --- | --- |
| Install WinDirStat and run a first scan | [Getting Started](Getting-Started) |
| Scan multiple folders, network shares, or MTP devices | [Scanning](Scanning) |
| Read sizes, treemaps, sunbursts, flame graphs, and file-watcher events | [Reading Results](Reading-Results) |
| Find files, filter scans, and compare duplicates | [Search, Filters, and Duplicates](Search-Filters-and-Duplicates) |
| Inspect permissions or estimate storage tier costs | [Advanced Topics](Advanced-Topics#permissions-scanning) |
| Free space with file operations and Windows tools | [Cleaning Up](Cleaning-Up) |
| Attempt to recover deleted files from a local drive | [Recovering Deleted Files](Recovering-Files) |
| Automate scans and save CSV/JSON reports | [Command Line and Export](Command-Line-and-CSV) |

## Reference

See [[Settings]], [[Keyboard Shortcuts|Keyboard-Shortcuts]], and [[Troubleshooting]]. [[Advanced Topics|Advanced-Topics]] explains logical and physical size, hardlinks, cloud files, permissions, and storage tools.

## Developers and Contributors

Help with [[development|Developers]], [[translations|Contribute-Translation]], or [[bug reports and feedback|Report-Bugs]].

## Safety

A scan only reads file system information. Cleanup commands can delete files, change compression, remove alternate data streams, delete shadow copies, or change Windows features. Prefer reviewing selected items in Explorer before deleting them, and use **Delete (to Recycle Bin)** unless you are certain.

## Downloads

WinDirStat's popularity has led to unofficial download sites. Install only through the Microsoft Store and package managers listed in [[Getting Started|Getting-Started]], the official [GitHub releases](https://github.com/windirstat/windirstat/releases), or links from [windirstat.net](https://windirstat.net/).

## Official Links

- [Website](https://windirstat.net/)
- [Blog](https://blog.windirstat.net/)
- [GitHub repository](https://github.com/windirstat/windirstat)
- [GitHub releases](https://github.com/windirstat/windirstat/releases)
