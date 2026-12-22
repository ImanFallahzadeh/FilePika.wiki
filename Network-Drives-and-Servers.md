Press **Ctrl+K** (**Cmd+K** on macOS) or choose **Network** in the sidebar. Decide first whether the operating system already exposes the folder.

## Browse an existing mount

Choose **Drives** and open a mapped Windows drive, macOS volume or detected Linux mount. You can enter an absolute path such as `\\server\share` on Windows or `/mnt/team` on Linux. Authenticate or mount the share in the OS first. This path opens in a normal tab and requires no extra client.

## Connect directly

Install [rclone](https://rclone.org/downloads/) on your PATH and restart FilePika. Windows also supports `%LOCALAPPDATA%\FilePika\bin\rclone.exe`. The project has tested rclone 1.76.1. Run `rclone version` to check your PATH installation.

| Protocol | Default port | Setup |
| --- | ---: | --- |
| SFTP | 22 | Verify the host key with the server administrator and add the verified host to `~/.ssh/known_hosts`. Enter a password or leave it blank to use the SSH agent. |
| FTPS | 21 | Use explicit TLS with a trusted server certificate. |
| FTP | 21 | Plain FTP exposes credentials and content. Prefer SFTP or FTPS. |
| SMB | 445 | Enter a hostname, a user such as `DOMAIN\user` and a path like `share/reports`. |

Enter the hostname without a scheme. For example, use `files.example.com` in Host and enter the remote path separately. Move between fields with Tab and Shift+Tab, then press Enter to connect. Session configuration stays in memory. Passwords are not saved in preferences.

## Transfer a folder

**Upload** — Select local files or folders before opening Network. Open the remote destination, verify the selection count and click **Upload**.

**Download** — Start in the desired local destination. In Network, use checkboxes, Ctrl/Cmd+click or Shift+click to select remote entries. Ctrl/Cmd+A selects the current listing. Confirm the displayed local path and click **Download**.

Folder transfers preserve names, subfolders, empty directories and hidden files. Double-click folders to browse. Changing folders or pressing **F5** clears remote selections.

## Conflicts and interrupted transfers

FilePika checks destination names and does not merge existing remote folders. Downloads are staged before final moves. If the filesystem changes, only some moves may complete. Cancelled uploads can leave partial items on the server. Refresh both ends before retrying. **Disconnect** clears the session.

Remote transfers have no Undo and run outside the [local transfer queue](https://github.com/ImanFallahzadeh/FilePika/wiki/Transfer-Queue-and-Conflicts).
