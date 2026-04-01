# llm-reference

> A unified reference repository for Claude Code internals, implementation ports, and multi-agent frameworks.
> Maintained by [@vishnushankar1996](https://github.com/vishnushankar1996)

---

## 📦 What's in this repo?

| Folder | Source | Description |
|--------|--------|-------------|
| [`ccleaks-docs/`](./ccleaks-docs/) | Original research | Full markdown reference of Claude Code's leaked source — 8 unreleased features, 26 hidden commands, 32 build flags, 120+ env vars, architecture deep-dive, and source audit |
| [`claw-code/`](./claw-code/) | [instructkr/claw-code](https://github.com/instructkr/claw-code) | Python port of Claude Code's harness layer (tool execution, permissions, bash safety) — fastest repo in history to 50K stars |
| [`open-multi-agent/`](./open-multi-agent/) | [JackChen-me/open-multi-agent](https://github.com/JackChen-me/open-multi-agent) | TypeScript multi-agent orchestration framework — model-agnostic, task dependencies, inter-agent messaging, parallel execution |

---

## 🗺️ How these connect

```
Claude Code (leaked source)
        │
        ├── ccleaks-docs/          ← What's INSIDE Claude Code
        │     ├── Unreleased features (BUDDY, KAIROS, ULTRAPLAN...)
        │     ├── Hidden commands & flags
        │     ├── Architecture (boot sequence, query loop, tool system)
        │     └── Full source audit (models, security, infra...)
        │
        ├── claw-code/             ← REIMPLEMENTATION of Claude Code
        │     ├── Python port of the harness/tool execution layer
        │     ├── Rust port (in progress on dev/rust branch)
        │     └── Safety checks, permission system, bash AST analysis
        │
        └── open-multi-agent/      ← WHAT YOU CAN BUILD WITH IT
              ├── Multi-agent team orchestration
              ├── Task dependency graph (topological scheduling)
              ├── Inter-agent MessageBus + SharedMemory
              └── Works with Claude, GPT, or custom LLM adapters
```

---

## 📚 ccleaks-docs — Quick Navigation

| Doc | Contents |
|-----|----------|
| [01-unreleased-features](./ccleaks-docs/docs/01-unreleased-features.md) | BUDDY pet, KAIROS persistent assistant, ULTRAPLAN, Coordinator Mode, UDS Inbox, Bridge, Daemon Mode, Auto-Dream |
| [02-hidden-slash-commands](./ccleaks-docs/docs/02-hidden-slash-commands.md) | 26 slash commands not in `--help` |
| [03-secret-cli-flags](./ccleaks-docs/docs/03-secret-cli-flags.md) | Undocumented launch flags (`--bare`, `--bg`, `--worktree`, etc.) |
| [04-build-flags](./ccleaks-docs/docs/04-build-flags.md) | 32 compile-time feature flags |
| [05-growthbook-gates](./ccleaks-docs/docs/05-growthbook-gates.md) | `tengu_*` gradual rollout gates |
| [06-secret-env-vars](./ccleaks-docs/docs/06-secret-env-vars.md) | Debug, runtime, safety bypass, and Anthropic-internal env vars |
| [07-api-beta-headers](./ccleaks-docs/docs/07-api-beta-headers.md) | `anthropic-beta` header values, SDK keys, fast mode pricing |
| [08-not-so-fun-facts](./ccleaks-docs/docs/08-not-so-fun-facts.md) | YOLO classifier, undercover mode, capybara encoding, and more |
| [09-architecture](./ccleaks-docs/docs/09-architecture.md) | Folder structure, boot sequence, query loop, tool system, permission layers |
| [10-source-audit](./ccleaks-docs/docs/10-source-audit.md) | Deep audit: models, pricing, intelligence, security, extensibility, infra |

---

## 🚀 claw-code — Quick Start

```bash
cd claw-code/
pip install -r requirements.txt   # Python implementation
# or: see rust/ for the Rust port
python main.py
```

Original repo: https://github.com/instructkr/claw-code

---

## 🤖 open-multi-agent — Quick Start

```bash
cd open-multi-agent/
npm install
export ANTHROPIC_API_KEY=your-key
```

```typescript
import { OpenMultiAgent } from 'open-multi-agent'

const orchestrator = new OpenMultiAgent({ defaultModel: 'claude-sonnet-4-6' })

const result = await orchestrator.runAgent(
  { name: 'coder', model: 'claude-sonnet-4-6', tools: ['bash', 'file_write'] },
  'Write a TypeScript function that reverses a string and run it.'
)
```

Original repo: https://github.com/JackChen-me/open-multi-agent

---

## 🔮 Planned Implementations

> Features from `ccleaks-docs` to implement using these frameworks:

- [ ] **BUDDY** — Terminal companion pet using `open-multi-agent` as the personality engine
- [ ] **KAIROS** — Persistent session memory with dream consolidation
- [ ] **ULTRAPLAN** — 30-min remote planning using multi-agent parallel exploration
- [ ] **Coordinator Mode** — Multi-agent orchestration via `open-multi-agent` task graph
- [ ] **Auto-Dream** — Overnight memory consolidation scheduled via cron

---

## ⚠️ Disclaimer

This repository is for educational and research purposes only. The `ccleaks-docs/` content is based on analysis of publicly available sourcemap data. Not affiliated with or endorsed by Anthropic.

**Sources:**
- Claude Code leak analysis: [ccleaks.com](https://www.ccleaks.com) — curated by [Abhishek Tiwari](https://x.com/baanditeagle)
- claw-code: [instructkr](https://github.com/instructkr)
- open-multi-agent: [JackChen-me](https://github.com/JackChen-me)
