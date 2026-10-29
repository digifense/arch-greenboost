# GreenBoost on the trading workloads: measurements (GA7, GA8), 2026-10-10

Machine: RTX 5070 (12,227 MiB), 32 threads, torch 2.14.1+cu130. While measuring: the stock replay (8 workers, load average about 19 to 20), the 24 h soak, desktop on the card (3.29 to 3.36 GB). MemAvailable stayed 42 to 44 GB (the gate needed 22 GiB; no step was skipped for memory). GPU wall time charged: about 1,390 s of the 1,800 s allowed (two embedding attempts ran into the 8 minute step limit and were stopped by hand, and count in full). The module is `engine/src/invest/gpu_measure.py` (tests `engine/tests/test_gpu_measure.py`, 10 pass); raw outputs are in `engine/var/greenboost_bench/` (one JSON per step, the nvidia-smi 5 Hz traces, `gpu_time.jsonl`). Re-run any step with `cd engine && uv run python -m invest.gpu_measure <corpus|lease-overhead|cpu|unload|train|embed|two-clients>`.

Method. Every GPU step: `resources.advise()` and `free -m` first, then the gate in code, then one job at a time through the engine lease (`gpu.lease(job="tsfm-probe")`), the child process started either plain or through `gpu.wrap` (`greenboost run env INVEST_UNDER_GREENBOOST=1 python ...`, the project's own command), then a check that nvidia-smi shows only the desktop and `ollama ps` is empty. It was, after every step. Repetitions are interleaved in a rotating order (plain, gb, gb0; gb, gb0, plain; ...) so drift does not favour one side. The spread is (max - min) / median. A verdict is `helps` or `costs` only when the median moves by more than max(5%, the larger spread), else `neutral`.

Three conditions: **plain** (no shim), **gb** (`greenboost run` as the project does, today's default) and **gb0** (the same with `GREENBOOST_CLUSTER=0`, which switches off the shim's cluster handshake; see finding 1).

## Findings that matter most

1. **The shim costs 3.1 s at the start of every process it is preloaded into, because it tries to connect to the cluster peer in `/etc/greenboost/cluster.conf` (192.168.50.246:9740, "omen") and that address answers "no route to host" after 3 s.** `strace -r` on `/bin/true`: `connect()` returns EHOSTUNREACH and the next call comes 3.05 s later. `greenboost run /bin/true` takes 3.09 s against 0.004 s plain. `gpu.wrap` runs `greenboost run env X=1 python ...`, so two processes start under the preload (`env`, then python): **+6.2 s per job**. With `GREENBOOST_CLUSTER=0` the same start costs 0.019 s. The interposer is therefore not "about zero" for a short job today: it is zero in steady state and 6 s at start. Fix: set `GREENBOOST_CLUSTER=0` in `gpu.wrap` for jobs that do not use the cluster, or make the constructor's connect non-blocking with a short timeout (runtime owner), or `greenboost disconnect` while the peer is off. Nothing was changed on the machine.
2. **qwen3-embedding through the ollama service is slow and sits at the edge of the card.** About 1.5 s per chunk at a batch of 4 and of 16 (989 characters per chunk), 8,444 MiB of framebuffer on top of the desktop, and a load that failed with `CUDA error: out of memory` once the desktop held 3,355 MiB (8,872 MiB free). It loaded at 3,287 MiB (8,940 free). See (c).
3. **`resources.advise()` reported `vram_free_mib: 9582` for the whole session (stale samples, the engine is off).** The gate in `gpu_measure` reads nvidia-smi live instead. Anything that decides from `advise()['now']` while the engine is not sampling is deciding from an old number.
4. **The budgeted lease worked with two real clients (e) and costs about 60 ms per job (d).** One side effect to fix is in the code, not seen in the run (below).

## (a) 17M forecast training probe: with and without GreenBoost

Inputs: the probe's own crypto corpus (cutoff 2025-06-01, 1,488 series, built once and pickled so every run reads the same bytes), `s17m`, bf16 autocast, 10 untimed warm-up steps, then 200 timed steps with one synchronise at the end (the probe's plain pass), seed 0, batches 64 and 256 in one process. Final loss is identical to four digits in all nine runs (0.4392 at batch 64, 0.4364 at batch 256), so the three conditions did the same work. Three repetitions each, raw values in brackets (rep 0, 1, 2).

| batch | condition | steps/s median (min to max, spread) | windows/s median | GPU busy share (nvidia-smi, 5 Hz, timed window) | torch peak reserved MiB | child wall s (import, corpus load, 2 variants) |
|---|---|---|---|---|---|---|
| 64 | plain | 91.06 (88.0 to 91.9, 4.3%) | 5,828 | 0.72 | 568 | 14.3 (13.9 to 18.2) |
| 64 | gb | 85.22 (84.3 to 88.0, 4.3%) | 5,454 | 0.65 | 580 | 26.3 (20.6 to 27.9) |
| 64 | gb0 | 93.85 (87.3 to 99.0, 12.4%) | 6,006 | 0.79 | 580 | 13.9 (13.5 to 20.2) |
| 256 | plain | 49.78 (49.6 to 50.2, 1.1%) | 12,745 | 0.96 | 1,224 | same process |
| 256 | gb | 48.77 (45.8 to 50.0, 8.7%) | 12,485 | 0.92 | 1,326 | same process |
| 256 | gb0 | 49.48 (49.1 to 49.9, 1.5%) | 12,667 | 0.95 | 1,326 | same process |

Raw steps/s, batch 64: plain [88.02, 91.06, 91.92], gb [84.34, 88.01, 85.22], gb0 [87.34, 98.98, 93.85]. Batch 256: plain [49.78, 49.60, 50.16], gb [45.77, 48.77, 50.03], gb0 [49.11, 49.48, 49.85]. Framebuffer (nvidia-smi, includes the 3.29 GB desktop): 4,111 MiB at batch 64 and 4,772 at 256 plain; 4,123 and 4,874 with the shim. CUDA context init 0.17 to 0.21 s in all conditions. Lease acquire inside the parent: 0.65 to 0.72 s per job (it includes `unload_ollama`, the served-model listing and the RAM and VRAM checks).

Reading and verdicts:
- **Steady-state speed: neutral.** Batch 256: gb is 2.0% below plain and gb0 0.6% below, inside the spread. Batch 64: the module's rule says gb **costs** (85.2 against 91.1, -6.4%, over the 5% band) while gb0 is neutral (+3.1%, spread 12%). gb and gb0 run the same shim code after the start, so the batch-64 difference between them is machine noise (the replay shares the CPU; batch 64 is partly launch-bound and CPU-sensitive). Pooling the six shim runs gives 87.7 against 91.1 steps/s (-3.7%) at batch 64 and 49.3 against 49.8 (-1.0%) at batch 256. Honest reading: a cost of 0 to 4% at batch 64, not distinguishable from zero at 256. Not enough repetitions to be sharper.
- **Wall time per job: costs +6 to +12 s with the default `greenboost run` (finding 1)**, neutral with `GREENBOOST_CLUSTER=0` (13.9 against 14.3 s).
- **VRAM: neutral.** The shim added 12 MiB (batch 64) and 102 MiB (batch 256) to torch's reserved memory, which is the allocator setting `gpu.tune_torch` switches (`expandable_segments:False` under the shim, `True` plain), not tiering: the job fits the card and nothing spilled.
- **GPU busy share** follows the speed (0.96 at batch 256 in the plain and gb0 runs, 0.92 in gb); it is nvidia-smi utilisation, the share of the window with a kernel running.
- Where the shim helps this job: nowhere. It is a 1.1 to 1.5 GiB job on a card with 8.9 GiB free, so there is no overflow to tier. It would matter only for a job that does not fit.

## (b) A pure-CPU job with and without the shim preloaded

A numpy 384x384 matmul loop, a 1.5 M-iteration Python loop and 60,000 SHA-256 steps, nice 15, BLAS pinned to one thread, 3 repetitions per condition, interleaved (`cpu_ab.json`).

| condition | inner work s (median, spread) | process wall s | start-up s (wall minus inner) |
|---|---|---|---|
| plain | 0.224 (3.6%) | 0.289 (4.5%) | 0.065 |
| gb | 0.225 (0.7%) | 6.454 (0.4%) | 6.229 |
| gb0 | 0.228 (1.7%) | 0.329 (0.9%) | 0.102 |

Verdict: the interposer costs **nothing in the running code** (inner work neutral in both shim conditions, within 2%) and **costs 6.2 s at start-up in the default configuration**, or 37 ms with `GREENBOOST_CLUSTER=0`. The 37 ms is the library load and its start-up file writes under `/run/greenboost`.

## (c) Embedding through ollama (qwen3-embedding:latest, 200 stored chunks)

Partial. The chunks are the first 200 `rag.chunk` rows by id, read through a read-only session and saved to `engine/var/greenboost_bench/chunks_200.json` (989 characters on average, 1,100 the engine's cut). The ollama service runs with `LD_PRELOAD` of the shim and `OLLAMA_NUM_CTX=32768`, flash attention, q8 KV, `OLLAMA_KEEP_ALIVE=5m`, `GREENBOOST_VIRTUAL_VRAM_MB=43008` in its unit, so **there is no "without GreenBoost" run and no `GREENBOOST_REPORT_PROFILE` toggle without restarting the service, which was not allowed: not applicable here, recorded as pending.** Each run stopped the model explicitly (`ollama stop`) and nvidia-smi went back to the desktop.

| number | value |
|---|---|
| load: cold first request (model load plus one chunk) | 4.82 s |
| VRAM when loaded | 11,731 MiB used against 3,287 before: **+8,444 MiB** (`ollama ps`: 8.6 GB, 100% GPU, context 32768) |
| batch of 4 (4 chunks) | 6.24 s, 1,560 ms per chunk |
| batch of 16 (16 chunks) | 24.08 s, 1,505 ms per chunk |
| the same chunk repeated | 0.27 s (an embedding cache in the service: not a throughput figure) |
| GPU during the bursts | 100% utilisation continuously (smi trace, 22:50:47 onward), framebuffer 11.7 GB |
| full burst of 200 | **not completed**: the first attempt (3 bursts at batch 16, about 300 s each at the measured rate) and the second (batch 1) were stopped at the 8 minute step limit; an estimate of about 300 s per 200 chunks (0.67 chunks/s), not a measurement |
| third attempt | `CUDA error: out of memory` at load with 8,872 MiB free (desktop at 3,355 MiB); the gate was tightened to 8,900 MiB live free and later steps were skipped |

Verdict: unknown for helps or costs (no baseline possible). Two things to act on: at 1.5 s per chunk the engine's burst (batches of 16, `rag.embed_http`) is far below what an 8B embedding model should do on this card (about 200 to 300 tokens per second), and the 32k context window is what makes the model take 8.4 GB instead of 5 GB. Pending, with the owner's restart: the same burst with `OLLAMA_NUM_CTX=2048` and with the shim off.

## (d) Lease overhead per job

Scratch directory under `engine/var/greenboost_bench/gb_lease_scratch_*` (never the real lease directory; `~/.cache/greenboost` still holds only `snapshot.json`).

| operation | median ms (min to max) |
|---|---|
| arbiter acquire plus release, fake card, empty state, 200 cycles | 9.4 (7.1 to 42) |
| same with 8 queued waiters, 200 cycles | 9.0 (7.2 to 102) |
| `status()` with 8 waiters, 50 calls | 4.1 (3.5 to 35) |
| real card, acquire, 10 calls | 44.0 (31.8 to 58.5), all granted (the card reading spawns nvidia-smi) |
| real card, release, 10 calls | 4.5 (3.6 to 8.1) |
| whole engine `gpu.lease()` with an empty body, file lock (flag off), 5 calls | 59.2 (55.0 to 134) |
| whole engine `_budget_lease()` with an empty body (flag on, scratch arbiter), 5 calls | 120.1 (110.9 to 142.6) |

Verdict: **costs about 60 ms more per job than the file lock, 0.12 s in total**, against jobs that run seconds to minutes: negligible. Most of both numbers is the engine's own pre-flight (ollama `/api/ps`, the served-model listing, the RAM and VRAM reads); the arbiter itself is 9 ms (one fsync per write).

## (e) Two real small clients of the budgeted lease

Setup: `INVEST_BUDGET_LEASE=1`, `GB_LEASE_DIR` pointing at a scratch directory initialised the way `gb_lease.py init` does it (`engine/var/greenboost_bench/gb_lease_scratch_nmx96e47`), `GB_LEASE_RESERVE_PCT=8.5` (1,039 MiB reserve, the 1 GiB margin; the default is 5%), the real card read through nvidia-smi. The supervisor's snapshot reads the real lease directory, which is not initialised, so `budget_lease_offered()` was forced true inside the four client processes only; everything else is the engine's `gpu.lease`. Four separate processes, each asking through the engine's own client:

| client | what it is | declared budget | asked at | granted after | ran |
|---|---|---|---|---|---|
| A-train | the 17M probe step, batch 256, synthetic corpus, 40 s | 2,048 MiB | 0 s | 0.15 s | 48 s, 1,702 steps, 42.5 steps/s, torch reserved 1,088 MiB |
| B-ollama | qwen3:0.6b (522 MB model, `num_ctx` 2048), 37 short requests | 1,536 MiB | 6 s | 0.22 s | 40 s, 37 of 37 answered, first 13.6 s (load), then 0.16 to 0.33 s |
| C-train-big-budget | a batch-64 training probe that declares a large budget | 8,000 MiB | 14 s | **37.1 s** | 20 s, 887 steps, 73.9 steps/s |
| D-ollama-small | 5 requests, small budget | 512 MiB | 22 s | **28.9 s** | 6 s, 5 of 5 answered |

Arbiter events (its own log): A granted at 0.0 s, B granted at 6.0 s (both shared the card), C granted after 34.7 s of waiting, D granted after 27.3 s, in that order. Queue reasons recorded while C waited: "needs 8000 MiB, 7604 MiB of the budget is unclaimed" and "needs 8000 MiB, 3214 MiB is really free after what granted jobs have yet to allocate". 130 timeline samples at 2 Hz: at most 2 holders and at most 2 waiters at once, card peak 5,438 MiB (desktop 3,354 plus about 2.1 GB for A and B together, against 3,584 MiB declared), rejects 0, no paused models.

Verdicts:
- **Admission: works.** A and B shared the card from second 6 to second 46 with their declared 3,584 MiB inside the 11,188 MiB usable.
- **Queue and wait: works.** C could not fit beside A and B (8,000 declared) and waited until both had left, 37 s; D, tiny, arrived later and waited behind C (strict head-of-line, no backfill): 28.9 s for a 6 s job. That is the designed cost of never starving the large job.
- **No collision:** zero timeline samples with granted budgets over physical minus reserve, and the card never exceeded 5.4 GB.
- **No starvation, no lost request:** all four clients exited 0, 37 of 37 and 5 of 5 ollama requests were answered, both training clients finished; the arbiter granted C before D.
- **Cost of sharing:** A ran 42.5 steps/s beside the ollama client, against 49.8 alone at batch 256 on the real corpus (a synthetic corpus here, so the comparison is indicative): about 15% slower for the 40 s the two overlapped. Not a collision, a shared GPU.
- **Declared budgets decide, not usage:** C declared 8,000 and used 568 MiB of torch memory, so it blocked a card that was nearly empty. Budgets must come from `gpujobs.VRAM_MIB` measured values.
- **Code risk, seen by reading, not by this run:** `_budget_lease` (and the file-lock path) call `unload_ollama()` on every lease entry, which unloads any qwen model in ollama, including one a concurrent budget holder is using. Here it did not fire because C and D were granted after B had finished and nothing was loaded. A client granted while another's qwen model is loaded would unload it, and the other client's next request pays a reload (13.6 s measured for the first request of qwen3:0.6b). `ensure_vram` already unloads when the card is short; the unconditional call is not needed when other holders exist.

## (f) Standing-authority unload

qwen3:0.6b loaded through ollama (load 10.0 s, +2,718 MiB at the service's 32k context, 6,193 MiB free). `gpu.ensure_vram(7552, job="gpu-measure-unload-test")` (more than the free VRAM, less than free once the model is gone): it ran `ollama stop qwen3:0.6b`, returned `{free_mib: 8917, stopped: ["qwen3:0.6b"], unloaded: [{server: "ollama", model: "qwen3:0.6b", freed_mib: null}]}` in 1.23 s, and appended exactly one line to `engine/var/gpu_unloads.jsonl`: `{"t": 1791665221.1, "job": "gpu-measure-unload-test", "server": "ollama", "model": "qwen3:0.6b", "freed_mib": null, "why": "6193 MiB free, 7552 needed"}`. Afterwards `ollama ps` was empty and the card showed the desktop only (3,310 MiB). **Pass.** The log's `freed_mib` is null for ollama (the CLI does not say); the step measured 2,718 MiB by nvidia-smi. The test's own after-check first mis-read a chrome process as foreign (a name-parsing slip in the module, fixed; the result file records the recheck by hand).

## Recommended default configuration for this machine

1. **Keep GreenBoost for jobs that can exceed the card, add `GREENBOOST_CLUSTER=0` to `gpu.wrap`** (request 1) until the cluster peer is reachable or the shim's connect is made non-blocking. Without it every GPU job and every child it starts pays 3.1 s per process and a probe under `wrap` pays 6.2 s. With it the shim is neutral in steady state and costs about 40 ms at start.
2. **Jobs known to fit the card (s17m training and probe at batch 256, 1.1 to 1.5 GiB) gain nothing from the shim.** Running them plain is the same speed; run them under it only for the fallback it gives when the card is shared with a loaded model. Tiering stays off for them (`INVEST_BUDGET_TIERING` empty), and on for anything whose budget is over the free VRAM.
3. **Turn the budgeted lease on** (`INVEST_BUDGET_LEASE=1` once the owner has run `python3 gb_lease.py init` in the real directory), with `GB_LEASE_RESERVE_PCT=8.5` on this 12 GiB card and budgets taken from the measured `VRAM_MIB` values. It shared the card between two real clients, queued correctly and cost 60 ms per job. Do not enable it for the qwen3-embedding service as a co-tenant: the model takes 8.4 GB.
4. **The ollama service:** keep the 5 minute keep-alive (the engine unloads it on demand and logs it); the 32k default context is what makes qwen3-embedding 8.4 GB, so a per-request `num_ctx` for embeddings is the first thing to test.

## Pending (not run, and why)

- Serves of a 7B and of a 35B generative model (tokens per second, load time, VRAM and RAM, idle cost, with and without the shim): not allowed until the replay ends tomorrow morning.
- The qwen3-embedding 200-chunk burst to completion, with and without the shim and with `GREENBOOST_REPORT_PROFILE`: the ollama service's environment is fixed (no restart allowed) and the model failed to load once at 8,872 MiB free. Needs the desktop at 3.3 GB or less, or a smaller context.
- The supervisor's own load (GA7): not measured.
- Tiering behaviour for a job larger than the card (`INVEST_BUDGET_TIERING`), and the lease with the flag on through the real snapshot (needs the owner's `init`).
- More repetitions of batch 64 once the replay has finished, to settle the 0 to 4% question.
- GPU entries in `invest.bench` (`gpu_s17m_step`, `gpu_embed_burst`) were not exercised; their runners were read only.

## Requests for the owners of other files

1. `engine/src/invest/gpu.py` (`wrap`): export `GREENBOOST_CLUSTER=0` for the child unless a cluster is intended (finding 1); optionally drop the `env` hop (set the flag in the parent's environment) so only one process starts under the preload.
2. `engine/src/invest/gpu.py` (`_budget_lease`): skip `unload_ollama()` when another holder is active; `ensure_vram` covers a shortage.
3. Runtime owner (`greenboost_netc.c`, called from the shim's constructor): make the cluster connect non-blocking with a timeout of a few hundred milliseconds, or lazy, and never at process start for a CPU job.
4. `engine/src/invest/resources.py`: `advise()['now']['vram_free_mib']` should carry the age of its sample or read live.
5. Main: register nothing now; if wanted, a manual feed for `gpu_measure` steps can wrap `step_train` and `step_two_clients` with `cadence_s=None` (button only, GPU tag).
