# ccleaks — Claude Code Leaked Features

> Your complete guide to Claude Code's leaked TypeScript source.

Claude Code's full TypeScript source was leaked via a `cli.js.map` sourcemap file shipped in the npm registry. Analysis of all **1,884 files** revealed:

| Category | Count |
|----------|-------|
| Unreleased Features | 8 |
| Hidden Slash Commands | 26 |
| Secret CLI Flags | 10+ |
| Build-Time Feature Flags | 32 |
| GrowthBook Feature Gates | 10+ |
| Secret Environment Variables | 20+ |
| API Beta Headers | 10 |

> ⚠️ **Disclaimer:** Unofficial community resource. AI-generated analysis — may contain errors. Not affiliated with or endorsed by Anthropic. For educational and research purposes only.

---

## 📁 Document Index

| File | Description |
|------|-------------|
| [01-unreleased-features.md](docs/01-unreleased-features.md) | BUDDY, KAIROS, ULTRAPLAN, Coordinator Mode, UDS Inbox, Bridge, Daemon Mode, Auto-Dream |
| [02-hidden-slash-commands.md](docs/02-hidden-slash-commands.md) | 26 slash commands not listed in `--help` |
| [03-secret-cli-flags.md](docs/03-secret-cli-flags.md) | Undocumented launch flags |
| [04-build-flags.md](docs/04-build-flags.md) | 32 compile-time feature flags |
| [05-growthbook-gates.md](docs/05-growthbook-gates.md) | `tengu_*` gradual rollout gates |
| [06-secret-env-vars.md](docs/06-secret-env-vars.md) | Debug, runtime, safety bypass, and internal env vars |
| [07-api-beta-headers.md](docs/07-api-beta-headers.md) | `anthropic-beta` header values and hardcoded SDK keys |
| [08-not-so-fun-facts.md](docs/08-not-so-fun-facts.md) | Wild internal implementation details |
| [09-architecture.md](docs/09-architecture.md) | Folder structure, boot sequence, query loop, tool system |
| [10-source-audit.md](docs/10-source-audit.md) | Deep-dive audit: models, intelligence, security, extensibility, infrastructure |

---

**Source:** [`@anthropic-ai/claude-code`](https://www.npmjs.com/package/@anthropic-ai/claude-code)  
**Analysis date:** 2026-03-31  
**Original site:** [ccleaks.com](https://www.ccleaks.com)  
**Curated by:** [Abhishek Tiwari](https://x.com/baanditeagle)
