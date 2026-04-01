# 04 — Build-Time Feature Flags

> 32 feature flags compiled into the Claude Code binary at build time. Dead code paths are tree-shaken by `bun:bundle` at compile time — disabled features don't exist in the binary at all.

---

| Flag | Description |
|------|-------------|
| `KAIROS` | Persistent always-on assistant with daily logs and dream consolidation |
| `PROACTIVE` | Background sleeping agents with periodic tick prompts |
| `COORDINATOR_MODE` | Multi-agent orchestration — Claude as manager |
| `BRIDGE_MODE` | Remote control via phone or claude.ai browser interface |
| `DAEMON` | Background session supervisor (`docker ps` for AI agents) |
| `BG_SESSIONS` | Background session support |
| `ULTRAPLAN` | 30-minute remote cloud planning sessions |
| `BUDDY` | AI companion pet next to terminal prompt |
| `TORCH` | ??? — opaque, purpose unknown |
| `WORKFLOW_SCRIPTS` | Workflow automation scripts |
| `VOICE_MODE` | Voice input pipeline (`/voice` command works) |
| `TEMPLATES` | Job/task templates |
| `CHICAGO_MCP` | Computer Use (mouse, clicks, screenshots) — live for Max/Pro |
| `UDS_INBOX` | Unix domain socket cross-session IPC |
| `REACTIVE_COMPACT` | Real-time context compaction |
| `CONTEXT_COLLAPSE` | Smart context collapse |
| `HISTORY_SNIP` | Snippet-based history compression |
| `CACHED_MICROCOMPACT` | Cached incremental compaction |
| `TOKEN_BUDGET` | Per-turn token budgets |
| `EXTRACT_MEMORIES` | Background memory extraction |
| `OVERFLOW_TEST` | Overflow testing harness |
| `TERMINAL_PANEL` | Terminal capture panel |
| `WEB_BROWSER` | Browser automation |
| `FORK_SUBAGENT` | Agent forking |
| `DUMP_SYS_PROMPT` | Print system prompt on launch |
| `ABLATION_BASE` | Research mode — strips Claude to bare metal |
| `BYOC_RUNNER` | Bring Your Own Compute runner |
| `SELF_HOSTED` | Self-hosted deployment mode |
| `MONITOR_TOOL` | Session monitoring tool |
| `CCR_AUTO` | Auto cloud compute runner |
| `MEM_SHAPE_TEL` | Memory shape telemetry / analytics |
| `SKILL_SEARCH` | Experimental skill search |

---

## Notable Details

- **`ABLATION_BASE`** — Setting `CLAUDE_CODE_ABLATION_BASELINE=1` force-enables `CLAUDE_CODE_SIMPLE`, `DISABLE_THINKING`, `DISABLE_COMPACT`, `DISABLE_AUTO_MEMORY`, and `DISABLE_BACKGROUND_TASKS` simultaneously. A research mode that strips Claude to bare metal.
- **`CHICAGO_MCP`** — Computer Use is internally codenamed "Chicago" and gated behind `tengu_malort_pedway`. Employees bypass via `ALLOW_ANT_COMPUTER_USE_MCP`.
- **`TORCH`** — No documentation found in any source reference. Purpose completely opaque.
- **`VOICE_MODE`** — Has an emergency kill-switch named `tengu_amber_quartz_disabled`, suggesting it's still in active testing.
