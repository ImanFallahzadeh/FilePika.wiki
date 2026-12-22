Select two or more local files or folders and press **F2**. You can also choose **Bulk rename** from the context menu or command palette.

## Choose the order first

Sort by name or modification time before opening the dialog. Numbering follows the displayed order. The preview lists the first 100 changes. The operation can affect more than 100 items.

| Pattern | Example input | Result for the first item |
| --- | --- | --- |
| `Trip-{007}` | `beach.jpg` | `Trip-007.jpg` |
| `{name}-{01}` | `notes.txt` | `notes-01.txt` |
| `backup-{name}` | `logs.tar.gz` | `backup-logs.tar.gz` |
| `{001}-{name}` | Folder `Spring.2026` | Folder `001-Spring.2026` |

A number in braces sets both the starting value and minimum width. With `{009}`, the next value is `010`. Files keep the last extension. For folders, `{name}` includes the complete folder name.

## Apply or cancel

Press **Enter** to apply, **Esc** to cancel or **Ctrl+Z** after completion to undo the batch. If all names would stay the same, change the pattern.

- Duplicate destinations in the same directory are rejected without regard to case. Add a counter to disambiguate names.
- Occupied names are checked before the first rename. To exchange two names, use a temporary name first.
- A filesystem change during the operation can still interrupt it. Check which items changed before retrying.

See [Search and properties](https://github.com/ImanFallahzadeh/FilePika/wiki/Search-and-Properties) to narrow the selection first.
