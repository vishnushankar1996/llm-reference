# 10 — Source Code Audit

> 31-section technical deep-dive across 6 categories: models, architecture, intelligence, security, extensibility, and infrastructure. All findings backed by exact source file references.

---

## 01 — Models & Pricing

### Complete Model Registry

Every model ID, label, and provider string hardcoded in the binary. Opus, Sonnet, and Haiku families across first-party, Bedrock, Vertex, and Foundry providers.

- Opus family: 4.6, 4.5 (20251101), 4.1 (20250805), 4.0 (20250514)
- Sonnet family: 4.6, 4.5 (20250929), 4.0, 3.7, 3.5
- Haiku family: 4.5 (20251001), 3.5 (20241022)
- Model strings defined per provider: `firstParty`, `bedrock`, `vertex`, `foundry`
- Model aliases: `opus`, `sonnet`, `haiku`, `best` (Opus 4.6), `opusplan` (Opus in plan mode else Sonnet)
- Fallback model support via `--fallback-model` flag for overloaded primaries

**Source:** `src/utils/model/configs.ts:9-99`

---

### Fast Mode Internals

Fast mode is Opus 4.6 only, costs 6× more, and is enabled by default for paying users. Same weights, same architecture — just priority inference.

- Supported model: Opus 4.6 only, beta header `fast-mode-2026-02-01`
- Enabled by default — disable with `CLAUDE_CODE_DISABLE_FAST_MODE=1`
- 1P only: not available on Bedrock, Vertex, or Foundry
- Requires extra-usage billing capability; free accounts excluded
- Tracks rate limit cooldown with reset timestamps
- Network check bypass: `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS`
- Pricing: $30/$150 per MTok (input/output) vs $5/$25 normal = **6× markup**

**Source:** `src/utils/fastMode.ts:38-147`

---

### Context Window & Token Architecture

| Property | Value |
|----------|-------|
| Default context | 200,000 tokens |
| Extended context | 1M (via `[1m]` model suffix) |
| Beta header for 1M | `context-1m-2025-08-07` |
| HIPAA disable flag | `CLAUDE_CODE_DISABLE_1M_CONTEXT` |
| Opus 4.6 output (default/max) | 64K / 128K |
| Sonnet 4.6 output (default/max) | 32K / 128K |
| Other models (default/max) | 32K / 64K |

**Source:** `src/utils/context.ts:8-25, 71, 86, 89`

---

### Model Selection Priority (5-Layer Cascade)

1. `/model` session override
2. `--model` CLI flag
3. `ANTHROPIC_MODEL` env var
4. `settings.json` file value
5. Built-in default

- Max/Team subscribers default to Opus 4.6; standard users get Sonnet 4.6
- Anthropic employees default to Opus 4.6 `[1m]`
- `ANTHROPIC_SMALL_FAST_MODEL` for internal lightweight queries
- `--fallback-model` for automatic fallback on overloaded primaries

**Source:** `src/utils/model/model.ts:61-98`

---

### Internal Codename Map

| Codename | Meaning |
|----------|---------|
| `capybara` | Active internal model — encoded as `charCodes` to evade build scanner |
| `fennec` | Retired Opus codename — migrated via `migrateFennecToOpus.ts` |
| `turtle carbon` | UltraThink feature gate codename |
| `pewter ledger` | Plan file structure A/B test |
| `birch mist` | First-message optimization experiment |

**Source:** `src/utils/model/antModels.ts:4-42`

---

## 02 — Architecture

### Tool Interface

Every tool implements a 793-line interface with permissions, concurrency safety, schema validation, deferred loading, and search hints.

- Interface methods: `call()`, `description()`, `prompt()`, `inputSchema`, `outputSchema` (Zod)
- Permission gating via `checkPermissions()` per tool
- `isConcurrencySafe()` defaults to false
- `isReadOnly()` and `isDestructive()` both default to false
- `shouldDefer` / `alwaysLoad` controls lazy loading
- `searchHint`: 3–10 word capability phrase for ToolSearch matching

**Source:** `src/Tool.ts` (793 lines)

---

### System Prompt Architecture (6-Layer Construction)

Priority order: Override → Coordinator → Agent → Custom → Default → Append

- `systemPromptSection()` creates memoized sections cached until `/clear` or `/compact`
- `DANGEROUS_uncachedSystemPromptSection()` for volatile values that break prompt cache
- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` separates cross-org cacheable from per-session content
- Override via `--system-prompt` flag or loop mode complete replacement

**Source:** `src/utils/systemPrompt.ts:41-123`

---

### Ink Terminal Rendering Engine

A full React reconciler for terminal UI with Yoga flexbox, double buffering, ANSI optimization pools, and export to PNG/SVG.

- React Reconciler for component-based terminal UI
- Yoga Layout Engine (native TS binding) for flexbox in the terminal
- Double buffering with diff computation in `render-to-screen.ts`
- ANSI optimization: `StylePool`, `CharPool`, `HyperlinkPool` for string deduplication
- Terminal features: Kitty keyboard protocol, mouse tracking, iTerm2 progress, BIDI text, hit testing, selection, search highlight
- Export: `ansiToPng.ts` (214K), `ansiToSvg.ts` fallback

**Source:** `src/ink/ink.tsx`

---

## 03 — Intelligence

### UltraThink Enhanced Reasoning

Three thinking modes with model-specific support, trigger word detection, and a 7-color rainbow shimmer animation.

| Mode | Description |
|------|-------------|
| `adaptive` | Model decides how much to think |
| `enabled` | Fixed budget |
| `disabled` | No thinking |

- Opus 4.6 and Sonnet 4.6 support both basic and adaptive thinking
- `hasUltrathinkKeyword()` detects trigger words in user input
- Visual: 7-color rainbow shimmer (red, orange, yellow, green, blue, indigo, violet)
- Dual-gated: compile-time `feature('ULTRATHINK')` + runtime `tengu_turtle_carbon`
- 3P (Bedrock/Vertex) limited to basic thinking for Opus 4+ / Sonnet 4+ only

**Source:** `src/utils/thinking.ts:10-162`

---

### AutoCompact & Context Management

| Property | Value |
|----------|-------|
| `AUTOCOMPACT_BUFFER_TOKENS` | 13,000 |
| Trigger point | ~187K of 200K tokens |
| Circuit breaker | 3 consecutive failures max |
| MicroCompact tools | Bash, FileRead, Grep output only |
| Post-compact restore | Up to 5 files (5K tokens each, 25K total) |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | 20,000 (early warnings) |
| `MANUAL_COMPACT_BUFFER_TOKENS` | 3,000 (blocking limit) |

**Source:** `src/services/compact/autoCompact.ts:28-91`

---

### Prompt Cache Optimization

Granular two-phase cache break detection — a significant competitive differentiator.

- Pre-call: `recordPromptState()` captures system prompt, tools, model, betas, effort, cache scope/TTL
- Post-call: `checkResponseForCacheBreak()` compares `cache_read` tokens
- Granular detection: system prompt char delta, per-tool schema hash, scope/TTL flips, effort value, extra body params, beta header adds/removals, auto-mode toggles
- `MIN_CACHE_MISS_TOKENS = 2K` threshold to avoid false positives
- Per-agent tracking with `MAX_TRACKED_SOURCES = 10` cap
- Debug: writes unified diffs to temp dir for Ant debugging

**Source:** `src/services/api/promptCacheBreakDetection.ts:19-99`

---

### Plan Mode V2

5-phase interview workflow with parallel exploration agents and plan-size A/B testing.

| Phase | Description |
|-------|-------------|
| 1 | Interview |
| 2 | Implementation planning |
| 3 | Execution |
| 4 | Verification |
| 5 | Review |

- Exploration agents: **3 parallel** for Max/Enterprise, **1** for default users
- Override via `CLAUDE_CODE_PLAN_V2_AGENT_COUNT`
- `Pewter Ledger` experiment (`tengu_pewter_ledger`): plan size variants — trim, cut, cap
- Ants always-on; external users gated via `tengu_plan_mode_interview_phase`

**Source:** `src/utils/planModeV2.ts:5-60`

---

## 04 — Security

### Permission System (6 Modes, 8 Rule Sources)

**Permission Modes:**

| Mode | Behavior |
|------|----------|
| `default` | Interactive prompts |
| `plan` | Explicit approval required |
| `bypassPermissions` | Full bypass |
| `dontAsk` | Auto-deny |
| `acceptEdits` | Auto-accept file edits |
| `auto` | ML classifier (YOLO) |

**Rule Sources (layered precedence):**
`userSettings` · `projectSettings` · `localSettings` · `flagSettings` · `policySettings` · `cliArg` · `command` · `session`

**Bash security:** Two-stage classifier (fast + thinking), risk levels `LOW` / `MEDIUM` / `HIGH`. Sleep blocking: `sleep N` where N ≥ 2s is blocked.

**Source:** `src/types/permissions.ts:16-38`

---

### Upstream Proxy Security (CCR Environments)

Security-hardened for containerized cloud runner environments:

1. Reads session token from `/run/ccr/session_token`
2. Sets `prctl(PR_SET_DUMPABLE, 0)` to block ptrace attacks from same-UID processes
3. Downloads CCR CA certificate, concatenates with system bundle
4. Starts local CONNECT-to-WebSocket relay injecting auth into proxied requests
5. Unlinks token file before agent loop — token exists only in heap memory after

`NO_PROXY` exclusions: Anthropic, GitHub, package registries, IMDS

**Source:** `src/upstreamproxy/upstreamproxy.ts:7-79`

---

### Prompt Injection Defenses (6 Layers)

1. System prompt instructs model to flag suspected injection attempts
2. Unicode smuggling: `partiallySanitizeUnicode()` strips hidden chars in deep links
3. Subprocess env protection prevents secret exfiltration via untrusted content
4. Tool result budgeting (`toolResultStorage.ts`) prevents overflow attacks
5. Trusted vs untrusted separation: hooks = trusted, tool results = potentially untrusted
6. Deep link validation: ASCII control chars rejected, path ≤ 4096 chars

**Source:** `src/constants/prompts.ts`, `src/utils/deepLink/parseDeepLink.ts`

---

## 05 — Extensibility

### MCP Integration

- **6 transport types:** stdio, SSE, HTTP, WebSocket, SDK, CloudAI proxy
- **7 server scopes:** local, user, project, dynamic, enterprise, claudeai, managed
- **Auth:** OAuth with callback ports, XAA (Cross-App Access), token refresh
- **Tool naming:** `mcp__<server>__<tool>` (e.g., `mcp__claude-in-chrome__tabs_context_mcp`)
- **Connection states:** connected, failed, needs-auth, pending, disabled
- **Tool priority:** Built-ins win on conflict, then MCP tools, sorted for prompt cache stability

**Source:** `src/services/mcp/` (24 files)

---

### Skills System

| Type | Description |
|------|-------------|
| Bundled | ~19 compiled-in skills (batch, claudeApi, debug, keybindings, loop, remember, simplify, skillify, etc.) |
| Disk-based | Loaded from `.claude/skills/` directories |
| MCP-based | Skills from MCP servers |

- Skill definition includes: name, description, aliases, `whenToUse`, `argumentHint`, `allowedTools`, model override
- Execution context: `inline` (same context) or `fork` (separate)
- Hooks: pre/post hooks per skill, embedded files auto-extracted

**Source:** `src/skills/bundledSkills.ts:43-115`

---

### Hooks System

**20 hook events:**

`Setup` · `SessionStart` / `SessionEnd` · `PreToolUse` · `PostToolUse` · `PostToolUseFailure` · `StopHook` · `PreCompact` · `PostCompact` · `SubagentStart` / `SubagentStop` · `TeammateIdle` · `TaskCreated` / `TaskCompleted` · `ConfigChange` · `CwdChanged` · `FileChanged` · `UserPromptSubmit` · `PermissionRequest` · `PermissionDenied`

- Tool hook timeout: 10 minutes; `SessionEnd` timeout: 1.5s (overridable)
- ALL hooks require workspace trust dialog; SDK mode has implicit trust
- Exit code 2 = blocking error

**Source:** `src/utils/hooks.ts:286-291`

---

## 06 — Infrastructure

### Multi-Agent Swarm System

| Backend | Description |
|---------|-------------|
| `InProcessBackend` | Same Node.js process via `AsyncLocalStorage` — zero fork overhead |
| `TmuxBackend` | Separate tmux panes/windows for visual separation |
| `ITermBackend` | iTerm2 split panes |

- Teams: `.claude/teams/<name>.json` with lead agent, member list, per-member model config
- Identity: agents addressed as `agentName@teamName`
- Tool restrictions: agents cannot use `TaskOutput`, `ExitPlanMode`, `AskUserQuestion`, `Workflow`

**Source:** `src/utils/swarm/`, `src/tasks/InProcessTeammateTask/`

---

### Memory System

| Type | Default Privacy |
|------|----------------|
| user | Always private |
| feedback | Default private |
| project | Bias toward team sharing |
| reference | Usually team |

- Storage: YAML frontmatter (name, description, type) + Markdown content
- Team memory: feature-gated behind `TEAMMEM`, shared across project team members
- Auto-memory: `~/.claude/MEMORY.md` and project-scoped `MEMORY.md`
- Truncation by line and byte caps to prevent bloat

**Source:** `src/memdir/memoryTypes.ts:14-21`

---

### Migration System

11 active migrations handling model renames, config moves, and consent tracking.

| Migration | Description |
|-----------|-------------|
| `migrateFennecToOpus` | Remap retired Fennec codename to Opus |
| `migrateLegacyOpusToCurrent` | Update old Opus model IDs |
| `migrateOpusToOpus1m` | Enable 1M context for Opus users |
| `migrateSonnet45ToSonnet46` | Sonnet version bump |
| `migrateAutoUpdatesToSettings` | Auto-update config migration |
| `migrateBypassPermissionsAcceptedToSettings` | Consent tracking migration |

Each migration logs `tengu_migrate_*` events with metadata.

**Source:** `src/migrations/`

---

### Cost Tracking & Billing

Tracked per session in `.claude/config.json`, restored on session resume.

- **Token tracking:** input, output, cache read/write per model
- **Web search:** count tracked separately
- **USD cost:** via `calculateUSDCost()` with per-model pricing lookup
- **Lines of code:** added/removed tracked alongside tokens
- **Duration:** API duration vs wall clock for latency analysis
- Display: breakdown by model; only shown if `hasConsoleBillingAccess()`

**Source:** `src/cost-tracker.ts:50-278`

---

### Vim Mode

Full state machine implementation:

- Two modes: INSERT and NORMAL with stateful command parsing
- Operators: delete (`d`), change (`c`), yank (`y`), indent (`>` / `<`)
- Motions: `h` / `j` / `k` / `l`, `w` / `b` / `e`, `0` / `^` / `$`
- 11 text objects: `w`, `W`, `"`, `'`, `(`, `)`, `{`, `}`, `[`, `]`, `<`, `>`
- Find variants: `f` / `F` / `t` / `T` with repeat
- Dot-repeat (`.`) with full recorded change types
- Unnamed register with linewise flag
- `MAX_VIM_COUNT = 10,000`

**Source:** `src/vim/types.ts`

---

### Bridge & CCR

`bridgeMain.ts` (115K lines) orchestrates remote session execution:

- Polls Anthropic servers for work, spawns local Claude sessions
- Heartbeat and capacity management with backoff retry logic
- OAuth tokens via Claude AI login; **JWT refresh every 3h55m** (tokens last ~4hrs)
- `createTokenRefreshScheduler()` for automatic refresh
- Trusted device tokens stored separately from session tokens

**Source:** `src/bridge/bridgeMain.ts:1-79`, `src/bridge/jwtUtils.ts:72-256`

---

### Worktree Isolation

- Creates worktrees via `git worktree add`
- Symlink optimization: links `node_modules` from main repo to avoid disk duplication
- Sparse checkout via `settings.worktree.sparsePaths`
- Path traversal protection: alphanumeric/dots/dashes/underscores, ≤ 64 chars
- Session tracking: persists `WorktreeSession` metadata with tmux name, branch, creation time
- Auto-cleanup: `executeWorktreeRemoveHook()` on session end

**Source:** `src/utils/worktree.ts:66+`
