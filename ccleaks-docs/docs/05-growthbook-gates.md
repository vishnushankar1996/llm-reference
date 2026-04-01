# 05 — GrowthBook Feature Gates

> Gradual rollout gates in the `tengu_*` namespace. These control which users see experimental features without requiring a new binary release.

---

| Gate | Description |
|------|-------------|
| `tengu_malort_pedway` | Computer Use (Chicago) — mouse, clicks, screenshots |
| `tengu_onyx_plover` | Auto-Dream memory consolidation |
| `tengu_kairos` | KAIROS persistent assistant mode |
| `tengu_ultraplan_model` | Planning model override for ULTRAPLAN (Opus 4.6) |
| `tengu_cobalt_raccoon` | Auto-compact context management |
| `tengu_portal_quail` | Memory extraction |
| `tengu_harbor` | MCP server allowlist |
| `tengu_scratch` | Worker scratch directories (used in Coordinator Mode) |
| `tengu_herring_clock` | Team memory sharing |
| `tengu_chomp_inflection` | Prompt suggestion / autocomplete |

---

## Additional `tengu_*` Gates Referenced in Source

| Gate | Description |
|------|-------------|
| `tengu_amber_quartz_disabled` | Emergency kill-switch for Voice Mode |
| `tengu_turtle_carbon` | UltraThink (enhanced reasoning) feature gate |
| `tengu_pewter_ledger` | Plan file size A/B test (trim / cut / cap variants) |
| `tengu_birch_mist` | First-message optimization experiment |
| `tengu_plan_mode_interview_phase` | Plan Mode V2 interview phase (Ants always-on) |
| `tengu_ant_model_override` | Anthropic employee model override with custom context window |
| `tengu_anti_distill_fake_tool_injection` | Anti-distillation fake tool injection |

---

## How GrowthBook Works in Claude Code

GrowthBook is fetched asynchronously at startup and controls gradual rollouts without binary deploys. However, the source contains two comments labeled **`WORKAROUND`** explaining that GrowthBook's `evalFeature()` ignores pre-evaluated values from remote eval — so Anthropic built their own caching layer on top.

Feature flags are evaluated at boot and cached for the session. Internal employees (`USER_TYPE=ant`) can override flags via `CLAUDE_INTERNAL_FC_OVERRIDES`.
