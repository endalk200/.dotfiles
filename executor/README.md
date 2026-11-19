# Executor

[Executor](https://executor.sh) serves the coding agents' shared MCP tools at `http://127.0.0.1:4312/mcp`. Claude Code reaches it through the `executor` plugin in `claude-plugins/`, Codex through `[mcp_servers.executor]` in `.codex/config.toml`, and OpenCode through `mcp.servers.executor` in `.config/opencode/opencode.json`.

A launch agent runs `executor serve` at login and starts it again when it exits, including after `brew upgrade` replaces the binary. This folder is not linked into your home directory.

## Set up a new machine

```sh
brew install usefulsoftwareco/tap/executor-beta
executor service stop 2>/dev/null   # only one server may own its data directory
sed -e "s|__HOME__|$HOME|g" -e "s|__BREW_PREFIX__|$(brew --prefix)|g" \
  ~/.dotfiles/executor/dev.endalk200.executor.plist.template \
  > ~/Library/LaunchAgents/dev.endalk200.executor.plist
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/dev.endalk200.executor.plist
codex mcp login executor
```

Logs go to `~/Library/Logs/executor.log`.
