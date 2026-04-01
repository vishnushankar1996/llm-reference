# 01 — Unreleased Features

> 8 features found in the leaked source that have not been publicly released.

---

## 🐾 BUDDY — AI Companion Pet

**Tags:** Easter Egg · Unreleased  
**Release Timeline:** Teaser Apr 1–7 2026 → Live May 2026

Every user gets a unique virtual pet that appears next to their terminal prompt. Your pet's species, rarity, and personality are generated from your account ID — so yours is one-of-a-kind.

> **Note:** All species names are hex-encoded as `String.fromCharCode()` sequences in the source to evade Anthropic's own leak detector. One species name collides with an internal model codename canary in `excluded-strings.txt`.

### Rarity Distribution

| Rarity | Chance |
|--------|--------|
| Common | 60% |
| Uncommon | 25% |
| Rare | 10% |
| Epic | 4% |
| Legendary | 1% |
| Shiny | 1% |

### Species

`duck` · `goose` · `blob` · `cat` · `dragon` · `octopus` · `owl` · `penguin` · `turtle` · `snail` · `ghost` · `axolotl` · `capybara` · `cactus` · `robot` · `rabbit` · `mushroom` · `chonk`

### Stats

| Stat | Value |
|------|-------|
| DEBUGGING | 78 |
| PATIENCE | 62 |
| CHAOS | 91 |
| WISDOM | 55 |
| SNARK | 84 |

### Cosmetics

- **Eyes:** `·` `✦` `×` `◉` `@` `°`
- **Hats:** `crown` · `tophat` · `propeller` · `halo` · `wizard` · `beanie` · `tinyduck`

### Behavior

| Property | Value |
|----------|-------|
| Sprite tick | 500ms |
| Animations | idle fidgets · blinks |
| Speech bubbles | 10s duration |
| Pet interaction | `/buddy pet → ♥` |
| Soul persistence | Generated once, stored forever |

**Source:** `src/buddy/types.ts`

---

## 🧠 KAIROS — Persistent Assistant

**Tags:** Unreleased  
**Feature Gate:** `feature('KAIROS')` + `tengu_kairos`

An always-on mode where Claude remembers everything across sessions. It keeps daily logs of what you talked about and "dreams" overnight — automatically organizing your memories into useful notes while you sleep.

### Configuration

| Property | Value |
|----------|-------|
| Daily Logs | `~/.claude/.../logs/YYYY/MM/DD.md` |
| Log mode | append-only |
| Dream bash | Read-only |
| Blocking budget | 15s max — auto-backgrounds |
| Brief output | `SendUserMessage` |
| Status modes | `normal` · `proactive` |
| Proactive trigger | Periodic `<tick>` prompts |
| Proactive action | Acts or calls Sleep |

### Dream Phases

1. Orient
2. Gather
3. Consolidate
4. Prune

### Exclusive Tools

`SendUserFile` · `PushNotification` · `SubscribePR` · `SleepTool`

---

## 📋 ULTRAPLAN — 30-Min Remote Planning

**Tags:** Unreleased

For complex tasks, Claude spins up a separate cloud instance that explores and plans for up to 30 minutes. You review and approve the plan in your browser before it runs.

| Property | Value |
|----------|-------|
| Model | Opus 4.6 via `tengu_ultraplan_model` |
| Poll interval | 3s |
| Flow | Poll → ExitPlanMode → approve/reject → loop or execute |
| Teleport | "Teleport to terminal" archives remote, runs locally |

---

## 🤝 Coordinator Mode — Multi-Agent

**Tags:** ENV flag available

Claude becomes a manager. It breaks your task into pieces, assigns each to a separate worker agent running in parallel, then combines their results.

| Property | Value |
|----------|-------|
| Activate | `CLAUDE_CODE_COORDINATOR_MODE=1` |
| Protocol | `<task-notification>` XML |
| Isolation | Scratch dirs via `tengu_scratch` |
| Continue | via `SendMessage` |

### Notification Fields

`status` · `summary` · `tokens` · `duration`

---

## 📬 UDS Inbox — Cross-Session IPC

**Tags:** Unreleased

If you have multiple Claude sessions running on your machine, they can send messages to each other — like a team chat between your AI agents.

| Property | Value |
|----------|-------|
| Teammate | `to: "researcher"` |
| Local socket | `to: "uds:/.../sock"` |
| Remote | `to: "bridge:..."` |
| Discovery | `ListPeersTool` reads `~/.claude/sessions/` |

---

## 🌉 Bridge — Remote Control

**Tags:** Released (via claude.ai web interface)

Run Claude on your local machine but control it from your phone or from claude.ai in the browser. Permissions, model changes, and tool approvals all sync in real time.

| Property | Value |
|----------|-------|
| Command | `claude remote-control` |
| Init API | `POST /v1/environments/bridge` |
| Transport | poll → WebSocket |

### Control Messages

`initialize` · `set_model` · `can_use_tool`

---

## 👻 Daemon Mode — Session Supervisor

**Tags:** Unreleased

Run Claude sessions in the background like system services. List them, check their logs, reattach to them, or kill them — like `docker ps` for your AI agents.

| Property | Value |
|----------|-------|
| Background | `claude --bg <prompt>` in tmux |
| On exit | detach (session persists) |

### Commands

`daemon` · `ps` · `logs` · `attach` · `kill`

---

## 💤 Auto-Dream — Memory Consolidation

**Tags:** Unreleased

Between sessions, Claude reviews what it learned and organizes scattered notes into clean, structured memory files — like a student reviewing flashcards overnight.

| Property | Value |
|----------|-------|
| Trigger | ≥24h + ≥5 sessions since last dream |
| Output limit | <25KB |

### Consolidation Phases

1. Orient
2. Gather
3. Consolidate
4. Prune
