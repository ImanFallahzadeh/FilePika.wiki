## Queue local batches

Start a copy or move, then paste another selection or drag it into a destination while the first transfer runs. FilePika remembers each batch's source paths and destination. Press **F10** or click **Queue** to review the order.

| Control | Effect |
| --- | --- |
| Pause after current | Lets the running batch finish and holds the next one. |
| Remove | Drops one waiting request without touching its files. |
| Clear waiting | Removes all waiting requests and leaves the active transfer alone. |
| Cancel current | Stops at the next checkpoint. Completed items remain. |
| Resume | Starts the next waiting request. Retry unfinished items separately. |
| Close | Hides the panel. Transfers keep running. |

The queue belongs to one window. Archive, direct network and folder sync operations run separately. The progress bar gives each top-level item equal weight. A folder with many files may take longer than its share suggests.

## When two names match

Compare the incoming and existing paths and file sizes. Suppose `report.pdf` already exists at the destination.

| Choice | Result |
| --- | --- |
| Keep Both | Preserves the existing file and creates `report (2).pdf`, advancing the number if necessary. |
| Skip | Leaves both items untouched and continues the batch. Skipped cut items remain on the clipboard. |
| Replace | Sends the old destination to Trash and puts the incoming item in its place. |
| Cancel batch or Esc | Stops the current batch and pauses the remaining queue. |

> **Replacing a folder replaces the entire tree.** Choose Keep Both if the destination might contain unique files. For an additive copy, use [Folder sync](https://github.com/ImanFallahzadeh/FilePika/wiki/Folder-Sync).

**Apply to all** lasts only for the remaining conflicts in this batch. File and folder replacements require separate decisions. FilePika disables Replace for mismatched types or overlapping paths.

## After an interruption

Check both folders before retrying. A cancelled copy discards the unfinished staged item. Completed copies and moves stay in place and have an [undo entry](https://github.com/ImanFallahzadeh/FilePika/wiki/File-Operations). A move already in progress can finish. Resolve any access or space issue, then resume the queue.
