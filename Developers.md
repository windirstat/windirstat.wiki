# Developers

This page is for contributors working on WinDirStat source code.

## Repository

The main repository is:

```text
https://github.com/windirstat/windirstat
```

The Visual Studio solution is at the repository root:

```text
windirstat.sln
```

## Requirements

Use Visual Studio 2022 or later with the C++ desktop development tools. Release packaging also uses WiX/setup tooling, PowerShell, signing tools when available, and 7-Zip for archive creation.

## Build in Visual Studio

1. Open `windirstat.sln`.
2. Choose a configuration: `Debug` or `Release`.
3. Choose a platform: `x64`, `Win32`, or `ARM64`.
4. Build the solution.

For ordinary development, prefer `Debug|x64` unless you are working on platform-specific behavior.

## Build From a Developer Prompt

From a Visual Studio Developer PowerShell or Developer Command Prompt:

```text
msbuild windirstat.sln /p:Configuration=Debug /p:Platform=x64
```

The top-level `build.cmd` script is intended for release-style builds. It prompts for beta or production, builds multiple platforms, creates installer artifacts, and publishes archives under `publish`.

## Tests

PowerShell tests live under `tests`.

Examples:

```text
powershell -NoProfile -ExecutionPolicy Bypass -File tests\Test-FilteringRegexCsv.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tests\Test-NonVisualSettings.ps1
```

Run targeted tests for the area you changed. For UI behavior, also run WinDirStat manually and verify the affected scan, view, or cleanup workflow.

## Source Layout

| Path | Purpose |
| --- | --- |
| `windirstat` | Main MFC application source. |
| `windirstat\Controls` | Owner-drawn list, tree, treemap, watcher, search, duplicate, and related controls. |
| `windirstat\Views` | MFC views and tab host. |
| `windirstat\Dialogs` | Select drives, search, progress, about, and message dialogs. |
| `windirstat\Pages` | Settings property pages. |
| `windirstat\res\langs` | Translation source files. |
| `setup` | MSI, MSIX, Chocolatey, and release packaging support. |
| `tests` | Scripted regression tests. |

## Development Guidance

- Match existing MFC, helper, and localization patterns.
- Keep UI strings in the language resource system.
- Preserve user settings compatibility when possible.
- Avoid changing cleanup behavior without a clear safety reason.
- Add or update tests when changing scanning, filtering, CSV, settings, or command-line behavior.
- Verify elevated and non-elevated behavior when touching scanning, cleanup, or system tools.

## Pull Requests

Before opening a pull request:

1. Build the affected configuration.
2. Run relevant tests.
3. Manually verify the user workflow.
4. Update the wiki or README when behavior changes.
5. Describe the behavior change, risk, and verification performed.
