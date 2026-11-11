# Agentix user documentation

Agentix connects local Codex, Pi, Oh My Pi, Claude Code, OpenCode, and Antigravity sessions to Telegram, Feishu, or Slack. This Wiki covers installation, configuration, and everyday use.

## Start here

1. [Getting started](https://github.com/tenfyzhong/agentix/wiki/Getting-Started): install Agentix, configure a backend and chat channel, start the service, and claim your bot.
2. [Installation](https://github.com/tenfyzhong/agentix/wiki/Installation): release archives, Windows, source builds, terminal multiplexers, and shell completions.
3. [Plugin installation](https://github.com/tenfyzhong/agentix/wiki/Plugin-Installation): native installation, updates and removal for all six agent hosts, without cloning Agentix.
4. [Using Agentix](https://github.com/tenfyzhong/agentix/wiki/Usage): attach a session, send prompts, use commands, inspect history, and manage queues.

## Set up your environment

| Guide | What it covers |
| --- | --- |
| [Configuration and operations](https://github.com/tenfyzhong/agentix/wiki/Configuration-and-Operations) | Backend tables, Codex proxy setup, Feishu/Telegram bots, service management, reload, and diagnostics |
| [Slack](https://github.com/tenfyzhong/agentix/wiki/Slack) | Socket Mode, owner claiming, slash commands, and chat behavior |
| [Slack setup](https://github.com/tenfyzhong/agentix/wiki/Slack-Setup) | Create and install the Slack app, configure permissions, and synchronize commands |
| [Pi and OMP](https://github.com/tenfyzhong/agentix/wiki/Pi-and-OMP) | Install the live-session bridge, configure endpoints, and use native sessions |
| [Claude Code](https://github.com/tenfyzhong/agentix/wiki/Claude-Code) | Install the bridge, start in rmux/tmux, attach from IM, and recover uncertain delivery |
| [Antigravity](https://github.com/tenfyzhong/agentix/wiki/Antigravity) | Install native agy plugins and attach the original terminal session |
| [OpenCode](https://github.com/tenfyzhong/agentix/wiki/OpenCode) | Install TUI/server plugins, attach sessions, use controls, and answer permissions and questions |
| [Detailed guide](https://github.com/tenfyzhong/agentix/wiki/Detailed-Guide) | Additional setup options, session behavior, and IM task-board navigation |

## Optional Taskix workflows

Taskix works independently of Agentix. Add it when you need Jobs, Tasks, Issues and Milestones, or Obsidian boards.

| Guide | What it covers |
| --- | --- |
| [Taskix](https://github.com/tenfyzhong/agentix/wiki/Taskix) | Configuration, task claims, Plans, Issues and Milestones, Job review, and IM task boards |
| [Taskix Manager](https://github.com/tenfyzhong/agentix/wiki/Taskix-Manager) | Install the host plugin for Codex, Claude Code, Pi, OMP, OpenCode, or Antigravity; configure optional Jev routing |
| [Obsidian](https://github.com/tenfyzhong/agentix/wiki/Obsidian) | Use Obsidian 1.14+ native Bases boards and Taskix Sync |
| [Project memory](https://github.com/tenfyzhong/agentix/wiki/Taskix-Memory) | Enable the separate memory service, choose models, inspect evidence, and correct memories |
| [Backup and recovery](https://github.com/tenfyzhong/agentix/wiki/Backup-and-Recovery) | Configure rclone, schedule backups, verify archives, and restore safely |

## Development documentation

Architecture, protocols, benchmarks, implementation reviews, and automated test coverage remain in the [repository's technical documentation](https://github.com/tenfyzhong/agentix/tree/main/docs). To build, test, or contribute, read [CONTRIBUTING.md](https://github.com/tenfyzhong/agentix/blob/main/CONTRIBUTING.md).
