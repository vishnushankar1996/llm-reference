# 03 — Secret CLI Flags

> Undocumented launch flags compiled into the Claude Code binary.

---

| Flag | Description | Available |
|------|-------------|-----------|
| `--bare` | Launch with no hooks, plugins, or memory loaded | ✅ Yes |
| `--dump-system-prompt` | Print the full system prompt to stdout and exit | — |
| `--daemon-worker=<k>` | Launch as a numbered daemon subprocess | — |
| `--computer-use-mcp` | Start the Computer Use MCP server | — |
| `--claude-in-chrome-mcp` | Start the Chrome MCP server | — |
| `--chrome-native-host` | Enable Chrome native messaging host mode | — |
| `--bg` | Launch session in background tmux | ✅ Yes |
| `--spawn` | Spawn mode for subagent processes | — |
| `--capacity <n>` | Set parallel worker limit | — |
| `--worktree` / `-w` | Run in git worktree isolation | ✅ Yes |

---

## Notes

- `--bare` is useful for scripting: strips all plugin side effects and memory injection, giving a clean baseline Claude session.
- `--bg` combined with Daemon Mode (`DAEMON` feature flag) allows persistent background sessions manageable via `claude daemon ps`.
- `--computer-use-mcp` maps to the `CHICAGO_MCP` feature flag — Computer Use is internally codenamed **Chicago**.
- `--claude-in-chrome-mcp` enables the browser automation MCP server for the Claude in Chrome product.
- `--dump-system-prompt` corresponds to the `DUMP_SYS_PROMPT` build flag and the `--dump-system-prompt` launch flag in the binary.
