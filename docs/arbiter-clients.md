# Arbiter clients (SP41-39, QC4 coexistence)

Written 2026-10-11. Built and tested with a fake card, fake clock and fake processes (`tests/test_gb_lease_client.py`, and `python/test_history_batch.py` in optimal-claude). Nothing ran on the real card, no model was loaded or unloaded.

## What changed for you

The clients below now name themselves and ask `gb_lease.py` before they load a model or embed. When the card is busy you get a plain sentence ("the GPU is busy with invest.engine.job; nothing was loaded and nothing is wrong. Ask again in about 900 s") instead of a silent collision. Nothing is broken by this and a running holder is never touched. To switch it off for one process: `GB_LEASE_OFF=1`.

## The helper

`gb_lease_client.lease(client, purpose, wait_s=..., model=...)` is a context manager: acquire on entry, release on exit (also on an error). `wait_s=0` is the arbiter's `wait=False`: a background caller is refused at once (`BUSY_HOLDER`, with the holder and a retry hint) and never queues. `wait_s>0` polls one ticket per second and leaves the queue when it gives up. A refusal raises `LeaseRefused` (a `RuntimeError`, with `.code` and `.retry_after_s`) whose text is the plain sentence for that code. While a lease is held the process sets `GB_LEASE_HELD`, so a child process or a nested call does not ask again (a P0 client asking while it already holds P0 would wait on itself). An arbiter that cannot be imported, or whose state file is damaged, never blocks a call that worked before: it logs to stderr and runs unleased. Budget `vram_mib` is 0 (not declared) for these clients, so the class rules apply (solo P0/P1, a tiering holder runs alone, the owner's `block` flag) but not VRAM sums.

## Clients

| Client name | Class | Where | Wait |
|---|---|---|---|
| `optimal-claude-history` | P4 batch | optimal-claude `python/gb_bridge.py` `gb_prompt_schema` (the batch history summariser, `history_summarise.py`) | none: skip, retry next timer tick |
| `greenboost.synapse.serve` | P0 interactive | `gb_synapse.serve()` for every explicit trigger (`serve_cmd`, `mcp_serve`, `prompt`, `a2a_serve_and_repoint`, `gb_api_serve_gguf`): the CLI, the `synapse_serve` and `serve_and_repoint` MCP tools | 60 s |
| `greenboost.cli.prompt` | P0 interactive | `cli_prompt` MCP tool, around the whole `gb -p` | 30 s |
| `greenboost.rag.query` | P0 interactive | `contextual_rag.search`: embedding of the typed query | 30 s |
| `greenboost.rag.index` | P2 scheduled | `contextual_rag._build_index`: embedding of the chunks | 120 s |
| `greenboost.rotator` | P2 scheduled | `gb_rotator` job serve (`trigger="rotator_job"`) | 600 s |
| `greenboost.bench` | P4 batch | `gb_bench_kv`, `gb_bench_spec` serves (`trigger="bench"`) | none |

All names are in `gb_lease.CLIENTS`; the optimal-claude Stop hook stays model-free (a test patches every model entry point and asserts none runs).

## Still outside the arbiter, and why

- `trigger="resume"` in `gb_synapse`: it is the arbiter's own give-back after a lease; leasing it would wait on the lease being released.
- Generation on a model that is already served (a `gb -p` that finds it resident, the proxy's requests): no load happens, VRAM is already accounted, and the arbiter has no per-request path. The MCP `cli_prompt` still leases the whole prompt.
- The `/api/embed` endpoint of the `gb_synapse_api` proxy: it serves an already-resident model for whoever calls it, so it is request traffic, not a load. The RAG MCP tools reach `contextual_rag` through the CLI (covered there).
- `optimal-claude.rag` and `optimal-claude.hook` stay table entries with no caller: optimal-claude's other model callers (`gb_prompt`, the per-turn path) were not in scope and must stay hook-free.
- Peer credentials: a name is a claim; a hostile local process could present any name. Fine for cooperative clients of one user.

## Open

The held lease covers the load, not the model's life afterwards (a served model stays resident after `serve()` returns; the card's real free VRAM, not the lease, accounts for it). Class numbers are the proposals from `gpu-arbiter.md`, unmeasured.
