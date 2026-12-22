FilePika v0.2.2 introduced the in-app updater. If you have v0.2.1 or earlier, [download a newer release manually](https://github.com/ImanFallahzadeh/FilePika/wiki/Installation) once.

## Install a newer version

1. Open **Settings → Updates** to see the installed version. Click **Check now**, or use **Check for updates** in Commands.
2. When an update appears, review the version and size. Click **Download and install**. Keep FilePika open while it verifies and stages the package.
3. When installation succeeds, finish your work, close the app and reopen it. Check the version in Settings.

Official builds check the public GitHub release feed on startup by default. Disable **Check on startup** to check manually. Download and installation require your click. Local development builds support manual checks only.

## What gets replaced?

The updater selects a newer stable version for the running OS and architecture. It compares the download size and SHA-256 hash with GitHub's release metadata before replacing the executable or macOS app bundle. On Linux the updater replaces the binary only.

The previous version stays beside the application with a versioned backup suffix. For example, a Windows executable named `FilePika.exe` at version 0.2.2 leaves `FilePika.exe.v0.2.2.bak` after a successful upgrade.

## Recover from a failed update

- **Check failed** — Confirm access to GitHub and try again later. [Releases](https://github.com/ImanFallahzadeh/FilePika/releases) lists the manual downloads.
- **Verification failed** — Discard the failed download and retry. Check the version and filename against the same release.
- **Backup exists** — Move the existing backup to another directory before trying again. Keep it until the new app is working.
- **Write access denied** — The app needs to stage files beside its current installation. Use a writable installation directory or ask the system administrator.
- **New version won't start** — Close FilePika. Move the new executable or bundle aside, then restore the backup's original name and location. Keep the two versions separate.

If you report a problem, include the old version, new version and exact error after removing personal paths.
