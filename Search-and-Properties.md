## Filter or search?

Start typing to filter names in the current listing. Press **Ctrl+F** to search the current folder and its subfolders. **Esc** stops the search and restores the previous listing. During recursive search, **Ctrl+V** pastes query text. Use the toolbar for file paste.

## Recipes

| Goal | Query |
| --- | --- |
| Names containing two words in any order | `annual report` |
| JPEGs or PNGs larger than 5 MiB | `ext:jpg,jpeg,png size:>5mib` |
| Reports edited in 2026 | `report ext:pdf,txt after:2026-01-01 before:2027-01-01` |
| Exactly 1,024 bytes | `size:1024` |
| Files strictly between two sizes | `size:>1mb size:<5mb` |

Names ignore case. Separate alternative extensions with commas. Combine conditions with spaces. Dates use local modification time. The starting date is inclusive and the ending date is exclusive. Sizes accept whole numbers with B, KB, MB, GB, KiB, MiB or GiB.

The scan respects the hidden-item setting, skips links and stops at 10,000 matches. Results arrive in batches with relative locations. Narrow your search if you hit the limit. If a selected folder contains other selected results, FilePika processes that tree once.

## Sort and inspect

Click **Name**, **Type**, **Modified** or **Size** to sort, then click again to reverse. Folders stay first. Size sorting orders folders by name. For totals across subfolders, use [Disk Usage Analyzer](https://github.com/ImanFallahzadeh/FilePika/wiki/Disk-Usage-and-Duplicates).

Select one item and press **Alt+Enter** for Properties. With no selection, inspect the current folder. Copy the full path or check timestamps and the read-only flag. Folder totals include hidden entries. Links and unreadable items count as skipped. Press **Esc** to cancel a long size calculation.

Save useful queries with [Ctrl+D](https://github.com/ImanFallahzadeh/FilePika/wiki/Settings-and-Bookmarks).
