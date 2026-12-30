# dev_box_setup
`devboxsetup` sets up a macOS, Linux or WSL development machine. It installs only what is missing and does not upgrade software you already have.

Supported: macOS, Debian/Ubuntu, Fedora and WSL.

## Quick install
Run this in a terminal on any supported system. It picks the right download, checks it and installs it to `~/.local/bin`.

```sh
curl -fsSL https://github.com/publicdevtools/dev_box_setup/releases/latest/download/install.sh | sh
~/.local/bin/devboxsetup setup
```

Without curl (some fresh Linux installs):

```sh
wget -qO- https://github.com/publicdevtools/dev_box_setup/releases/latest/download/install.sh | sh
~/.local/bin/devboxsetup setup
```

## Manual download
| System | Processor | Download |
|---|---|---|
| macOS | Apple silicon (M1 and later) | [devboxsetup-darwin-arm64](https://github.com/publicdevtools/dev_box_setup/releases/latest/download/devboxsetup-darwin-arm64) |
| macOS | Intel | [devboxsetup-darwin-amd64](https://github.com/publicdevtools/dev_box_setup/releases/latest/download/devboxsetup-darwin-amd64) |
| Linux or WSL | x86-64 | [devboxsetup-linux-amd64](https://github.com/publicdevtools/dev_box_setup/releases/latest/download/devboxsetup-linux-amd64) |
| Linux or WSL | ARM64 | [devboxsetup-linux-arm64](https://github.com/publicdevtools/dev_box_setup/releases/latest/download/devboxsetup-linux-arm64) |

[checksums.txt](https://github.com/publicdevtools/dev_box_setup/releases/latest/download/checksums.txt) has the SHA-256 of each file.

Run `uname -m` to find your processor: `arm64` or `aarch64` is ARM, `x86_64` is Intel/x86-64.

After downloading, run these in the folder that has the file. Replace the file name with the one you downloaded.

macOS:

```sh
chmod +x devboxsetup-darwin-arm64
# Only needed for browser downloads: allow macOS to run it
xattr -d com.apple.quarantine devboxsetup-darwin-arm64
./devboxsetup-darwin-arm64 setup
```

Linux or WSL (on WSL, run this inside the Linux terminal):

```sh
chmod +x devboxsetup-linux-amd64
./devboxsetup-linux-amd64 setup
```

## Commands
If you used the quick install, use `~/.local/bin/devboxsetup`, or add `~/.local/bin` to your PATH.

| Command | What it does |
|---|---|
| `devboxsetup setup` | Installs and configures whatever is missing. |
| `devboxsetup setup --dry-run` | Shows what setup would do, without changing anything. |
| `devboxsetup setup --only jq,tmux` | Runs only these steps. |
| `devboxsetup setup --skip firebase` | Runs everything except these steps. |
| `devboxsetup list` | Shows every step and whether it is done. |
| `devboxsetup update` | Replaces the program with the latest release. |

Run setup as your normal user, not with `sudo`. It asks for your password when it needs it.

The `dotfiles` step clones a private repository by default. To use your own, pass `--dotfiles-repo <git URL>`; it must contain `scripts/install.sh`. To leave it out, pass `--skip dotfiles`.
