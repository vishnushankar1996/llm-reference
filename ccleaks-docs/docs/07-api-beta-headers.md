# 07 — API Beta Headers

> Values for the `anthropic-beta` header found hardcoded in the Claude Code source.

---

## Beta Header Values

| Feature | Header Value |
|---------|-------------|
| Interleaved Thinking | `2025-05-14` |
| 1M Context Window | `2025-08-07` |
| Structured Outputs | `2025-12-15` |
| Advanced Tool Use | `2025-11-20` |
| Tool Search | `2025-10-19` |
| Effort Levels | `2025-11-24` |
| Task Budgets | `2026-03-13` |
| Fast Mode | `2026-02-01` |
| Prompt Cache Scoping | `2026-01-05` |
| CLI Internal (ant only) | `2026-02-09` |

> The `cli-internal-2026-02-09` header is marked **ANT-ONLY** — the only way to access Anthropic-internal features is being an Anthropic employee with `USER_TYPE=ant`.

---

## Hardcoded SDK API Keys

These keys are baked into the binary and used for specific Anthropic internal environments. They are **not user credentials** and cannot be used to make API calls as a regular user.

| Environment | Key Prefix |
|-------------|------------|
| Ant prod | `sdk-xRVcrliHIlrg4og4` |
| Ant dev | `sdk-yZQvlplybuXjYh6L` |
| External | `sdk-zAZezfDKGoZuXXKe` |

Each key maps to a different API environment used during internal development and testing.

---

## Fast Mode Pricing

Fast Mode is Opus 4.6 only and uses the `fast-mode-2026-02-01` beta header. It costs **6× more** than standard inference — same model weights, same architecture, just priority queue.

| Mode | Input (per MTok) | Output (per MTok) |
|------|-----------------|------------------|
| Normal | $5 | $25 |
| Fast | $30 | $150 |

**Source:** `src/utils/fastMode.ts`, `src/utils/modelCost.ts`
