# Load gate and idle TTL (2026-10-10)

## What happened
A Stop hook of another tool ran `gb -p` with no pinned model. GreenBoost served its default 35B model on demand and left it resident (7.8 GB VRAM, GPU 0 to 1%), blocking GPU jobs. Two rules follow.

1. **GreenBoost never loads a model by itself.** `gb_synapse.serve()` and `serve_gguf()` are the only loaders. They raise `LoadRefused` unless called with `explicit=True` and a named `trigger` (`prompt`, `serve_cmd`, `mcp_serve`, `a2a_serve_and_repoint`, `rotator_job`, `resume`, `bench`, `gb_api_serve_gguf`). Status, ps, doctor, recommend, logs, stop, tool listings, health and the proxy never pass it. The shim probe (which loads the smallest local GGUF) runs only inside a gated serve or from its own CLI. There is no default model. A refusal is logged as a dataflux `synapse_serve` event with status `load_refused`.
2. **A model served on demand unloads itself when idle.** The proxy (`gb_synapse_api.py`) tracks in-flight requests and the last inference request (health, tags, ps and version do not count). After `GB_SYNAPSE_IDLE_TTL_S` seconds (default 300) with nothing in flight it logs `synapse_serve` status `idle_unload` and runs the normal `gb_synapse.stop(<this model>)` in a detached process. It touches no other process. `GB_SYNAPSE_IDLE_TTL_S=0`, `synapse serve <model> --idle-ttl-s N` or `--keep` pin or tune it. The older engine-level `GB_SYNAPSE_SLEEP_IDLE_SECONDS` (llama.cpp sleep, off by default) is unchanged. `/health` now also reports `inflight`, `requests`, `idle_s`, `idle_ttl_s`.

## Audit: every path that can start an engine
| Path | Trigger | Prompt or explicit request needed |
|---|---|---|
| `gb -p "x"` / `gb "x"` (`__main__` auto-start, `cmd_llamaserve`) | the prompt | yes (trigger `prompt`); no prompt = no auto-start (was: any launch with a configured model) |
| `gb serve` / `/llamaserve [start|model]` | explicit serve | yes (`serve_cmd`) |
| `greenboost synapse serve <model>` | explicit | yes (`serve_cmd`, `--keep`, `--idle-ttl-s`) |
| MCP `synapse_serve`, `serve_and_repoint` (gated by confirm) | explicit named model | yes (`mcp_serve`) |
| MCP `cli_prompt` (`gb -p`) | the prompt | yes |
| A2A verb `serve_and_repoint` (double gate) | explicit | yes (`a2a_serve_and_repoint`) |
| `synapse_resume` / `gb_synapse.resume` | explicit named paused model | yes (`resume`) |
| `gb_rotator` job queue | queued job names a model | yes (`rotator_job`, pinned) |
| `gb_bench_kv`, `gb_bench_spec` | explicit bench of a named model | yes (`bench`) |
| `gb_api.serve_gguf` (ai-forge) | named GGUF | yes (`gb_api_serve_gguf`) |
| `gb_shim_probe.shim_works_for_llama` | called by serve / feeder rpc | only inside a gated serve; otherwise skipped |
| status, ps, doctor, models, recommend, resolve_preset, logs, stop, pause, tiering and dataflux MCP tools, factory status, pilot, health endpoints, proxy `/api/tags`, a2a service start, boot-guard, setup scripts | none | never load (no loader call; tests walk them with a raising loader) |

Tests: `tests/test_gb_load_gate.py` (raising fake loader over every read-only subcommand, an AST scan that every loader call site declares `explicit` and `trigger`, shim probe, TTL resolution), `tests/test_gb_synapse_idle_ttl.py`, `greenboost-cli/tests/test_no_load_without_prompt.py` (`gb` with no prompt loads nothing; `gb -p x` loads on demand with trigger `prompt`).

## Owner commands
Install into `/usr/local/lib/greenboost`: `ops/owner/13-greenboost-idle-ttl.sh --dry-run`, then without the flag; `--rollback` restores. A running model keeps its old proxy (no TTL) until stopped and served again.

## Default context cap (2026-10-11)
A serve with no ctx (`ctx=0`) used the model's own maximum (262,144 for a Qwen3-VL: about 22 GiB host RAM). It now resolves to at most `GB_SYNAPSE_DEFAULT_CTX_CAP` (default 16384, `gb_synapse.default_ctx_cap()`, applied in `LlamaCppBackend.serve`). An explicit ctx, or a recipe's measured ctx, is never capped. greenboost-cli also reads `GB_LLAMACPP_N_CTX` (per process, not persisted) so a background caller can pin a small window.
