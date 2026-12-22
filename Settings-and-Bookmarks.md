Open **Settings** from the sidebar or press **Ctrl+,** (**Cmd+,** on macOS). Changes save automatically. Press Esc or Enter to close the panel.

| Page | What you can change |
| --- | --- |
| Appearance | Dark or light theme, orange, blue, mint or violet accents, and compact or standard list spacing. Appearance changes apply to both panes. |
| Browsing | Start in Home, Downloads or Documents. Set list or grid, preview visibility, hidden items for new tabs and recent file tracking. |
| Updates | Change automatic startup checks or [check manually](https://github.com/ImanFallahzadeh/FilePika/wiki/Updates-and-Recovery). |

An explicit launch path takes priority over your startup folder. An unavailable startup folder falls back to Home. New tab defaults leave open views unchanged.

## Pick the right shortcut

| Feature | Use it for | How |
| --- | --- | --- |
| Favorites | Individual files or folders | Select items and press Ctrl+Shift+D. Without a selection the shortcut toggles the current folder. |
| Bookmarks | A folder and its saved view | Ctrl+D or the bookmark icon captures the folder, filter, search mode and hidden-item setting. |
| Recent files | Returning to a file you opened | The sidebar shows four entries. **Show all** reveals up to 20. Previews and folder visits do not count. |

To save a recurring search, open your project folder, press **Ctrl+F**, enter `ext:pdf after:2026-01-01` and press **Ctrl+D**. Open that bookmark later to repeat the search. Click a sidebar heading to collapse it. Ctrl+click a saved folder to open another tab.

## Privacy and storage

**Record recent files → Off** stops new entries. **Clear** removes existing recent history. The × beside a saved item removes the shortcut only. FilePika follows renames and moves made inside the app. A move made elsewhere can leave a stale shortcut.

Preferences use `FilePika/settings.json` under the user configuration directory. The local data directory contains `FilePika/library.json` with paths and bookmarked searches in plain text. Avoid attaching these files to a public issue without reviewing them.

**Reset to defaults** restores preferences, including recent file recording. It preserves favorites, bookmarks and history.
