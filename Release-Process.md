The [desktop workflow](https://github.com/ImanFallahzadeh/FilePika/blob/main/.github/workflows/desktop.yml) builds four downloads for a release. This page describes the process used for [v0.2.2](https://github.com/ImanFallahzadeh/FilePika/releases/tag/v0.2.2).

## From pull request to download

1. Work on a feature branch based on `main`. Run the [workspace checks](https://github.com/ImanFallahzadeh/FilePika/wiki/Building-and-Testing) and open a pull request targeting `main` explicitly.
2. The repository owner merges through a pull request. Direct pushes, force pushes and deletion of `main` are restricted.
3. A push to `main` starts [Desktop builds](https://github.com/ImanFallahzadeh/FilePika/actions/workflows/desktop.yml). The workflow computes the package version, stamps the manifests and lockfile in the build workspace, and compiles the four targets.
4. After all four packages succeed, the publish job checks for nonempty artifacts and creates `SHA256SUMS.txt`. It publishes a release against the merge commit. A manual workflow run builds artifacts only.
5. [FilePika's website](https://filepika.space) links to GitHub's latest release assets. Preserve the filenames below when changing packaging.

| Target | Asset |
| --- | --- |
| x86_64-pc-windows-msvc | `FilePika-Windows-x64.exe` |
| x86_64-unknown-linux-gnu | `FilePika-Linux-x64.tar.gz` |
| aarch64-apple-darwin | `FilePika-macOS-Apple-Silicon.zip` |
| x86_64-apple-darwin | `FilePika-macOS-Intel.zip` |

## Versioning and retries

For the 0.2 series, the patch number counts first-parent commits since `12468ba`. Rebuilding the same commit computes the same version. The checked-in package version alone does not identify the published release.

If a job fails, inspect the first failing step in Actions. Retry the original push run for a transient problem. An existing published tag is skipped. An unfinished draft needs inspection before retrying.

## Release checklist

- Compare the tag's commit with the intended merge SHA.
- Verify that both macOS archives, the Linux archive, the Windows executable and the checksum file are present.
- Test the public links from [Installation](https://github.com/ImanFallahzadeh/FilePika/wiki/Installation) and compare each file's hash with the manifest.
- Check the macOS bundle version and CPU type, the Linux archive layout and the Windows architecture.
- Run the updater's live verification test and review the release notes for user-visible changes.
- Update the Wiki for new behavior, limits or shortcuts. Wiki commits are separate from application releases.
