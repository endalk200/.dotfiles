# Dotfiles

This repository contains my personal configuration files (dotfiles) for various tools and applications that I use on a daily basis. These dotfiles help in setting up a consistent and efficient development environment across different machines.

## Set up a new machine

Install your tools, then link the dotfiles into your home directory with Stow:

```sh
brew install stow
git clone https://github.com/endalk200/.dotfiles.git ~/.dotfiles
cd ~/.dotfiles
stow --verbose --target="$HOME" .
```

If Stow reports conflicts, move the existing conflicting configs to a backup location and rerun the command. Reload your tools afterward.

After pulling updates, run `stow --verbose --target="$HOME" .` from `~/.dotfiles` again to link new files.

## Scrawl

`.config/scrawl/config.json` sets Scrawl's shortcuts: Record is `⇧⌘W` and Paste last capture is `⇧⌘V`, which keeps `⌥⇧S` and `⌥⇧V` free for AeroSpace. Stow links the whole `~/.config/scrawl` folder, because Scrawl saves by replacing the file, which would break a link to the file alone. Scrawl reads the file at launch, so restart it after editing.

Scrawl also writes a generated `ingestToken` into this file. A git filter removes it before it is committed. Git filters live in each clone's local config, so set it up after cloning:

```sh
git config filter.strip-scrawl-token.clean "jq 'del(.ingestToken)'"
git config filter.strip-scrawl-token.smudge cat
git config filter.strip-scrawl-token.required true
```

## AI coding agents

Claude Code (`.claude/settings.json`), Codex (`.codex/config.toml`), and OpenCode (`.config/opencode/opencode.json`) configs are tracked here. They send model requests through [agent-proxy](https://github.com/endalk200/agent-proxy) at `http://127.0.0.1:8318`, which serves the Claude and ChatGPT subscriptions signed in to it. Each client reads the proxy key with `agent-proxy key` or from `~/.local/share/agent-proxy/key`.

To set agent-proxy up on a new machine, install it from its repo (`bun run install-local`, then `agent-proxy daemon install`), add each account with `agent-proxy accounts add claude` or `codex`, and point a client at it with `agent-proxy connect <client>`. `connect` writes through these files' links into this repo.

[Executor](executor/README.md) serves the agents' shared MCP tools.

### Fall back to CLIProxyAPI

CLIProxyAPI still runs on standby at `http://127.0.0.1:8317` (`brew services`), with its own logins in `~/.cli-proxy-api` and its key in `~/.local/share/agent-gateway/client-key`. Oh My CPA (`http://127.0.0.1:8080`) still records what goes through it. To use it instead of agent-proxy, change these settings and restart the clients:

- **Claude Code** (`.claude/settings.json`): `env.ANTHROPIC_BASE_URL` to `http://127.0.0.1:8317`, and `apiKeyHelper` to `cat /Users/endalk200/.local/share/agent-gateway/client-key`.
- **Codex** (`.codex/config.toml`): `model_provider = "cliproxyapi"`. That provider is already defined there.
- **OpenCode** (`.config/opencode/opencode.json`): in the `claude-agent` and `agent-proxy-codex` providers, set `baseURL` to `http://127.0.0.1:8317` and `http://127.0.0.1:8317/v1`, and `apiKey` to `{file:~/.local/share/agent-gateway/client-key}`.

To go back, run `agent-proxy connect <client>` for each one, and set Codex's `model_provider` back to `"agent-proxy"`.

Logins CLIProxyAPI has not used for months may have expired. Sign in again with `cliproxyapi --claude-login` or `--codex-login`.

## Agent skills

[endalk200/skills](https://github.com/endalk200/skills) is the source of truth for agent skills. This repository installs the subset listed in `skills-lock.json`, and the skill files are committed, so a fresh clone needs only Stow:

- `.agents/skills/<name>/` holds each skill. Stow links `~/.agents` to this folder, so Codex, OpenCode, and other agents that read `~/.agents/skills` see every skill.
- `.claude/skills/<name>` links to that folder for Claude Code. Stow links each one into `~/.claude/skills`.

After pushing changes to the skills repository, update the installed copies and commit them:

```sh
skills-sync
git add skills-lock.json .agents/skills .claude/skills
git commit -m "chore(skills): sync from endalk200/skills"
```

`skills-sync` removes listed skills that the source no longer ships, updates the rest to the source's latest commit, deletes dead links from `~/.claude/skills`, and restows.

To change which skills are installed, run one of these from `~/.dotfiles`, then run `skills-sync`:

```sh
npx skills add endalk200/skills --skill <name> -a claude-code -a codex -y
npx skills remove <name> -y
```

Name both agents when adding. With only `claude-code`, the CLI copies the skill into `.claude/skills` instead of linking it, and the other agents never see it. Run `npx skills` without `-g`: `~/.agents` is this repository's folder, so a global install writes here under a separate lock file and leaves links that Stow does not own.

`.agents/skills/rex` comes from `rex skill setup`, not the skills repository.

`.agents/skills/ardia` and `.agents/skills/cua-driver` come from the Ardia CLI, not the skills repository. Ardia won't install into `~/.agents` because it is a link, so install from this folder instead: `cd ~/.dotfiles && ardia skills install --target general --project`. Ardia records that folder and rewrites it on each CLI update. CLI updates also run `ardia skills install --auto`, which can put copies back in `~/.claude/skills` or `~/.config/opencode/skills`. Delete those copies and rerun Stow.

## Tools Configured

- Neovim
- Zsh
- Starship
- Tmux
- iTerm2
- Lazygit

## Directory structure

```
.
├── .config
│   ├── lazygit
│   │   └── config.yml
│   ├── nvim
│   │   ├── init.lua
│   │   ├── lazy-lock.json
│   │   └── lua
│   │       └── endalk200
│   │           ├── core
│   │           │   ├── init.lua
│   │           │   ├── keymaps.lua
│   │           │   └── options.lua
│   │           ├── lazy.lua
│   │           └── plugins
│   │               ├── alpha.lua
│   │               ├── autopairs.lua
│   │               ├── bufferline.lua
│   │               ├── colorscheme.lua
│   │               ├── comment.lua
│   │               ├── disabled.lua
│   │               ├── dressing.lua
│   │               ├── formatting.lua
│   │               ├── gitsigns.lua
│   │               ├── harpoon.lua
│   │               ├── indent-blankline.lua
│   │               ├── init.lua
│   │               ├── lazygit.lua
│   │               ├── linting.lua
│   │               ├── lsp
│   │               │   ├── lspconfig.lua
│   │               │   └── mason.lua
│   │               ├── lualine.lua
│   │               ├── nvim-cmp.lua
│   │               ├── nvim-tree.lua
│   │               ├── substitute.lua
│   │               ├── surround.lua
│   │               ├── telescope.lua
│   │               ├── todo-comments.lua
│   │               ├── treesitter.lua
│   │               ├── trouble.lua
│   │               ├── vim-maximizer.lua
│   │               └── which-key.lua
├── .p10k.zsh
├── .stow-local-ignore
├── .tmux.conf
├── .zshrc
├── README.md
├── iterm-config.json
├── rip.sh
└── tmux-sessions.sh
```

`brew install stow`

`brew install lazygit`

`brew install neovim`

`brew install zoxide`
