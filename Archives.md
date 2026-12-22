## Supported formats

| Format | Browse and extract | Create |
| --- | --- | --- |
| ZIP | Yes | Yes, optional password |
| 7z | Yes | Yes, optional password |
| TAR, TAR.GZ, TGZ | Yes | No |
| RAR | Unencrypted archives with supported compression methods | No |

Split archives and links inside archives are unsupported.

## Create a password-protected archive

1. Select one or more files and folders. Right-click and choose **Compress…**.
2. Enter a filename with the desired extension, for example `Photos.7z`.
3. Press **Tab** to reach the optional password field. For password-protected 7z archives, FilePika also encrypts filenames. ZIP filenames remain visible.
4. Confirm, wait for completion and open the archive to check it before removing originals.

## Browse or extract

Open a supported archive and supply a password if prompted. A read-only tab lets you preview, copy or drag items to a regular folder. **Extract here** writes beside the archive. **Extract to…** creates a new folder beside it. Existing names are protected from overwrites.

| Limit | Maximum |
| --- | --- |
| Unpacked data for browsing | 2 GiB |
| Unpacked data for extraction | 16 GiB |
| Entries | 100,000 |

Browsing writes a temporary copy on disk, including decrypted contents. FilePika keeps that copy until the application exits so clipboard paths continue to work.

Use **Cancel** or **Esc** during processing. A failure during final moves can leave some extracted items in place. Inspect the destination before trying again. There is no archive creation or extraction undo.
