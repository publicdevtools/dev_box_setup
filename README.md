# dev_box_setup
`devboxsetup` sets up a macOS, Linux or WSL development machine. It installs only what is missing and does not upgrade software you already have.

Supported: macOS, Debian/Ubuntu, Fedora and WSL.

## What it installs and configures
Anything already installed is skipped. Run `devboxsetup list` to see what is missing on your machine.

### Base system
| Tool | Notes |
|---|---|
| Xcode command line tools | macOS only |
| Build tools, curl, git, zsh, unzip | Linux and WSL only, using apt or dnf |
| [Homebrew](https://brew.sh) | Package manager used to install most of the tools below |

### Apps (macOS only)
Sublime Text, iTerm2, Ghostty, DBeaver, pgAdmin 4, MesloLGS Nerd Font

### Shell and terminal
| Tool | What it sets up |
|---|---|
| zsh | Newer version on macOS; made the login shell on Linux and WSL |
| Oh My Zsh | zsh framework |
| Powerlevel10k | Prompt theme |
| tmux | Terminal multiplexer |
| TPM | tmux plugin manager, plus the plugins listed in `~/.tmux.conf` |
| vim | Editor |
| vim-plug | vim plugin manager, plus the plugins listed in `~/.vimrc` |
| bash-completion | Installed and added to `~/.bash_profile` |
| direnv | Per-folder environment variables |
| xclip, wl-clipboard | Linux only: clipboard support for tmux |
| tree, jq | Directory listing and JSON processing |

### Git
git, git-flow, Git LFS (installed and enabled), GitHub CLI (`gh`)

### Languages and development
| Tool | What it sets up |
|---|---|
| Go | |
| Air | Live reload for Go projects |
| Node.js | |
| PostgreSQL 17 | Installed and started as a service (WSL needs systemd enabled) |
| dbmate | Database migrations |
| Firebase CLI | Includes the local emulator |

### Security and secrets
| Tool | What it sets up |
|---|---|
| OpenSSH | Full version, needed for YubiKey (FIDO2) |
| gopass | Password store; creates a GPG key if you don't have one |
| pinentry | Passphrase prompt for GPG (`pinentry-mac` on macOS) |
| gpg-agent | Caches the passphrase for 8 hours, up to 24 |
| GPG system services | Linux and WSL: masks the system ones so they don't conflict with Homebrew's GPG |

### Dotfiles
chezmoi applies settings for zsh, Powerlevel10k, git, tmux, vim and Ghostty. They are built into the program, so no extra download or account is needed. It asks for your name and git email the first time.

**These replace your own config files** (such as `~/.zshrc`, `~/.gitconfig`, `~/.tmux.conf` and `~/.vimrc`). The old versions are saved in `~/.dotfiles-backup/<date>/`. To keep your files as they are, pass `--skip dotfiles`.

## Quick install
Run this in a terminal on any supported system. It only downloads: it picks the right file for your machine, checks it and saves it as `~/.local/bin/devboxsetup`. Nothing is set up yet.

```sh
curl -fsSL https://github.com/publicdevtools/dev_box_setup/releases/latest/download/install.sh | sh
```

Without curl (some fresh Linux installs):

```sh
wget -qO- https://github.com/publicdevtools/dev_box_setup/releases/latest/download/install.sh | sh
```

## Run it
When you're ready to set up the machine:

```sh
~/.local/bin/devboxsetup setup
```

To see what it would do first, without changing anything:

```sh
~/.local/bin/devboxsetup setup --dry-run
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
| `devboxsetup dotfiles` | Applies only the settings. |
| `devboxsetup help` | Lists every command and flag. |
| `devboxsetup update` | Replaces the program with the latest release. |

Run setup as your normal user, not with `sudo`. It asks for your password when it needs it.

To use your own settings instead of the built-in ones, pass `--dotfiles-repo <git URL>`; the repo must contain `scripts/install.sh`. To leave settings alone, pass `--skip dotfiles`.
