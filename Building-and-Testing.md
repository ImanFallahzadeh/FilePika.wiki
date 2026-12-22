Use the **main** branch for current development. To reproduce the version in this guide, substitute `v0.2.2` for `main` in the clone command.

## Prepare the toolchain

Install [Git](https://git-scm.com/downloads) and [rustup](https://rustup.rs/). The [toolchain file](https://github.com/ImanFallahzadeh/FilePika/blob/v0.2.2/rust-toolchain) pins Rust 1.100.1 for this release. Keep Cargo.lock in place.

- **Windows** — Install the Visual Studio Desktop development with C++ workload and a Windows SDK. Use Rust's MSVC toolchain.
- **macOS** — Install the Xcode command line tools. Build the app bundle on macOS.
- **Linux** — The release workflow builds on Ubuntu 24.04. Its native dependencies are listed below. Other distributions may use different package names.

```sh
sudo apt-get update
sudo apt-get install -y libasound2-dev libfontconfig1-dev libfreetype-dev \
  libwayland-dev libxkbcommon-x11-dev libxkbcommon-dev libxcb1-dev \
  libx11-xcb-dev libxcb-xkb-dev libxcb-render0-dev libxcb-shape0-dev \
  libxcb-xfixes0-dev libvulkan-dev libssl-dev libclang-dev libdbus-1-dev libzstd-dev
```

## Run locally

```sh
git clone --branch main https://github.com/ImanFallahzadeh/FilePika.git
cd FilePika
cargo run --locked -p filepika -- ./crates
```

The path after `--` selects the starting directory. Omit it to use the configured startup location. A development build can check releases manually without replacing its executable.

## Check a change

```sh
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
cargo build --release --locked -p filepika
```

Use `rustup component add rustfmt clippy` if either tool is missing. The workspace tests cover filesystem behavior and simulated GPUI interactions.

Two integration checks require extra resources. Run them separately from the repository root.

| Check | Command | Requirements |
| --- | --- | --- |
| FTP and SFTP round trip | `python scripts/test_network.py` | Python, rclone and ssh-keygen. The script starts temporary loopback servers. Set FILEPIKA_TEST_EXE to the rclone path if needed. |
| Published asset verification | `cargo test --locked -p filepika verify_live_release -- --ignored --nocapture` | Internet access. Downloads and checks the current package without installing it. |

## Package locally

Windows embeds the icon in the executable. On macOS run `sh packaging/package.sh macos` and open `target/release/FilePika.app`. On Linux, `sh packaging/package.sh linux` installs the release binary, desktop entry and icons for your user.

See [Architecture](https://github.com/ImanFallahzadeh/FilePika/wiki/Architecture), [Release process](https://github.com/ImanFallahzadeh/FilePika/wiki/Release-Process) and [how to report an issue](https://github.com/ImanFallahzadeh/FilePika/wiki/Troubleshooting).
