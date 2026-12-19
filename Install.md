# Install

## Prebuilt binaries

Every release has archives for Windows, macOS, Linux and Android. Take the one for your system from the [releases page](https://github.com/CluvexStudio/Aether/releases/latest).

| System | Archive |
| --- | --- |
| Windows x86_64 | `aether-windows-x86_64.zip` |
| macOS, Apple Silicon | `aether-macos-arm64.tar.gz` |
| macOS, Intel | `aether-macos-x86_64.tar.gz` |
| Linux, glibc 2.34 or newer | `aether-linux-x86_64.tar.gz`, `aether-linux-arm64.tar.gz`, `aether-linux-armv7.tar.gz` |
| Linux, static | `aether-linux-x86_64-musl.tar.gz`, `aether-linux-aarch64-musl.tar.gz`, `aether-linux-armv7-musl.tar.gz` |

The static builds run on any Linux, old ones and OpenWrt included. Each archive has a `.sha256` file next to it, and `SHA256SUMS.txt` lists all of them:

```sh
sha256sum -c aether-linux-x86_64.tar.gz.sha256
```

The macOS builds are not notarized. Remove the quarantine flag once after extracting:

```sh
xattr -d com.apple.quarantine aether
```

On Windows, `run-aether.bat` in the zip opens a terminal and keeps it open after Aether exits, so any error stays on screen.

## Termux

```sh
curl -fsSL https://raw.githubusercontent.com/CluvexStudio/aether/main/aether.sh -o aether.sh
chmod +x aether.sh
./aether.sh install
```

The script picks the build for your CPU, checks its hash and puts `aether` in `$PREFIX/bin`. `./aether.sh update` and `./aether.sh uninstall` do what they say.

## Docker

```sh
docker run -it -p 127.0.0.1:1819:1819 -v aether-data:/data ghcr.io/cluvexstudio/aether:latest
```

The volume keeps your identity between runs. Without it every start registers a new device, and Cloudflare soon rate limits the address. Keep the port on `127.0.0.1`: the proxy has no password, and `-p 1819:1819` would open it to everyone who can reach the host.

Environment variables skip the prompts:

```sh
docker run -it -p 127.0.0.1:1819:1819 -v aether-data:/data \
  -e AETHER_PROTOCOL=masque -e AETHER_SCAN=balanced \
  ghcr.io/cluvexstudio/aether:latest
```

## From source

You need stable Rust, a C/C++ compiler and CMake. quiche is part of the repository, next to `aether`, so build from inside `aether/`:

```sh
git clone https://github.com/CluvexStudio/Aether
cd Aether/aether
cargo build --release
```

The binary is `aether/target/release/aether`. `cargo build --release --features tor` adds the Tor modes. For a Docker image of your own, run `docker build -t aether .` in the repository root.
