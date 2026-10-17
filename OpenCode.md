# OpenCode

Agentix connects to the original OpenCode TUI using its plugin API. OpenCode 1.19.3 or newer is required. Keep that terminal running while using IM; attaching does not start a resumed copy of the agent.

## Availability

OpenCode support is unreleased and currently available from the feature checkout. Build/install Agentix and Taskix from that checkout and use `SOURCE=local` below. `SOURCE=main` becomes usable after this support lands on `main`; published release binaries do not yet include it.

## Install the plugins

Install the matching Agentix and Taskix builds, OpenCode, Node.js 24+ and npm. From the feature checkout, run:

```sh
make plugin SOURCE=local HOSTS=opencode
```

After the support lands on `main`, install from an Agentix checkout with Git available:

```sh
make plugin SOURCE=main HOSTS=opencode
```

Use these Make targets to install OpenCode support. Direct `opencode plugin` installation of the repository package is unsupported: the native installer does not install its nested OpenCode-only dependency or configure both entrypoints.

OpenCode is an explicit selection: bare `make plugin` still targets Codex, Pi, OMP and Claude Code. The installer stages a package under `.agentix-plugin` inside the OpenCode configuration directory and installs its pinned dependency automatically. No manual npm repair is required.

The configuration directory is `OPENCODE_CONFIG_DIR`, or `$XDG_CONFIG_HOME/opencode`, defaulting to `~/.config/opencode`. The installer adds separate plugin file URLs to `tui.json`/`tui.jsonc` and `opencode.json`/`opencode.jsonc`. The TUI entrypoint provides Agentix Bridge; the server entrypoint provides Taskix Manager. Existing unrelated configuration, comments and plugin references are preserved. When both JSON and JSONC files exist, the installer removes stale Agentix references from both and adds the current reference once to JSONC.

An update stages its dependency installation before replacing the previous plugin package and configuration. A dependency installation failure preserves that previous installation. Restart OpenCode after installing or updating. To remove these integrations:

```sh
make remove-plugin HOSTS=opencode
```

Removal preserves unrelated plugins and settings. See [Taskix Manager](https://github.com/tenfyzhong/agentix/wiki/Taskix-Manager) for Taskix configuration and optional routing.

## Configure Agentix

Add this table to `~/.config/agentix/config.toml` alongside your chat channel:

```toml
[agent.opencode]
command = "opencode"
state_dir = "~/.local/share/agentix/opencode"
```

The fields shown are their defaults. `state_dir` contains Agentix delivery receipts and queues; it is separate from OpenCode's database. If you customize it, export the same absolute path in terminals that start OpenCode:

```sh
export AGENTIX_OPENCODE_STATE_DIR=/absolute/path/to/opencode-bridge-state
```

For a custom `[server].endpoint`, also export `AGENTIX_CONTROL_ENDPOINT` with the matching value. For example:

```sh
export AGENTIX_CONTROL_ENDPOINT=unix:///absolute/path/to/control.sock
```

For loopback TCP, including Windows, use an endpoint such as `tcp://127.0.0.1:32198` on both sides. Agentix supplies the configured endpoint and state directory to OpenCode sessions launched from its terminal menu.

## Start and attach

Start `agentix serve`. In another terminal, change to your project directory and run `opencode`. Run `agentix doctor`, then select the session with `/sessions opencode` in IM. Public IDs have the form `opencode:<native-session-id>`.

With rmux or tmux available to Agentix, `/rmux opencode` or `/tmux opencode` opens the corresponding terminal menu. Choose a pane and start OpenCode there to attach the new session. Ordinary attachment to an existing TUI does not require a multiplexer.

## Supported controls

Send ordinary chat messages for prompts and streamed replies. `/last`, `/history`, `/stop`, `/queue`, `/queue resume`, `/queue clear`, `/new`, `/status`, `/rename`, `/model`, `/compact`, `/diff` and `/skills` use native APIs or the bridge's delivery queue. The session's help shows available controls. Steering, fork and reasoning controls are not exposed.

An IM model choice updates the native session model. The original TUI still sends its own locally selected model with its next prompt, so select the same model there if you want later terminal prompts to use it.

`/new` stops active work and creates a new native session in the same TUI. Agentix follows the replacement. Resuming an existing session does not inherit another session's queue. `/detach` leaves the terminal running.

## Permissions and questions

Native permission requests appear as IM actions preserving OpenCode's choices: **Allow once**, **Always allow**, and **Reject**. **Always allow** retains OpenCode's native rule scope; it is not limited to the current IM attachment.

Questions appear one at a time. Multiple-choice questions allow selecting several options before **Submit**. An **Other…** path is hidden when the native event explicitly sets `custom: false`. OpenCode's built-in question tool may omit that field, in which case custom input remains available. Agentix submits all answers together; rejection uses OpenCode's question rejection operation. Answering in the original TUI retires the corresponding IM controls. Old buttons cannot answer a later request.

## Queue recovery

The bridge records accepted delivery IDs before submission and does not automatically resend them after a lost response or restart. An in-flight delivery recovered from disk is marked uncertain and pauses the queue. Inspect `/history` and `/queue`, then use `/queue clear` to abandon the uncertain receipt before submitting a new request if needed. Clearing does not cancel a prompt OpenCode already accepted.

The sidecar directory uses owner-only permissions and contains delivery state. Preserve it when restarting. These local writes support process-restart recovery; they are not a power-loss durability guarantee. See the [technical protocol](https://github.com/tenfyzhong/agentix/blob/main/docs/host-protocol.md#opencode) for implementation boundaries.

## Native turn identity and limits

The bridge's dependency-free server companion records original user-part identity.
Taskix uses the same generated native-turn contract and stamps idempotently when
installed. Native compaction summaries and copied prompts remain one user turn,
including marked repeated text, multipart prompts and attachments. Older history
without these marks uses a heuristic; identical repeated prompts can be ambiguous.

The remote queue accepts up to 128 prompts / 8 MiB, with 256 KiB per prompt. History
reads are limited to twenty pages of 200 native messages within five seconds.
Bridge caches retain 4,096 message/alias entries and 8,192 parts / 8 MiB of part
text, with active identities pinned as needed. Prompt identity stores fingerprints
and short prefixes, limited to 4,096 entries / 1 MiB. Projected user parts exclude
attachment bodies and full text, bounded at 128 user records, 256 parts per user,
4,096 parts total / 1 MiB. These cache projections do not truncate model input or
native history. Sidecar checkpoints limit the delta
journal to 4,096 records / 1 MiB between checkpoints. Hot delivery receipts retain
2,048 entries / 1 MiB except active work; older receipts remain in a disk archive
for exact retry deduplication. The archive intentionally grows with distinct
deliveries; these limits do not cap a session's lifetime.

Taskix keeps up to 64 inactive native-session wrappers. Idle wrappers stop lease
timers and check ownership from current context; active owned leases continue
renewing and are not evicted just to meet the idle limit.

## Validation boundary

Isolated macOS tests cover the installed OpenCode 1.19.3 plugins, original
terminal and IM-created tmux/rmux sessions, actual Taskix CLI and SQLite, streamed
output, queue/crash recovery, native permission/question replies, compaction and
session replacement. The production Engine test replaces the Agentix service
components while a permission is pending and verifies a fresh action works while
the old token is rejected. Telegram HTTP and model-provider services are local
fixtures. This does not verify live IM account delivery, production providers,
all platforms, or complete branch coverage. A separate Linux ARM64 container
run passed with Node 24.0.0, npm 11.3.0, OpenCode 1.19.3 and source-built Taskix: it
covered the installed headless TCP integration, native history/skill/tool schema
and attachment/compaction identity under isolated credentials. It did not run
the full Linux IM/tmux/rmux chain. Windows native CI is wired but has not been
executed locally. See the
[integration coverage map](https://github.com/tenfyzhong/agentix/blob/main/docs/integration-coverage.md#opencode)
and [performance measurements](https://github.com/tenfyzhong/agentix/blob/main/docs/performance.md#opencode-working-set-and-taskix-overhead).
