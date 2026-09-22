# Report Bugs and Feedback

Use the [GitHub issue tracker](https://github.com/windirstat/windirstat/issues) for defects, crashes, confusing behavior, and feature requests.

## Before Reporting

1. Install the latest available WinDirStat release or test build that applies to your issue.
2. Search existing issues for the same problem.
3. Try to reproduce the issue with the smallest scan target possible.
4. Note whether WinDirStat was running elevated.
5. Note whether accelerated scanning, duplicate scanning, or filters were enabled.

## Include This Information

For defects or crashes, include:

| Information | Examples |
| --- | --- |
| WinDirStat version | Exact version from **Help > About**, including whether it is a release, beta, or local build; include the commit for a local build. |
| Windows version | Windows 10, Windows 11, Windows Server version, build if known. |
| CPU architecture | x64, ARM64, or x86. |
| Install source | Microsoft Store, MSI, portable archive, winget, Chocolatey, Scoop, MSIX, or a local build. |
| Scan target | Local NTFS drive, one or multiple folders, network path, removable drive, VHDX, or MTP device. |
| Scan options | Elevation, accelerated scanning, duplicate hash algorithm/sparse hashing, filters, reparse-point exclusions, and permissions scanning. |
| Affected view | Tree, file types, treemap/sunburst/flame graph, chosen window layout, File Watcher filter, or permissions/analytics view. For display issues, include Windows scaling, app font/toolbar scale, and theme. |
| Exact steps | Numbered steps from launch to failure. |
| Expected result | What you expected WinDirStat to do. |
| Actual result | What happened instead, including exact error text. |
| Evidence | Screenshots, small sample files, CSV/JSON output, or Event Viewer crash details when useful. |

Do not share private paths, file names, or screenshots that expose sensitive data. Redact them before posting.

## Good Issue Titles

Use a title that names the behavior:

- `Duplicate scan skips files after changing hash algorithm`
- `Accelerated scan unavailable on elevated NTFS drive`
- `Search Results tab shows limit marker unexpectedly`
- `Portable mode fails when executable folder is read-only`

Avoid titles such as `Bug`, `Help`, or `Does not work`.

## Feature Requests

For feature requests, describe:

- The task you are trying to complete.
- Why the current workflow is not enough.
- The UI or command-line behavior you expect.
- Any risks, especially for cleanup or delete behavior.

Feature requests are more useful when they focus on the user workflow rather than only an implementation idea.

## Security or Malware Reports

Unofficial sites sometimes copy the WinDirStat name or downloads. If you are reporting an impersonation site or suspicious download, include the URL, how you found it, and any file hashes you computed. Do not attach suspicious binaries to public issues.
