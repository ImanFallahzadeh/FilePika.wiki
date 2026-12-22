Choose a package for your operating system and processor. These links follow the latest published release. For the exact version documented here, use the [v0.2.2 release](https://github.com/ImanFallahzadeh/FilePika/releases/tag/v0.2.2).

| Platform | Download |
| --- | --- |
| Windows x64 | [FilePika-Windows-x64.exe](https://github.com/ImanFallahzadeh/FilePika/releases/latest/download/FilePika-Windows-x64.exe) |
| macOS with an Apple chip | [FilePika-macOS-Apple-Silicon.zip](https://github.com/ImanFallahzadeh/FilePika/releases/latest/download/FilePika-macOS-Apple-Silicon.zip) |
| macOS with an Intel processor | [FilePika-macOS-Intel.zip](https://github.com/ImanFallahzadeh/FilePika/releases/latest/download/FilePika-macOS-Intel.zip) |
| Linux x64 | [FilePika-Linux-x64.tar.gz](https://github.com/ImanFallahzadeh/FilePika/releases/latest/download/FilePika-Linux-x64.tar.gz) |

## Verify your download

Get [SHA256SUMS.txt](https://github.com/ImanFallahzadeh/FilePika/releases/latest/download/SHA256SUMS.txt) from the same release. Run the matching command in the download directory and compare the entire hash with the line for your filename. Stop if the values differ.

| Shell | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash .\FilePika-Windows-x64.exe -Algorithm SHA256` |
| macOS Terminal | `shasum -a 256 FilePika-macOS-Apple-Silicon.zip` (substitute the Intel filename if needed) |
| Linux | `sha256sum FilePika-Linux-x64.tar.gz` |

## Windows

Place the executable in a permanent folder you can write to and launch it. The download is the application itself. Keep it in that folder so the [updater](https://github.com/ImanFallahzadeh/FilePika/wiki/Updates-and-Recovery) can write the next version beside it.

## macOS

Check **About This Mac** for the chip or processor. Unzip the matching package and move **FilePika.app** into Applications. Open the bundle from Finder. The build uses an ad hoc signature. If macOS blocks it, check the source of the download and your organization's software policy.

## Linux

Extract the archive in a fresh directory. To try it without installing, run the binary from the extracted folder.

```sh
tar -xzf FilePika-Linux-x64.tar.gz
cd FilePika
./filepika
```

For a per-user desktop entry and icons, run the following from that same directory as your regular user. This installs or updates `~/.local/bin/filepika`.

```sh
sh packaging/package.sh linux ./filepika
```

Direct server connections require [rclone](https://github.com/ImanFallahzadeh/FilePika/wiki/Network-Drives-and-Servers). You can browse local files without it.

**Next** · [Quick start](https://github.com/ImanFallahzadeh/FilePika/wiki/Quick-Start)
