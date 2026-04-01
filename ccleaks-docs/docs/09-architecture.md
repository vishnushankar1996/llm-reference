# 09 — Architecture

> How Claude Code works under the hood — 2,000+ files, 512K lines, 43 tools, and 39 services.

---

## Key Numbers

| Metric | Value |
|--------|-------|
| Source files | 2,000+ |
| Lines of TypeScript | ~512K |
| Built-in tools | 43 |
| CLI commands | 100+ |
| Service modules | 39 |
| React hooks | 85 |
| UI components | 144 |
| MCP integration files | 24 |
| Utility files | 564 |
| Permission system files | 24 |

---

## 01 — Folder Structure

```
src/                          # 2,000+ files · ~512K lines
├── entrypoints/              # CLI bootstrap & entry points
│   ├── cli.tsx               # Fast-path bootstrap (39KB)
│   ├── init.ts               # Initialization sequence
│   ├── mcp.ts                # MCP server mode entry
│   └── sdk/                  # Agent SDK type definitions
├── commands/                 # 101 dirs · 207 files · CLI command handlers
│   ├── commit.ts             # Git commit command
│   ├── config/               # Settings management
│   ├── memory/               # Memory CRUD commands
│   └── ...                   # doctor, upgrade, login, logout, etc.
├── tools/                    # 43 tools · 184 files
│   ├── BashTool/             # Shell command execution
│   ├── FileReadTool/         # Filesystem reading
│   ├── FileEditTool/         # Precise string replacement
│   ├── AgentTool/            # Subagent spawning & orchestration
│   ├── MCPTool/              # Dynamic MCP tool wrapper
│   ├── WebFetchTool/         # HTTP fetch + HTML→markdown
│   └── ...                   # Glob, Grep, Write, TodoWrite, etc.
├── services/                 # 39 services · 130 files
│   ├── api/                  # Claude API client (Anthropic SDK)
│   ├── mcp/                  # MCP protocol implementation (24 files)
│   ├── tools/                # StreamingToolExecutor, registry
│   ├── compact/              # Context compaction service
│   ├── analytics/            # Telemetry & event tracking
│   ├── oauth/                # Authentication flows
│   └── plugins/              # Community plugin system
├── components/               # 144 files · Ink terminal UI components
├── hooks/                    # 85 React hooks (useStream, useTools…)
├── ink/                      # Custom terminal renderer
│   ├── reconciler.ts         # React reconciler for TTY
│   ├── layout/               # Yoga flexbox engine bindings
│   └── termio/               # ANSI escape sequence parser
├── utils/                    # 564 files · Helper functions
│   ├── permissions/          # Permission system (24 files)
│   ├── bash/                 # Bash AST parser (safety checks)
│   ├── model/                # Model selection & routing
│   ├── settings/             # Settings read/write layer
│   ├── computerUse/          # Computer control utilities
│   └── git.ts                # Git porcelain operations
├── state/                    # Centralized application state
├── bridge/                   # Remote control protocol
├── cli/                      # Transport layer (WS/SSE)
├── memdir/                   # Memory persistence layer
├── tasks/                    # Background task system
├── coordinator/              # Multi-agent orchestration
├── assistant/                # KAIROS persistent mode
├── voice/                    # Voice input pipeline
└── schemas/                  # JSON validation schemas
```

---

## 02 — Boot Sequence

What happens when you type `claude`:

| Step | What happens |
|------|-------------|
| 1 | `cli.tsx` loads — fast-path check: `--version` exits immediately with zero imports. Keeps startup under 50ms for simple flags. |
| 2 | Feature flags evaluated — `bun:bundle` eliminates dead code paths at build time. Feature-gated tools are tree-shaken away. |
| 3 | `main.tsx` initializes — Commander.js parses argv. Subcommand routing dispatches to matching command handler. |
| 4 | Config loaded — reads `settings.json`, all `CLAUDE.md` files in the project tree, and `.envrc` via direnv. |
| 5 | Auth checked — OAuth token from `~/.claude/auth.json` or `ANTHROPIC_API_KEY` validated before any API call. |
| 6 | GrowthBook initialized — remote feature flags fetched asynchronously. Controls gradual rollouts without deploys. |
| 7 | Tools assembled — 43 built-in tools loaded from registry. MCP tool schemas merged in dynamically after server connection. |
| 8 | MCP servers connected — stdio, SSE, and WebSocket transports negotiated in parallel. Capability exchange completes before loop starts. |
| 9 | System prompt built — assembled from 10+ component sources: role definition, tool schemas, `CLAUDE.md`, memory files, git context, OS info. |
| 10 | REPL launched — Ink renders the terminal UI using a custom React reconciler backed by Yoga flexbox. |
| 11 | Query loop begins — event loop enters idle state. Background tasks (MCP heartbeats, analytics flush) run on timers. |

---

## 03 — Query Loop (Core Cycle)

```
User types message
       ↓
createUserMessage() — wraps text in Anthropic message format
       ↓
Append to conversation history (in-memory array)
       ↓
Build system prompt (CLAUDE.md + tools + context + memory files)
       ↓
Stream to Claude API (Anthropic SDK · server-sent events)
       ↓
Parse response tokens as they arrive → render incrementally to terminal
       ↓
  if tool_use blocks found:
       ↓
  findToolByName() — look up in combined tool registry
       ↓
  canUseTool() — check permissions: ask / allow / deny
       ↓
  StreamingToolExecutor — run tools (concurrent-safe, parallel-capable)
       ↓
  Collect tool results → assemble tool_result message blocks
       ↓
  Loop back to API with results ↑
       ↓
Display final response to user (markdown rendered in terminal)
       ↓
Post-sampling hooks: auto-compact · memory extract · dream mode
       ↓
Wait for next input — cycle restarts
```

### Key Implementation Details

- **Streaming by default** — Tokens render to the terminal as they arrive. No waiting for the full response.
- **Parallel tool execution** — When Claude requests multiple tools simultaneously, `StreamingToolExecutor` runs them concurrently.
- **Agentic loop** — Tool use → result → next API call cycles automatically until Claude emits a response with no `tool_use` blocks.
- **React rendering** — Terminal UI re-renders via Ink's reconciler on every state change. Yoga computes flexbox layout; ANSI sequences are diffed to minimise redraws.
- **Interrupt handling** — Ctrl+C during a tool call aborts the executor and sends a cancellation signal. Conversation history is preserved.
- **Post-sampling hooks** — After each assistant turn: context compaction threshold checked, memory extraction runs, optional dream consolidation fires if enabled.

---

## 04 — Tool System (43 Built-in Tools)

### File Operations & Execution

| Category | Tools |
|----------|-------|
| File Operations | `Read` · `Edit` · `Write` · `Glob` · `Grep` · `NotebookEdit` |
| Execution | `Bash` · `PowerShell` |
| Search & Fetch | `WebFetch` · `WebSearch` · `ToolSearch` |

### Agents, Planning & MCP

| Category | Tools |
|----------|-------|
| Agents | `Agent` · `SendMessage` · `TaskCreate` · `TaskGet` · `TaskList` · `TaskUpdate` · `TaskStop` · `TaskOutput` |
| Planning | `EnterPlanMode` · `ExitPlanMode` · `EnterWorktree` · `ExitWorktree` |
| MCP | `MCPTool` · `ListMcpResources` · `ReadMcpResource` |

### System & Utility

| Category | Tools |
|----------|-------|
| System | `AskUserQuestion` · `TodoWrite` · `Skill` · `RemoteTrigger` · `CronCreate` · `CronDelete` · `CronList` |

### Feature-Gated / Experimental

| Tool | Gate |
|------|------|
| `Sleep` | KAIROS |
| `Brief` | — |
| `WebBrowser` | GrowthBook |
| `TerminalCapture` | GrowthBook |
| `Monitor` | GrowthBook |
| `Workflow` | — |
| `CtxInspect` | — |
| `Snip` | — |
| `OverflowTest` | — |
| `VerifyPlanExecution` | — |
| `ListPeers` | UDS Inbox |

---

## 05 — Permission System

### 3-Layer Model

**Layer 1 — Tool Registry Filter**
`filterToolsByDenyRules()` removes denied tools before Claude's context is built. Claude never sees — and cannot call — tools blocked at this layer. Configured via `settings.json` deny list.

**Layer 2 — Per-call Permission Check**
`canUseTool()` is called each time Claude attempts a tool call. Checks the allow/deny rule set against the specific invocation — tool name, arguments, and working directory pattern.

**Layer 3 — Interactive User Prompt**
If no rule matches, execution halts and the user is asked. Choices: allow once · allow always · deny. "Allow always" writes a new rule to settings.

### Permission Modes

| Mode | Behavior |
|------|----------|
| `default` | Prompt for risky tools only |
| `plan` | Requires approval before execution |
| `auto` | AI (YOLO classifier) decides |
| `bypassPermissions` | Skip all checks |
| `dontAsk` | Auto-deny unknown tools |
| `acceptEdits` | Auto-accept file edits |

### Bash AST Safety

The Bash tool includes a full shell AST parser. Flagged patterns are rejected before `canUseTool()` runs regardless of permission rules:

`rm -rf /` · fork bombs · `curl | bash` · sudo escalation · tty injection · history manipulation

### `settings.json` Rule Format

```json
{
  "permissions": {
    "allow": ["Bash(git *)"],
    "deny":  ["Bash(rm *)", "Write"]
  }
}
```

---

## 06 — Context Management

- **Default context:** 200,000 tokens
- **Extended context:** 1M tokens (Opus 4.6 / Sonnet 4.6 via `[1m]` suffix + `context-1m-2025-08-07` beta header)
- **Auto-compact trigger:** ~80% context usage (~187K of 200K tokens)
- **`AUTOCOMPACT_BUFFER_TOKENS`:** 13,000 (circuit-breaker buffer)
- **Circuit breaker:** Max 3 consecutive auto-compact failures before halt
- **Post-compact restore:** Up to 5 files restored (5K tokens each, 25K total)
- **MicroCompact:** Incremental compression of `Bash`, `FileRead`, `Grep` output only
- **Manual compact:** `/compact` command, triggered at 3K token buffer

---

## 07 — Extension Points

| Extension | How |
|-----------|-----|
| MCP Servers | `settings.json` → `mcpServers` block. Supports stdio, SSE, WebSocket transports. |
| Custom Agents | Markdown files in `~/.claude/agents/` with custom system prompts. |
| Skills | Markdown files in `~/.claude/skills/` — reusable slash commands with parameters. |
| Hooks | Shell commands that run before/after tool execution. `hooks: { "postToolUse": { "Write": "eslint $FILE" } }` |
| Plugins | Community plugins via `/plugin install @author/plugin-name`. Can add tools, slash commands, and UI elements. |
| CLAUDE.md | Project-level instruction files. Discovered by walking up the directory tree. Support `@import` for composition. |

### MCP Example `settings.json`

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/me/projects"]
    },
    "remote-api": {
      "url": "https://api.example.com/mcp",
      "transport": "sse"
    }
  }
}
```

### CLAUDE.md Loading Priority

| Priority | Path |
|----------|------|
| Lowest | `/etc/claude-code/CLAUDE.md` |
| — | `~/.claude/CLAUDE.md` |
| — | `./CLAUDE.md` or `./.claude/CLAUDE.md` |
| Highest | `CLAUDE.local.md` |

Supports `@include` directives, frontmatter `paths:` field for glob-based filtering, and circular reference prevention.
