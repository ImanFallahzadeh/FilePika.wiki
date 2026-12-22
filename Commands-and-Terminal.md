## Find an action

Click **Commands** or press **Ctrl+Shift+P** (**Cmd+Shift+P** on macOS). Enter words in any order, move with arrow keys or the mouse wheel and press Enter or click a result. Press Esc to dismiss. The palette leaves your folder filter intact.

Search for `terminal`, `disk usage` or `new folder`. Available actions follow the selection. For example, select a ZIP to reveal extraction commands, or a folder for the external terminal action.

## Run a shell inside FilePika

Press **Ctrl+J** (**Cmd+J** on macOS) in a regular folder. Windows opens PowerShell without profiles. macOS and Linux use the configured shell with a fallback to `/bin/sh`.

| Action | Control |
| --- | --- |
| Hide or resume the session | Ctrl+J or Hide |
| Interrupt the running command | Ctrl+C |
| Copy visible screen | Ctrl+Shift+C |
| Paste one line of plain text, up to 16 KiB | Ctrl+V |
| Scroll through output | Mouse wheel or Shift+Page Up/Down |
| Stop the shell | End session or type `exit` and press Enter |

Each window has one session. Hiding it keeps commands running and preserves its own working directory. To start in a different tab's folder, end the previous session, select that tab and reopen the terminal. Use `pwd` to check the shell's location before running a command.

The integrated terminal has 80 columns, 18 visible rows and up to 2,000 lines of scrollback. Shell commands run with your account's permissions and bypass FilePika undo. Refresh the listing with **F5** after making changes.

## Open an external terminal

Press **Ctrl+backtick** in a regular folder or right-click a folder and choose **Open in Terminal**. This starts a separate PowerShell console on Windows or Terminal.app on macOS. On Linux install a supported launcher such as `xdg-terminal-exec`, GNOME Terminal, Konsole, Kitty or xterm. Temporary archive views cannot start a new terminal.
