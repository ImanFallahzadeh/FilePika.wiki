FilePika is a Rust workspace with a GPUI desktop application and a separate core library. Source links on this page point to v0.2.2. For ongoing development, browse [main](https://github.com/ImanFallahzadeh/FilePika/tree/main).

## Follow a user action

1. The [workspace](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes.rs) chooses the active pane. A pane owns a browser and independent tabs.
2. [Command handling](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands.rs) routes keyboard and menu actions. Active dialogs take priority over browser shortcuts.
3. [Core operations](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations.rs) perform filesystem work away from the UI. The UI reads progress and can request cancellation.
4. On completion, the workspace updates affected tabs, saved paths and the clipboard. Reversible steps supply inverse operations for history.

## Where to make changes

| Area | Entry points |
| --- | --- |
| Folder listing and history | [Core types](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/lib.rs), [browser](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/main.rs), [tabs](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/tabs.rs) |
| Display, theme and preferences | [View](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/view.rs), [theme](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/theme.rs), [settings](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/settings.rs), [preferences](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/preferences.rs) |
| Search and file details | [Query parser](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/search.rs), [properties](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/properties.rs), [preview](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/preview.rs) |
| Local transfers | [Clipboard](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/native.rs), [queue](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/queue.rs), [conflict handling](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations/conflict.rs), [bulk rename](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/bulk.rs) |
| Folder tools | [Comparison](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations/sync.rs), [disk scans](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations/analysis.rs), [treemap](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/analysis.rs) |
| Archives and servers | [Archives](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations/archive.rs), [network client](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika-core/src/operations/network.rs) |
| Shell and actions | [PTY session](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/console.rs), [external terminal](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/terminal.rs), [palette](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/panes/commands/palette.rs) |
| Distribution | [Updater](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/crates/filepika/src/updater.rs), [packaging](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/packaging/package.sh), [release workflow](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/.github/workflows/desktop.yml) |

## Design details worth preserving

**Navigation.** Folder reads run in the background. A tab identifier and generation distinguish the current request from an obsolete result. The browser keeps a listing in memory while GPUI renders visible rows.

**Transfers.** A copy stages data on the destination filesystem before publishing. Exclusive moves protect occupied names. Conflicts can pause the current batch for a decision. Completed changes are tracked separately from skipped items.

**Scans.** Duplicate detection hashes nonempty files only when sizes match. Folder comparison also checks contents before declaring equal-sized files identical. Their treatment of unsupported entries differs, so test both tools when changing traversal.

**State.** Preferences and the saved library persist locally. Undo batches, transfer requests and the terminal session belong to a running window.

Start with [Building and testing](https://github.com/ImanFallahzadeh/FilePika/wiki/Building-and-Testing) to reproduce changes.
