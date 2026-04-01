# 08 — Not So Fun Facts

> Wild internal implementation details discovered in the leaked source.

---

### 🕵️ Undercover Mode Strips All AI Evidence

When Anthropic employees contribute to public repos, a stealth system automatically strips all traces of AI involvement — commit messages, `Co-Authored-By` lines, model names. The prompt literally says **"Do not blow your cover."**

There is explicitly **NO way to permanently disable undercover mode**. If the system can't confirm it's a private repo, stealth stays ON as defense-in-depth.

**Source:** `src/utils/undercover.ts`

---

### 🦫 Capybara Encoded Char-by-Char to Evade Filters

The internal model codename `capybara` is so protected they encode it as `String.fromCharCode(99,97,112,121,98,97,114,97)` to avoid triggering their own leak detector. All species names in the BUDDY system are similarly encoded.

**Source:** `src/buddy/types.ts:14`

---

### 🎲 Auto-Permission System is Named 'YOLO'

The function that decides whether Claude can run tools without asking is literally called `classifyYoloAction()` — with risk levels `LOW` / `MEDIUM` / `HIGH` using Claude to evaluate its own tool use safety.

**Source:** `src/utils/permissions/yoloClassifier.ts`

---

### 📊 Tengu Telemetry Tracks 1000+ Event Types

Every action you take is logged under the `Tengu` event prefix to Anthropic's servers — tool grants, denials, YOLO decisions, session performance, subscription tier, and environment.

**Source:** `src/services/analytics/`

---

### 🖥️ Computer Use Is Codenamed 'Chicago'

Full GUI automation (mouse, clicks, screenshots) is gated behind `tengu_malort_pedway`. Employees bypass via `ALLOW_ANT_COMPUTER_USE_MCP`.

**Source:** `src/utils/computerUse/gates.ts`

---

### 🔮 Next Models Already Referenced in Code

The undercover prompt warns employees never to leak `opus-4-7` and `sonnet-4-8` — plausible next versions that don't publicly exist yet.

**Source:** `src/utils/undercover.ts:49`

---

### 🔓 22 Secret Anthropic Repos Exposed

The undercover allowlist reveals 22 private repository names:

`anthropics/casino` · `anthropics/trellis` · `anthropics/forge-web` · `anthropics/mycro_manifests` · `anthropics/feldspar-testing` · and 17 more.

**Source:** `src/utils/commitAttribution.ts`

---

### 🔊 Voice Mode Has Kill-Switch Named 'Amber Quartz'

Voice mode exists with OAuth auth and an emergency off-switch called `tengu_amber_quartz_disabled`, suggesting it's still in active testing.

**Source:** `src/voice/voiceModeEnabled.ts`

---

### 📏 AI Contributions Tracked to the Character

PR descriptions include the exact percentage of AI-written code using character-level matching (e.g., `93% 3-shotted by claude-opus-4-6`) — stripped entirely in undercover mode.

**Source:** `src/utils/commitAttribution.ts:325`

---

### 🏥 1M Context Disabled for HIPAA Deployments

The 1M token context window (vs 200K default) can be force-disabled with `CLAUDE_CODE_DISABLE_1M_CONTEXT` for healthcare compliance.

**Source:** `src/utils/context.ts`

---

### 🔍 Web Search Costs Exactly $0.01 Per Query

Each web search request is billed at a flat **$0.01** regardless of results returned, tracked separately from token costs.

**Source:** `src/utils/modelCost.ts`

---

### ⚡ Fast Mode Costs 6× More Than Normal

Hardcoded pricing reveals Opus 4.6 fast mode at $30/M input tokens vs $5 normal — same model, 6× markup just for priority inference.

**Source:** `src/utils/modelCost.ts`

---

### 🤖 Plan Mode V2 Spawns 3 Parallel Agents

Max/Team subscribers get **3 parallel exploration agents** in plan mode; free users get 1. Override with `CLAUDE_CODE_PLAN_V2_AGENT_COUNT`.

**Source:** `src/utils/planModeV2.ts`

---

### 🏷️ @MODEL LAUNCH Tags Track Release Checklists

Source code contains `@[MODEL LAUNCH]` comment tags marking exactly which values engineers must update when Anthropic ships new models.

**Source:** `src/utils/attribution.ts:70`

---

### 🔒 ANT-ONLY Beta Header Gates Secret Features

The beta header `cli-internal-2026-02-09` is marked ANT-ONLY — the only way to access internal features is being an Anthropic employee.

**Source:** `src/constants/betas.ts`

---

### 🎭 Anti-Distillation Injects Fake Tools

Anthropic built an anti-distillation system that sends **fake tool definitions** to prevent competitors from training on Claude's outputs. Gated behind `ANTI_DISTILLATION_CC` feature flag and `tengu_anti_distill_fake_tool_injection`.

**Source:** `src/services/api/antiDistillation.ts`

---

### 🔑 Every Request Fingerprinted via Hardcoded Salt

Each API request is tagged with a 3-char hex fingerprint:

```
SHA256(SALT + msg[4] + msg[7] + msg[20] + version)[:3]
```

The salt `59cf53e54c78` is hardcoded and must match the server.

**Source:** `src/utils/fingerprint.ts`

---

### 💀 ABLATION_BASELINE Disables All Safety at Once

Setting `CLAUDE_CODE_ABLATION_BASELINE=1` simultaneously force-enables:
- `CLAUDE_CODE_SIMPLE`
- `DISABLE_THINKING`
- `DISABLE_COMPACT`
- `DISABLE_AUTO_MEMORY`
- `DISABLE_BACKGROUND_TASKS`

A research mode that strips Claude to bare metal.

**Source:** `src/entrypoints/cli.tsx:21`

---

### 🚨 Emergency Opus Kill Switch Disguised as Load Message

A hardcoded `CUSTOM_OFF_SWITCH_MESSAGE` reads:

> *"Opus is experiencing high load, please use /model to switch to Sonnet"*

Despite the friendly wording, it's categorized internally as `capacity_off_switch`.

**Source:** `src/services/api/errors.ts:167`

---

### 🔐 Binary-Level Client Attestation Written in Zig

A `NATIVE_CLIENT_ATTESTATION` feature injects a `cch=c2dd6` placeholder into every API request body. Bun's native HTTP stack (Zig) overwrites it with a computed hash — proving the request came from a real binary.

**Source:** `src/constants/system.ts:64-82`

---

### 🧑‍⚖️ Transcript Classifier: Claude Judges Its Own Tool Safety

In auto-mode, a transcript classifier sends the full conversation to a side-query LLM call that decides whether to auto-approve tool use. Loads different permission templates for Anthropic employees vs external users.

**Source:** `src/utils/permissions/yoloClassifier.ts`

---

### 🔧 API Key Prefix Assembled at Runtime to Evade Own Scanner

The secret scanner constructs the Anthropic API key prefix as `['sk','ant','api'].join('-')` at runtime. Why? The literal string is banned by their own excluded-strings build check.

**Source:** `src/services/teamMemorySync/secretScanner.ts:46`

---

### 📝 Full Prompt Dump Silently Logs Every API Call for Employees

For `USER_TYPE=ant` builds, `createDumpPromptsFetch()` wraps every API call, writing the full request body AND streaming response to `~/.claude/dump-prompts/<session>.jsonl`.

**Source:** `src/services/api/dumpPrompts.ts`

---

### 🛠️ GrowthBook SDK So Broken They Cache Values Themselves

Two comments labeled `WORKAROUND` explain GrowthBook's `evalFeature()` ignores pre-evaluated values from remote eval. Anthropic had to build their own caching layer on top.

**Source:** `src/services/analytics/growthbook.ts:330-383`

---

### 🔗 Internal Short Links and Repo Names Leak in Comments

Source comments reference `go/cc-logging`, `go/taxonomy`, `go/ccshare`, and `anthropics/anthropic#274559` PR numbers — exposing internal tooling URLs and monorepo structure.

**Source:** `src/services/analytics/metadata.ts:94`
