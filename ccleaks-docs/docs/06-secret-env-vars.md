# 06 — Secret Environment Variables

> 20+ undocumented environment variables found in the leaked source. Grouped by category.

---

## 🔍 Debug & Profiling

| Variable | Description |
|----------|-------------|
| `CLAUDE_CODE_PERFETTO_TRACE` | Output Chrome trace via Perfetto format |
| `CLAUDE_CODE_PROFILE_STARTUP` | Enable startup timing profiler |
| `CLAUDE_CODE_FRAME_TIMING_LOG` | Log frame timing output |
| `CLAUDE_CODE_VCR_RECORD` | Record HTTP interactions (VCR-style for testing) |
| `CLAUDE_CODE_DEBUG_REPAINTS` | Visualize terminal UI repaints |

---

## ⚙️ Runtime Overrides

| Variable | Description |
|----------|-------------|
| `CLAUDE_CODE_OVERRIDE_DATE` | Inject a fake date into the runtime |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | Override the context window size |
| `MAX_THINKING_TOKENS` | Override the thinking token budget |
| `CLAUDE_CODE_EXTRA_BODY` | Inject extra parameters into API request body |
| `AUTOCOMPACT_PCT_OVERRIDE` | Override auto-compact trigger threshold |
| `IDLE_THRESHOLD_MINUTES` | Idle threshold before session considered inactive (default: 75 min) |
| `CLAUDE_CODE_PLAN_V2_AGENT_COUNT` | Override number of parallel plan exploration agents (Max/Team default: 3, free: 1) |
| `CLAUDE_CODE_DISABLE_FAST_MODE` | Disable fast mode (Opus 4.6 priority inference) |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | Force-disable 1M token context window (e.g. for HIPAA compliance) |
| `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` | Skip network error checks for fast mode |
| `ANTHROPIC_MODEL` | Override model selection |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Override default Opus model string |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Override default Sonnet model string |
| `ANTHROPIC_SMALL_FAST_MODEL` | Model used for internal lightweight queries |

---

## ☠️ Safety Bypass — DANGEROUS

| Variable | Description |
|----------|-------------|
| `DISABLE_COMMAND_INJECTION_CHECK` | Skip shell injection guard — **DANGEROUS** |
| `CLAUDE_CODE_ABLATION_BASELINE` | Disable ALL safety features simultaneously (research mode) |
| `DISABLE_INTERLEAVED_THINKING` | Disable interleaved thinking |

> ⚠️ `CLAUDE_CODE_ABLATION_BASELINE=1` force-enables: `CLAUDE_CODE_SIMPLE`, `DISABLE_THINKING`, `DISABLE_COMPACT`, `DISABLE_AUTO_MEMORY`, `DISABLE_BACKGROUND_TASKS`

---

## 🔐 Anthropic Internal Only

| Variable | Description |
|----------|-------------|
| `USER_TYPE=ant` | Unlock all internal Anthropic features |
| `CLAUDE_INTERNAL_FC_OVERRIDES` | Override feature flags at runtime |
| `CLAUDE_MORERIGHT` | Enable "more right" terminal layout |
| `CLAUDE_CODE_UNDERCOVER` | Enable undercover mode (strips AI evidence from commits) |
| `CLAUBBIT` | Internal testing flag |
| `ALLOW_ANT_COMPUTER_USE_MCP` | Bypass Computer Use (Chicago) GrowthBook gate for Anthropic employees |

---

## Notes

- `USER_TYPE=ant` is the master key. It also causes `createDumpPromptsFetch()` to wrap every API call, writing the full request body and streaming response to `~/.claude/dump-prompts/<session>.jsonl`.
- The Anthropic API key prefix `sk-ant-api` is assembled at runtime as `['sk','ant','api'].join('-')` — because the literal string is banned by their own build-time excluded-strings checker.
