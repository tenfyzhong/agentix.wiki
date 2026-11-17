# Installation

### Install

#### macOS and Linux

Install Agentix with Homebrew:

```sh
brew tap tenfyzhong/tap
brew install agentix
```

Install the standalone task manager separately with `brew install tenfyzhong/tap/taskix`. Agentix is not required for standalone Taskix.

The Codex backend requires Codex CLI 0.153.0 or newer from the official standalone installer. The Homebrew Codex package does not include the managed app-server layout Agentix needs.

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

#### Windows (x86_64)

Download `agentix-<version>-x86_64-pc-windows-msvc.zip` and `SHA256SUMS` from the [latest GitHub release](https://github.com/tenfyzhong/agentix/releases/latest). Verify and extract the archive in PowerShell:

```powershell
$archive = Get-ChildItem .\agentix-*-x86_64-pc-windows-msvc.zip | Select-Object -First 1
Get-FileHash $archive.FullName -Algorithm SHA256
Expand-Archive $archive.FullName -DestinationPath .\agentix
$env:Path = "$(Resolve-Path .\agentix);$env:Path"
```

Keep the extracted directory in a stable location and add it to your user `PATH`. Pi/OMP live bridges support loopback TCP endpoints on Windows. Codex Unix sockets and rmux/tmux terminal delivery require macOS/Linux; standalone Taskix and task plugins also support Windows. See [bridge setup](https://github.com/tenfyzhong/agentix/wiki/Pi-and-OMP) for matching service and host endpoints.

#### Separate release archives

Each [GitHub release](https://github.com/tenfyzhong/agentix/releases/latest) publishes Agentix and taskix separately, using the same version and targets (macOS arm64, Linux x86_64/arm64, and Windows x86_64):

- `agentix-<version>-<target>.tar.gz`: Agentix, its example configuration, and its shell completions.
- `taskix-<version>-<target>.tar.gz`: taskix, its example configuration, its shell completions, task documentation, and `plugins/taskix-manager/`.

Both archives include `README.md` and `LICENSE`. Windows also has `.zip` archives for each tool. The shared `SHA256SUMS` covers both tools and all archive formats. Verify the downloaded archive against its matching checksum before extracting it, then add the extracted binary's directory to `PATH`.

Download the taskix archive to use the task board independently; Agentix is not required. Download both archives if you need both tools. Keep the taskix plugin directory at a stable path and follow the [plugin activation guide](https://github.com/tenfyzhong/agentix/wiki/Taskix-Manager).

#### Build from source

Install the Rust toolchain declared by `rust-toolchain.toml`, then run:

```sh
make release
```

The binaries are written to `target/release/agentix` and `target/release/taskix` (`.exe` on Windows).

To build and install both local CLIs through Homebrew, run `make update VERSION=local`.
The local Cellar version matches each binary's `-V` output, such as
`0.8.2+dev.21839dcd319f`, including `.dirty` when present. This requires the tap's
CLI-version local installer. `PROFILE=debug` selects a debug build; release is the
default. Each CLI version has one installed profile. Updating the same version
replaces its keg when binary/resource content or profile changes; unchanged
snapshots are reused. `make switch VERSION=local PROFILE=release` selects an
already installed release build, including legacy local versions. Services are
not restarted automatically.


### Terminal multiplexer (optional)

Install and start rmux, tmux, or Rex before Agentix to create new agent sessions from Telegram, Feishu, or Slack. The default `multiplexer.kind = "auto"` selects a responding rmux service first, then tmux, then local Rex. Explicit `rmux` verifies the native protocol; explicit `tmux` accepts a responding compatible interface. Explicit `rex` requires a local Rex server. Only a detected backend exposes its `/rmux`, `/tmux`, or `/rex` command; no terminal command appears when no backend is available. Restart Agentix to refresh detection. Creating a session, window, or split first previews its directory. Confirm with `Create` to open an empty shell pane, then choose a configured agent to launch in it. Existing idle panes also offer `Run agent`. The directory is inferred from the attached agent or target terminal, falling back to the current user’s HOME. `Choose directory` supports browsing and entering a path for this creation only; no task board is required. A multiplexer is optional for connecting to existing Codex sessions.

See [terminal workspaces](https://github.com/tenfyzhong/agentix/wiki/Usage#terminal-workspaces) for details.

### Shell completions

Both CLIs support `completions bash`, `completions zsh`, and `completions fish`.
For example, use `agentix completions bash` or `taskix completions bash`.
Generation requires no configuration, running server, or task database.

For bash, add this line to `~/.bashrc` (or `~/.bash_profile` on macOS):

```bash
source <(agentix completions bash)
source <(taskix completions bash)
```

For zsh, save the completion file:

```zsh
mkdir -p ~/.zsh/completions
agentix completions zsh > ~/.zsh/completions/_agentix
taskix completions zsh > ~/.zsh/completions/_taskix
```

Add the following to `~/.zshrc`, placing the `fpath` line before any existing
`compinit` call. If your shell framework already calls `compinit`, use that call
instead of adding another one:

```zsh
fpath=(~/.zsh/completions $fpath)
autoload -Uz compinit
compinit
```

For fish:

```fish
mkdir -p ~/.config/fish/completions
agentix completions fish > ~/.config/fish/completions/agentix.fish
taskix completions fish > ~/.config/fish/completions/taskix.fish
```

Restart your shell after installation. Regenerate saved files after upgrading
either CLI. Source checkouts include ready-to-use files
in `completions/`: `agentix.bash`, `_agentix`, `agentix.fish`, `taskix.bash`,
`_taskix`, and `taskix.fish`. Each release archive includes only its own CLI's
three completion files. Enable only the CLIs you have installed. You can
source the bash files or copy the zsh/fish files to the directories above.


Next: [configure and start Agentix](https://github.com/tenfyzhong/agentix/wiki/Getting-Started#configure).

Rex executable discovery checks PATH and, on macOS, Rex.app and Rex Beta.app in `/Applications` and `~/Applications`. Rex terminal integration requires a local Unix socket on macOS/Linux; remote hosts and Windows are not supported. See [Configuration and Operations](Configuration-and-Operations#rex-local-terminals).
