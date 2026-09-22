# Developers

This page is for contributors working on WinDirStat source code. The application uses a native Win32/GDI UI framework.

## Repository

Clone the [main repository](https://github.com/windirstat/windirstat) and open the root solution, `windirstat.sln`.
The wiki is maintained separately in `https://github.com/windirstat/windirstat.wiki.git`.

## Requirements

`windirstat\windirstat.vcxproj` specifies:

- MSVC platform toolset **v145**, with **C++23** support.
- Windows SDK **10.0** and the C++ desktop development tools for the architectures being built.
- ATL headers/libraries.
- Git and Windows PowerShell for build metadata and pre-build scripts.

Use a Visual Studio installation with the configured toolset. Check the project file when building another branch
or release tag rather than assuming all versions use the same compiler.

Release packaging additionally uses the WiX CLI and its UI/Util extensions, .NET tooling, Windows SDK packaging
and signing tools, and optionally 7-Zip. `setup\prereqs.cmd` installs or updates build and packaging prerequisites
from an elevated prompt; review its toolset selections against the project before running it.

## Build in Visual Studio

1. Open `windirstat.sln`.
2. Choose a configuration: `Debug` or `Release`.
3. Choose a platform: `x64`, `Win32`, or `ARM64`.
4. Build the solution.

For ordinary development, use `Debug|x64` unless you are working on platform-specific behavior. Executables are
written to `build\WinDirStat_x64.exe`, `build\WinDirStat_x86.exe`, or `build\WinDirStat_arm64.exe`. Intermediate files
are under `intermediate\<platform>_<configuration>\windirstat`.

## Build From a Developer Prompt

From a Visual Studio Developer PowerShell or Developer Command Prompt:

```text
msbuild windirstat.sln /p:Configuration=Debug /p:Platform=x64
```

The project shares compiler/linker settings across configurations. `windirstat\Build\Project.props` supplies
production flags and imports `GitRevision.targets` for version metadata. Optional `project.early.props` files at
the solution or project root provide local early overrides.

Pre-build scripts normalize source formatting, sort translation entries, generate `res\LangStrings.h`, and compress
language resources. Review any resulting source or translation changes before submitting a patch.

## Release Packaging

The top-level `build.cmd` is intended for release-style builds. It prompts for **Beta** or **Production** and defaults
to Beta after five seconds. It recreates `build` and `publish`, builds the available x86/x64/ARM64 targets, then
packages MSI installers, MSIX packages/bundles, archives, debug symbols, and hash listings under `publish`.

Signing is attempted when a suitable certificate is available. Without 7-Zip, archive creation is skipped.
MSI packaging uses `setup\msi\build.cmd` and `make-multilingual.ps1`; MSIX packaging uses
`setup\store\build-store-msix.ps1`. Building these artifacts does not publish a GitHub release.

## Tests

The regression suites live in `tests\Test-WinDirStat.ps1`, with shared helpers in `tests\ScriptSupport.ps1`.
They require **PowerShell 7.6 or later**. Use `tests\Run-Tests.cmd` or invoke `pwsh` directly.

Run suites appropriate to the change and explicitly select the executable you built:

```text
tests\Run-Tests.cmd -Only Filtering,Cli -ExePath build\WinDirStat_x64.exe
pwsh -NoProfile -ExecutionPolicy Bypass -File tests\Test-WinDirStat.ps1 -Only Permissions -ExePath build\WinDirStat_x64.exe
```

Available suites are `Filtering`, `Settings`, `Ui`, `Mtp`, `Reparse`, `EdgeCases`, `Enumeration`, `Unc`, `Permissions`,
and `Cli`. Without `-ExePath`, the runner uses `publish\x64\WinDirStat.exe`, which may be older than your current build.
Use `-Only` or `-Skip` to select suites; `-KeepArtifacts` preserves test artifacts for inspection.

The Settings suite can build an instrumented executable automatically; use `-SettingsExePath` for a prebuilt one.
The MTP suite needs a connected device. Suites skip when their required environment is unavailable.

**Scratch-drive tests:** the Reparse suite and the Enumeration suite's FileSystems group format the configured
scratch drives (E: and F: by default) when run elevated with both drives present and smaller than 4 GB. Use only
disposable test drives. All suites run by default, so select targeted suites or use `-Skip Reparse,Enumeration`
when those drive tests are not intended.

For UI behavior, also verify the affected scan, view, or cleanup workflow manually.

## Source Layout

| Path | Purpose |
| --- | --- |
| `windirstat` | Application, model, scan engines, filtering, import/export, and native UI framework. |
| `windirstat\Controls` | List/tree controls, visualizations, File Watcher, search, duplicates, permissions, and analytics. |
| `windirstat\Views` | Main-window views and tab host. |
| `windirstat\Dialogs` | Select drives, search, progress, about, and message dialogs. |
| `windirstat\Pages` | Settings pages, including permissions and visualization settings. |
| `windirstat\Build` | Build properties, Git version metadata, formatting, and language resource generation. |
| `windirstat\res\langs` | Application and MSI translation source files. |
| `setup` | MSI, MSIX, Chocolatey, and release packaging support. |
| `tests` | Regression suites, profile training, and build-analysis scripts. |

## Development Guidance

- Match the existing native UI, helper, ownership, and localization patterns.
- Keep user-visible strings in the language resource system; see [[Translations|Contribute-Translation]].
- Review both logical and physical accounting when changing scans, hardlinks, or duplicate handling.
- Run relevant regression suites when changing scanning, filtering, exports, settings, or command-line behavior.
- Verify elevated and non-elevated behavior when touching scanning, cleanup, permissions, or system tools.

## Pull Requests

Before opening a pull request:

1. Build the affected configuration.
2. Run relevant tests.
3. Manually verify the user workflow.
4. Update the wiki or README when behavior changes.
5. Describe the behavior change, risk, and verification performed.
