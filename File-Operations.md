## Select exactly what you want

Click one item, **Ctrl+click** to toggle individual items, or **Shift+click** for a range. **Ctrl+Shift+click** adds another range. Use **Shift+Up/Down** to extend from the keyboard and **Ctrl+A** for all visible rows. On macOS use Cmd for selection.

Right-click a selected row to act on the whole selection. Right-click an unselected row to target just that item. Right-click empty space for folder actions.

## Copy or move

| Method | Copy | Move |
| --- | --- | --- |
| Keyboard | Ctrl+C, navigate, Ctrl+V | Ctrl+X, navigate, Ctrl+V |
| Within FilePika | Drag to a folder or another pane | Hold Shift while dropping |
| From another app | Drop files onto the list or a folder | For a reliable move, copy first, verify the result and then remove the source |

Copying into the same folder adds a `Copy of ` prefix. Dropping onto the original directory does nothing. Folder copies include hidden entries. Local transfers reject links, Windows reparse points and special files. Use copy and verify across drives because cut requires an exclusive rename.

Windows exchanges the preferred move action with Explorer. On macOS and Linux, FilePika tracks its own cut selection and offers copies to other apps. Linux clipboard integration depends on the desktop. A plain text path or a virtual attachment is not a file list.

## Create, rename and remove

- **Ctrl+Shift+N** creates a folder. Enter its name and press Enter.
- **F2** edits one name or opens [Bulk rename](https://github.com/ImanFallahzadeh/FilePika/wiki/Bulk-Rename) for a selection.
- **Delete** asks for confirmation before moving the selection to Trash. Press Esc to dismiss.

## What can I undo?

Both panes share up to 50 batches within the current session. **Ctrl+Z** reverses a batch. **Ctrl+Y** or **Ctrl+Shift+Z** redoes it. A new successful operation clears redo.

| Operation | Recovery |
| --- | --- |
| Create folder | Undo works while the folder remains empty. |
| Copy | Undo checks the contents before trashing the copy. Redo needs the original source with matching contents. |
| Move or rename | Undo needs the original name to be available. Resolve conflicts before retrying. |
| Direct Trash | The first successful removal clears FilePika history. Use system Trash or Recycle Bin. |
| Replace | Undo reverses the incoming transfer. Restore the previous item separately from Trash. |
| Archive, remote transfer, shell or external app | Outside FilePika undo history. Inspect results before retrying. |

See [Queue and conflicts](https://github.com/ImanFallahzadeh/FilePika/wiki/Transfer-Queue-and-Conflicts) for partial transfers.
