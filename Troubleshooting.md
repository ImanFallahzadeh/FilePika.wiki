## Files and navigation

| Symptom | What to check |
| --- | --- |
| A new file is missing | Press F5. Clear the filter with Esc, check the active pane and toggle hidden files with Ctrl+H. |
| Search appears incomplete | Recursive search stops after 10,000 matches and skips links. Narrow the query with [filters](https://github.com/ImanFallahzadeh/FilePika/wiki/Search-and-Properties). |
| Ctrl+V inserts text | You are in recursive search. Use the Paste toolbar button for files. |
| A preview shows only details | Check [format and size limits](https://github.com/ImanFallahzadeh/FilePika/wiki/Previews). Text previews show only the beginning of a file. |
| A bookmark no longer opens | An external move may have changed the path. Recreate the shortcut at the new location. |

## Transfers and recovery

**A transfer stopped.** Compare the source and destination first. Completed items may already be in place. Press F10 to inspect the queue. Resume starts the next waiting request. It does not retry unfinished items.

**A move between disks failed.** Copy to the new location, verify the destination and only then decide whether to remove the original.

**Undo refuses to remove a copy.** The copy may have changed. Inspect it before taking further action. If you chose Replace, look for the previous item in system Trash. See [Undo and recovery](https://github.com/ImanFallahzadeh/FilePika/wiki/File-Operations).

**Compare refuses two paths.** Choose two separate folders. Avoid links, archive views, the same folder in both panes, or one folder nested inside the other.

**An archive won't open.** Check the password, format, free temporary space and [archive limits](https://github.com/ImanFallahzadeh/FilePika/wiki/Archives). For a supported archive exceeding the browsing limit, extraction may still work.

## Connections and tools

- **Server unavailable** — Check [rclone installation and connection fields](https://github.com/ImanFallahzadeh/FilePika/wiki/Network-Drives-and-Servers). For SFTP, confirm that the correct host and port have a verified key in known_hosts.
- **Shell shows the old folder** — Ctrl+J resumes the existing session. End it and reopen in the desired folder.
- **Update failed** — Follow [Updates and recovery](https://github.com/ImanFallahzadeh/FilePika/wiki/Updates-and-Recovery). Check that the installation directory is writable.

## Report a reproducible issue

Search [existing issues](https://github.com/ImanFallahzadeh/FilePika/issues) first. If needed, [open an issue](https://github.com/ImanFallahzadeh/FilePika/issues/new) with the following information.

```text
FilePika version and package
Operating system and CPU
Location type (local, mounted drive, direct server or archive)
Steps to reproduce with sample data
Expected result
Actual result and exact error
```

Remove personal paths, server addresses, credentials and unrelated files from screenshots or logs.
