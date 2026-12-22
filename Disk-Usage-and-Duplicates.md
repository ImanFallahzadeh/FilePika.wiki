Open the folder you want to investigate. Both scans include subfolders and hidden items, independent of the current filter. They skip inaccessible entries, links, reparse points and special files. Archive views are excluded.

## Where is the space going?

Press **F9** or choose **Disk Usage Analyzer** in Commands. Larger rectangles represent larger logical sizes. The twelve largest entries get individual tiles and the remainder share **Other**.

1. Check the total and the skipped count. Some of the tree may be missing from the total.
2. Click a folder tile or a row to drill down. The ranked list includes the smaller entries grouped under Other.
3. Click a file to reveal it in the system file manager. Press **Backspace** or **Up** to return to the parent.
4. Choose **Rescan** after changes. The scan restarts from the original folder.

## Which files have matching contents?

Press **F8** for **Duplicate File Finder**. FilePika groups nonempty files by size and calculates SHA-256 hashes only when more than one path has that size. Matching files appear in numbered groups, largest first.

For example, `Camera/IMG_001.jpg` and `Exports/cover.jpg` can match even when their names differ. Click each result to locate it, then check which path your other applications use. The scan leaves every file in place.

> Logical bytes are counted per path. Hard links can refer to shared storage. Removing one matching path may free no space.

Press **Esc** to cancel or close. For inspecting a single file, see [Properties](https://github.com/ImanFallahzadeh/FilePika/wiki/Search-and-Properties).
