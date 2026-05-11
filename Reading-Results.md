# Reading Results

WinDirStat presents one scan through several linked views. The main rule is simple: large items in the file tree and large rectangles in the treemap are the best places to start.

## File Tree

The **All Files** tab is the primary result view. Expand large folders, sort by size columns, and work down until you find specific files or folders that explain disk usage.

Common columns:

| Column | Meaning |
| --- | --- |
| **Size Proportion** | Visual size bar relative to sibling items. |
| **Physical Size** | Disk space allocated to the item. This can differ from logical size because of compression, sparse files, hardlinks, cluster size, or file-system behavior. |
| **Logical Size** | File content length reported by the file system. This is the size most programs show as file size. |
| **Files**, **Folders**, **Items** | Counts below a folder. |
| **Last Change** | Last write time. |
| **Attributes** | File attribute letters. |
| **Owner** | File owner, if the owner column is enabled. |
| **Hash Prefix** | Hash state or prefix for files involved in duplicate detection. |

Attribute letters:

| Letter | Meaning |
| --- | --- |
| `R` | Read-only |
| `H` | Hidden |
| `S` | System |
| `A` | Archive |
| `@` | Reparse point, such as a symlink, junction, or mount point |
| `C` | Compressed |
| `O` | Offline |
| `E` | Encrypted |
| `Z` | Sparse |

## Free and Unknown Space

**Show Free Space** adds a `<Free Space>` item under drives. It represents space Windows reports as free.

**Show Unknown** adds an `<Unknown>` item under drives. Unknown space is the difference between drive usage reported by Windows and the files WinDirStat could account for. It can come from file-system metadata, restore points and shadow storage, inaccessible folders, excluded paths, hardlinks, or changes made while scanning.

## Hardlinks

When hardlink processing is enabled, WinDirStat can identify files that share the same file record. This prevents duplicate physical space from being counted multiple times. Hardlinked files can appear under a `<Hardlinks>` item, and selecting the physical size of a hardlink can navigate between the hardlink summary and the actual file entry.

## Extension List

The extension list groups files by extension. It shows extension, color, description, total bytes, percentage of bytes, and file count.

Use it to answer questions such as:

- Which file types use the most space?
- Are disk images, videos, archives, build outputs, or logs dominating the drive?
- Which treemap color belongs to which extension?

Right-click an extension to search for matching files.

## Treemap

The treemap is a visual map of files. Each rectangle is a file, and larger files occupy more area. Colors come from the extension list.

Useful treemap actions:

- Select a rectangle to select the matching file in the file tree.
- Hover a rectangle to see its path in the status bar.
- Use **Treemap > Zoom In** to focus on the selected folder.
- Use **Treemap > Zoom Out** or **Zoom Reset** to return to a broader view.
- Use **Treemap > Use Logical Size** when you want rectangles to represent logical size instead of physical size.
- Use **Treemap > Show Extensions** to display extension labels when the rectangles are large enough.

## Largest, Duplicate, Search, and Watcher Tabs

| Tab | What it is for |
| --- | --- |
| **Largest Files** | Quickly inspect the largest individual files from the scan. |
| **Duplicate Files** | Review duplicate-content groups created during a duplicate scan. |
| **Search Results** | Review files found by **Edit > Search** or an extension-list search. |
| **File Watcher** | Watch created, deleted, modified, and renamed files under the scanned target. |

These tabs use the same selection, sort, context menu, and cleanup behavior as the main file tree where applicable.
