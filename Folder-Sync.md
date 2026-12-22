Use **F7** in dual pane to compare two local trees and copy missing items in one direction. FilePika leaves extra items in place and skips conflicting versions.

## Example — copy missing photos to a backup

1. Open your photos on the left and an independent backup folder on the right. Use **F6** for dual pane.
2. Press **F7** or click **Compare**. Confirm the left and right paths at the top.
3. Wait for the scan. It compares relative paths and contents, including hidden items regardless of your filters.
4. Review the categories below. Choose **Left → Right** to copy every left-only entry to the backup.
5. Run Compare again. A completed copy should leave no left-only items unless something changed during the transfer.

| Category | Meaning |
| --- | --- |
| Left only | Eligible for Left → Right. A missing folder represents its entire tree, including empty directories. |
| Right only | Eligible for Right → Left. Leave these alone for a one-way backup. |
| Different content | Both sides have the same relative name with different contents. Inspect manually. |
| File vs folder | One path is a directory and the other a file. Resolve the mismatch manually. |
| Identical files | Matching file contents count toward the summary. |

## Boundaries

- The folders must be separate. Do not compare a directory with itself or one of its descendants.
- Archive views, links and special files are unsupported. Large comparisons may take time because FilePika reads file contents.
- **Rescan** refreshes the preview. **Esc** cancels a scan or transfer. If a source changes after preview, the guarded copy can stop. Review completed items or undo them as a batch.
- To preserve two versions of a conflicting file, use a normal local copy and choose [Keep Both](https://github.com/ImanFallahzadeh/FilePika/wiki/Transfer-Queue-and-Conflicts).

This is a manual operation. It does not continuously monitor folders or propagate deletions.
