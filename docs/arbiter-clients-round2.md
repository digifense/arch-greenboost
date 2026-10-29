# Arbiter clients, round 2 (SP41-42)

Written 2026-10-11. Audit of the orchestrator, cluster, dataflux, A2A and proxy surfaces for code that loads a model or starts a process on the card. Tested with the fake card and fake clock of the arbiter tests (`tests/test_gb_actuation_lease.py`, command `true`); no GPU, no model load.

## Routed

| Path | Client name | Class | Wait | Where |
|---|---|---|---|---|
| `run_under_greenboost` (MCP tool of the orchestrator server and the A2A verb of the same name; one body, so one lease) | `owner.interactive` | P0 interactive | 30 s | `gb_actuation.run_under_greenboost`, around the whole subprocess |

The lease is taken only after the double gate allows the run (a dry run takes nothing). The child's environment is built inside the lease, so it carries `GB_LEASE_HELD` and a `gb -p` or serve started by the command does not ask again. A refusal comes back as the plan's `error` text, a plain sentence ("GPU lease refused (BUSY_HOLDER): the GPU is busy with ...; nothing was loaded and nothing is wrong. Ask again in about N s."), the command is not started, and a `status="refused"` event is recorded. `GB_LEASE_OFF=1` keeps the old behaviour. `max_hold_s` is `timeout_s` + 60.

Note: the body of this verb lives in `gb_actuation.py`, not in a `gb_orchestrator*` file (`gb_orchestrator.py` is the tuning daemon and starts nothing). `gb_a2a.py` and `gb_mcp.py` both call it, so the one edit covers both. No new client name was added to `gb_lease.CLIENTS` (that file was out of scope); `owner.interactive` is the existing P0 entry. A dedicated `greenboost.run` entry would be a one-line follow-up for whoever owns `gb_lease.py`.

## Already covered elsewhere

- `serve_and_repoint` (orchestrator tool and A2A verb): goes through `gb_synapse.serve()`, already `greenboost.synapse.serve` P0 (see `arbiter-clients.md`).

## Exempt, and why

- Pure reads, no lease: orchestrator `greenboost_overview`, `advisories`, `flux_health`, `gb_plan`, `quant_advisor`, `semantic_*`, `support_bundle`, `reclaim_plan`, `shim_env` (returns env, starts nothing); all `gb_dataflux_mcp` tools (`dataflux_*`, `tiering_status`, `a2a_status`, read-only by design); cluster `cluster_status`, `cluster_snapshot`, `cluster_feeders`, `cluster_available`, `cluster_topology`, `cluster_sync_dataflux` (reads and merges logs).
- `optimize_inference`: read-only by default; with `apply=True` it only moves GbControl levers (KV and tier reserves) on a running stack and rolls back by itself. No model is loaded or started. `tier_actuate`, `set_quant_policy`, `tuner_tick`, `set_quant_policy`: policy and lever writes, no load.
- `reclaim_run`: it frees residue; it takes no card, it gives memory back.
- `cluster_ensure_feeder_ready`, `cluster_dispatch` (A2A `cluster_dispatch_plan`): ssh and rsync to the feeder's own card; the local arbiter does not govern a remote GPU.
- `a2a_gateway` restart: a systemd unit restart, no model.
- A2A gateway (`gb_a2a.py`) and proxy (`gb_synapse_api`): request traffic on already-resident models, no load; gateway verbs that load go through the paths above.
- `gb_orchestrator.py` daemon: reads telemetry and writes reserves; starts no process on the card.
