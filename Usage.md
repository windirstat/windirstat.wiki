# Command Line Options
- `windirstat.exe C:\PathToScan`
- `windirstat.exe C:\ D:\`
- `windirstat.exe /SaveToCSV C:\CSVPath.csv C:\PathToScan`
- `windirstat.exe /LoadFromCSV C:\CSVPath.csv C:\PathToScan`
- `windirstat.exe /SaveDupesToCSV C:\CSVPath.csv C:\PathToScan`

# Filtering
See [[Filtering]] for guidance on include/exclude folder filters, file-name filters, regex mode, and how filters affect command-line CSV scans.

# File Attributes
| Attribute | Definition  | Attribute | Definition  | Attribute | Definition  | Attribute | Definition  |
| :-------: | :---------- | :-------: | :---------- | :-------: | :---------- | :-------: | :---------- |
| R         | READONLY    | S         | SYSTEM      | H         | HIDDEN      | A         | ARCHIVE     |
| C         | COMPRESSED  | E         | ENCRYPTED   | Z         | SPARSE FILE |

# Keyboard shortcuts

## Basic
| Shortcut         | Command               | Shortcut         | Command               | Shortcut         | Command               |
| :--------------- | :-------------------- | :--------------- | :-------------------- | :--------------- | :-------------------- |
| `Ctrl` `O`       | Select Target         | `Ctrl` `I`       | Options               | `Ctrl` `F`       | Search                |
| `Ctrl` `Alt` `L` | Load Results from CSV | `Ctrl` `Alt` `S` | Save Results to CSV   | `Ctrl` `Alt` `E` | Run Elevated          |
| `F1`             | Help                  | `F5`             | Refresh Selected      | `Shift` `F5`     | Refresh All           |

## User Interface
|Shortcut|Command|Shortcut|Command|
| :--- | :--- | :--- | :--- |
|`F6`|Show Free Space|`F7`|Show Unknown|
|`F8`|Show File Types|`F9`|Show Treemap|
|`F10`|Show Toolbar|`F11`|Show Statusbar|

## Tabbed Views
|Shortcut     |Command    | Shortcut    | Command       | Shortcut    | Command         | Shortcut    | Command        |
| :---------- | :-------- | :---------- | :------------ | :---------- | :-------------- | :---------- | :------------- |
| `Ctrl` `F1` | All Files | `Ctrl` `F2` | Largest Files | `Ctrl` `F3` | Duplicate Files | `Ctrl` `F4` | Search Results |

## Scan Controls
| Shortcut        | Command | Shortcut            | Command | Shortcut         | Command |
| :-------------- | :------ | :------------------ | :------ | :--------------- | :------ |
|`Ctrl` `Alt` `R` | Resume  | `Ctrl` `Alt` `Space`| Suspend | `Ctrl` `Alt` `T` | Stop    |

## Folder List
|Shortcut|Command|Shortcut|Command|
| :--- | :--- | :--- | :--- |
|`△`|Selection Up|`▽`|Selection Down|
|`◁`|Collapse Tree|`▷`|Expand Tree|
|`Space`|Toggle Expand/Collapse Tree|

## Treemap
|Shortcut|Command|Shortcut|Command|
| :--- | :--- | :--- | :--- |
|`F9`|Show Treemap|`Ctrl` `L`|Use Logical Size|
|`Ctrl` `-` or `Num /`|Select Parent|`Ctrl` `+` or `Num *`|Reselect Child|
|`Num +`|Zoom In|`Num -`|Zoom Out|

## Tools
| Shortcut   | Command       |
| :--------- | :------------ |
| `Ctrl` `H` | Compute Hash  |

## Clean Up
| Shortcut   | Command                | Shortcut         | Command                |
| :--------- | :--------------------- | :--------------- | :--------------------- |
| `Enter`    | Open                   | `Alt` `Enter`    | Properties             |
| `Del`      | Delete                 | `Shift` `Delete` | Delete Permanently     |
| `Ctrl` `C` | Copy Path              | `Ctrl` `E`       | Select in Explorer     |
| `Ctrl` `P` | Open in Command Prompt | `Ctrl` `S`       | Open in PowerShell     |

# Hidden Settings
| Section      | Name                    | Default  | Min     | Max     | Descriptions                                   |
| :----------- | :---------------------- | :------- | :------ | :------ | :--------------------------------------------- |
| SearchView   | SearchMaxResults        | 10000    | 1       | 1000000 | Limit maximum number of Search Result          |
| FileTreeView | SubtreePercentageIndent | 16       | 0       | 1000    | Control the indent of Subtree Percentage |

