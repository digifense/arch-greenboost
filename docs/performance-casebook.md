# Performance casebook

Decision precedents for GreenBoost performance work: what was tried, under which
signals, what happened, and whether to do it again.

Structure adopted from NVIDIA TensorRT-LLM's `perf-optimization-casebook`
(`.claude/skills/perf-optimization-casebook`, Apache-2.0). The point of that format is
that a bottleneck is looked up rather than re-derived: you arrive with a symptom, you
find the cases whose *applicability signals* match, and you read what already happened.

Every case below is a real GreenBoost result already recorded somewhere in this repo —
`workflow/known-issues.md`, `missing_features.md`, or a session note. Nothing here is
hypothetical. The value is not new information; it is that the information stops being
scattered.

**Add a case when a performance decision is made, including when the answer was "no".**
A recorded negative result is the whole reason this file pays for itself.

---

## Case template

```
### C-NN — <one-line claim>
**Applicability signals** — what you would see that makes this case relevant
**Mechanism** — why it behaves this way
**What was done**
**Result** — with numbers
**Verdict** — adopt / reject / conditional
**Verification** — how it was measured
**Rollback** — how it was undone, or would be
```

---

## C-01 — fp8 beat NVFP4 on this hardware, on both speed and quality

**Applicability signals.** Blackwell / sm_120 (RTX 5070). Choosing a low-bit weight
format. Someone proposes NVFP4 because it is newer and narrower.

**Mechanism.** Narrower weights cut bytes moved, which is the usual win on a
memory-bound decode. That reasoning predicts NVFP4 wins. It did not, and the measured
result outranks the reasoning.

**What was done.** NVFP4 evaluated against fp8 for weight quantization. Separately,
Triton 3.6.0 was found to crash compiling NVFP4 GEMM for sm_120, so the comparison had
to reason past the crash.

**Result.** fp8 won on speed *and* quality. The Triton crash was therefore not the
binding constraint — fixing it would not have changed the choice.

**Verdict.** **Reject NVFP4 as the default on this card.** Keep the CUTLASS path as a
capability, not a default: `gb_kernel_backends.build_cutlass_nvfp4_processor` returns
`None`, `resolve_backend` only names `"cutlass"` when `gb_cutlass.available()` and
`GB_CUTLASS_ENABLE=1`, so the default configuration never reaches it.

**Verification.** `tests/bench/bench_cutlass_nvfp4.py` is the gate. Re-run it before
reopening this question.

**Rollback.** N/A — the decision was not to change the default.

---

## C-02 — explicit `id_slot` pinning destroyed prompt-cache reuse

**Applicability signals.** Cross-conversation prompt-cache contamination in gb-synapse.
The obvious fix looks like "pin each conversation to its own slot".

**Mechanism.** Passing an explicit `id_slot` skips llama.cpp's own prompt-cache restore
path. You get isolation by giving up the mechanism that made the cache useful.

**What was done.** `slot_prompt_similarity` was first raised to 0.5 (2026-08-05); the
contamination persisted. `GB_SYNAPSE_SLOT_PIN=1` was then trialled.

**Result.** **0.0% reuse pinned, versus 83.3% unpinned.** A catastrophic regression on
the metric the feature exists to serve.

**Verdict.** **Reject.** Shipped off, opt-in only. The threshold approach is a dead end
too — a similarity score cannot express prefix identity.

**What to do instead.** Make reuse structural rather than fuzzy: a block radix tree keyed
on the token prefix, ported from TensorRT-LLM's `_block_radix_tree.py`. Tracked as
crosswalk row `P1-03`. **Shadow-mode it first and require reuse ≥ 83.3% before
switching over** — that number is this case's contribution.

**Verification.** Prompt-cache hit rate, unpinned baseline 83.3%.

**Rollback.** `GB_SYNAPSE_SLOT_PIN` defaults off.

---

## C-03 — a 6-minute generation stall was swap, not thermal throttling

**Applicability signals.** Generation stalls for minutes. GPU "feels busy". A log line
somewhere says `clock_throttled=True`. Nobody has looked at the host yet.

**Mechanism.** When the kernel module is missing or T2 is exhausted, spill degrades into
ordinary OS swap. Disk thrash presents as a stalled generation, which looks exactly like
a GPU problem from the GPU's side of the fence.

**What was done (2026-07-09).** Initially diagnosed as GPU thermal throttling from a
printed phrase. Real telemetry was then pulled.

**Result.** **8 GB of swap in use, ~90% iowait.** Host-side memory/disk thrashing. GPU
thermals were fine.

**Verdict.** **Never diagnose from a log phrase.** `clock_throttled=True` describes one
internal signal; it is not a diagnosis. This case is the origin of the standing rule.

**Verification.** In this order, before forming any theory:

```bash
nvidia-smi --query-gpu=temperature.gpu,clocks.current.sm,clocks.max.sm,power.draw,power.limit,utilization.gpu,memory.used,memory.total --format=csv
free -h && vmstat 1 3          # high swap + high `wa` = host, not GPU
lsmod | grep greenboost && ls /dev/greenboost
```

**Rollback.** N/A — diagnostic precedent.

---

## C-04 — a fresh install does not reload the kernel module

**Applicability signals.** GreenBoost was just reinstalled or rebuilt. Everything is
"working" but slower than before. T2 behaves like swap.

**Mechanism.** Without `greenboost.ko` loaded, the shim's spill to T2 DDR has no
kernel-backed reservation and silently degrades to ordinary OS swap. Nothing errors.

**Result.** Presents as a generic slowdown. Indistinguishable from C-03 by feel, which is
why both are in this file.

**Verdict.** **Check the module before investigating anything else after an install.**

**Verification.** `lsmod | grep greenboost`, `ls /dev/greenboost`.
Fix: `sudo greenboost load` — needs root, so ask; do not route around it.

**Rollback.** N/A.

---

## C-05 — the initramfs booted a stale module and silently disabled T3

**Applicability signals.** A new module version was built and installed. T3 is off and
nothing said why. Reported version does not match the built one.

**Mechanism (2026-08-21).** v3.4 was built, but the initrd still carried v3.2, so v3.2
booted. T3 was disabled silently.

**Verdict.** **Verify what booted, not what was built.** A postinstall check that reads
`/sys/class/greenboost/greenboost/status` without comparing versions would have passed
this. Tracked as crosswalk row `P3-05`.

**Verification.** Compare loaded module version against built version after any install.
`initramfs/zz-greenboost-exclude` and `greenboost_boot_guard.sh` address it; both need
`sudo update-initramfs -u`.

**Rollback.** N/A.

---

## C-06 — two sysctl.d files disagreed and the stricter one lost

**Applicability signals.** A tuned sysctl is configured but `sysctl -a` shows a different
value. Two packages both write to `/etc/sysctl.d/`.

**Mechanism (fixed 2026-08-20).** `95-greenboost-t2.conf` set `vm.min_free_kbytes` to
1048576; `99-zzz-greenboost.conf` hardcoded 524288 and sorted later, so it won. The T2
direct-reclaim-stall guard ran at **half strength, with no reporting**.

**Verdict.** **Two writers of one value must derive it, not assert it.** Both installers
now derive from the box's MemTotal (~1.6% floor), so they agree by construction rather
than by ordering.

**Verification.** `diagnostics/workstation-probe.sh` (in `kernel_inference`) audits
sysctl values against intent.

**Rollback.** N/A.

---

## C-07 — two different KV overestimates that were filed as one

**Applicability signals.** A hybrid model (attention layers mixed with SSM or
linear-attention layers). KV reserve looks far too large. Batch size or context is
smaller than the card should allow.

**Mechanism.** Two different errors were originally recorded here as one. Separated
2026-08-22, because they have different fixes and only one of them was still open.

**(a) Charging every layer the attention rate.** Real, and the one this case names. On a
stack where most layers hold a constant-size recurrent state instead of a per-token KV
cache, a uniform per-layer formula overcharges by roughly the ratio of the two counts.

**(b) A residual gap between the formula and reality on llama.cpp.** Also real, and NOT
the same thing. `_persist_kv_measurement`'s docstring records the check: on 2026-08-02
`n_kv_heads`, `head_dim` and `n_kv_layers` were each verified against this model's own
GGUF metadata (key_length 256, value_length 256, head_count_kv 4) and all matched what
the formula used, while the shim's cudaMalloc interception measured **788 MB against a
2270 MB estimate (2.9x)** for a Gated-DeltaNet stack served with `kv_unified=true`. The
inputs were right. The gap is in llama.cpp's internal memory layout for that architecture
class, which no formula in this repo can see.

**What was done.** Error (a) was fixed for the serve path: `gb_synapse_backends.py:876`
charges `n_kv_layers`, and `gs._entry_ssm_gb` adds the recurrent state separately.
Error (b) is handled by the measurement cache (`kv_measurements.json`).

**Status 2026-08-22 — error (a) was still live in one place.** `gb_mcp.py:456`
(`gb_plan`, the expert-placement planner) passed `n_layers` where every other caller
passes `n_kv_layers`, even though `gguf_summary()` had been returning `n_kv_layers` all
along. Measured on the served `Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS` (65 layers: **17
attention + 48 recurrent**, from its own GGUF metadata) at ctx 65536:

| | KV charged | Reading |
|---|---|---|
| `gb_plan` before | **8.125 GiB** | all 65 layers at the attention rate |
| split-aware KV | 2.125 GiB | the 17 attention layers |
| + recurrent state | 0.146 GiB | the 48 others, constant in ctx |
| corrected total | **2.271 GiB** | **3.58x** less than it was claiming |

5.85 GiB of phantom reservation, handed to the expert planner on an 11.3 GiB card. Fixed,
with the recurrent term added in the same change: excluding 48 layers from KV without
counting the state they do hold would have swung the estimate from over- to
under-counting.

**Also found, latent.** `estimate_kv_gb`'s `n_layers > 0` guard means "geometry unknown,
use the param-count bucket". Both call sites passed `n_layers=0` to mean the opposite ,
"recurrent-only, no KV at all" , and got a bucketed charge instead of zero: **0.0406 GiB**
of phantom KV at ctx 65536. Not reachable today (no recurrent-only entry in the manifest)
and the two meanings of zero cannot be separated inside the estimator, so both call sites
now skip it explicitly.

**Verdict.** **(a) adopt , per-layer-kind sizing is right and is now applied everywhere.**
**(b) adopt the measurement cache , it is the fix, not a patch.** The earlier verdict here
had these backwards: it called the cache a patch and named per-layer-kind sizing
(crosswalk `P1-08`) as the structural answer to both. P1-08 does not close (b), because
(b) is not a sizing error , it is an engine-internal layout the formula's inputs are
already correct about. The external corroboration still stands for (a): arXiv `2604.26968`
§II.C, "The Cross-Architecture Sizing Gap", reports MHA-equivalent fallback sizing cutting
max batch from 104 to 15 for an MLA model, and calls unified sizing "the largest source of
preventable memory waste".

**On "never applied to the safetensors/torch path".** Left as an open question rather than
a defect. That path is a different engine (vendored gLLM, not llama.cpp), so a measurement
taken from llama.cpp's layout should not be transplanted onto it , (b) is engine-specific
by construction. What the torch path needs is its own measurement, not this one.

**Verification.** Compare computed KV reserve against measured, per architecture family.
For (a), `tests/test_gb_mcp.py::test_gb_plan_charges_only_the_attention_layers` pins the
call site against this model's real geometry.

**Rollback.** The cache remains as a fallback. The `gb_plan` fix is one call site and
reverts cleanly.

---

## C-08 — T2 spilling while VRAM still has headroom

**Applicability signals.** `rule1_underfilled` segment matches: VRAM free *and* T2
receiving spill. Throughput lower than the card's fill would predict.

**Mechanism.** Placement chose T2 for something T1 had room for. Until now there was no
instrument that could tell an unlucky one-off from a component ping-ponging between
tiers faster than it is used.

**What was done.** Tier-thrashing detection ported from UVM's `uvm_perf_thrashing.c`
(MIT) as `gb_thrash.py`: reversal-within-a-lapse counting, event threshold, epoch reset,
pin recommendation. Hooked into `_df_emit_tier`, so it observes exactly the moves the
flight recorder sees.

**Result.** **Observation only.** Nothing reads its verdict to make a placement decision,
by design — `tests/test_gb_thrash.py` asserts the detector exposes no actuator.

**Verdict.** **Conditional — instrument first, act later.** The detection window
(`lapse_s = 30.0`) is **provisional, not calibrated**; `stats()["params"]["lapse_calibrated"]`
reports `False` and a test asserts it. Raw inter-move intervals are recorded so the value
can be replaced with a measured one.

**Verification.** `gb_tiering.thrash_status()`, or
`python3 gb_tiering.py --thrash --llm`. `thrash_events` / `thrash_active` also ride on
every `tier_move` dataflux event.

**Rollback.** Observation-only; removing the hook in `_df_emit_tier` reverts it entirely.

---

## C-09 — 17 GB model on an 11.3 GB card: correct fill, and a prefix violation that was not real

> **Partially retracted 2026-08-22.** The fill, spill and decode measurements stand. The
> `agent_compaction_broke_prefix` violation does not , see the correction at the end of this
> case. Left in place rather than deleted: a wrong reading kept next to what corrected it is
> worth more than a clean file.

**Applicability signals.** A model larger than VRAM. Decode feels slow. The instinct is to
blame the T2 spill.

**What was done (2026-08-21).** `Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS` (17.0 GB, 65 layers:
17 KV + 48 recurrent) served at ctx 16384, kv_type q4_0, MTP draft-n 4, no cluster. One
prompt through `gb -p`.

**Result.**

| Signal | Value | Reading |
|---|---|---|
| `fb_used_pct` | 86.7% | inside the 85-92% governed target - fill was correct |
| `t2_allocated_mb` | 10372 | ~10.1 GB spilled, as designed |
| `t2_pressure` / `t3_used_mb` | 0 / 0 | T2 comfortable, T3 untouched |
| measured tok/s | **3.9** | slow, but see below |
| GPU util / clocks / temp | 99-100% / 2640 MHz / 54 C | not throttled |
| swap / iowait | 3.8 MiB / 0% | **not** the C-03 pattern |

**Verdict.** **The spill was not the headline.** VRAM was correctly filled, T2 was not under
pressure, and the GPU stayed pinned at 100% without throttling. Four governed segments fired,
and the two that matter are about the prompt prefix, not the tiers:

- ~~`agent_compaction_broke_prefix` (**violation**): `agent_compaction_prefix_kept_pct = 0`.~~
  **RETRACTED 2026-08-22 , see the correction below. No compaction happened.**
- `prompt_cache_cold`: `prompt_cache_hit_pct = 0`.
- `decode_tail_heavy`: `inter_token_p95_ms = 598.51`, `slow_token_ratio = 0.4827` against a
  0.1 threshold - nearly half the tokens were slow.
- `ctx_estimate_undercounts`: `ctx_estimate_error_pct = -6.22%`, the client predicting fewer
  tokens than were charged.

**Correction, 2026-08-22 , the prefix violation was an artifact of a missing filter.**

Wiring `gb_prefix_guard` into the compaction path meant reading the events this case rests
on. The dataflux log contained, over its **entire history**, exactly ONE
`agent_context_edit` event:

```json
{"op": "calibrate", "actual_prompt_tokens": 5499, "estimated_prompt_tokens": 5157,
 "estimate_error_pct": -6.22, "chars_per_token": 3.925, "samples": 1,
 "ts": 1787346877.760415}          // 2026-08-21 23:14:37
```

Four ops share the `agent_context_edit` kind , `compact`, `microcompact`, `calibrate` and
`hard_trim` , and `_res_agent_compaction_prefix_kept_pct` had no `op` filter. It counted
that calibration as a compaction, found no `head_kept` on it (a calibration edits nothing,
so of course there is none), scored it 0.0%, and the segment fired VIOLATION.

**No compaction had happened.** The prefix was never rewritten, because nothing rewrote it.
The 0.0% measured the resolver's own denominator, not the prefix. Note the same single event
is the whole basis of `ctx_estimate_undercounts` above , that one is legitimate, because
grading the token estimate is exactly what a `calibrate` event is for.

**What survives.** Everything not about the prefix: the 86.7% fill, the 10372 MB T2 spill,
the 3.9 tok/s, the ruled-out C-03 pattern, `decode_tail_heavy` and `prompt_cache_cold` are
all still what was measured. The tiering conclusion , the spill was not the headline , is
unchanged.

**What does not.** The claim that a compaction destroyed the prefix, and with it this case's
use as measured in-house evidence for prefix reuse being where the wall time goes. C-02 still
argues that on its own A/B; this case no longer corroborates it. `gb_prompt_index`'s
2026-08-19 A/B (40.2% warm reuse unpinned vs 0.0% pinned) remains the real measurement in
this area.

**Verdict on the resolver.** Fixed: `op == "compact"` filter added, and a compaction now
carries a MEASURED `prefix_kept_pct` from `gb_prefix_guard` computed before the rewrite is
applied. With no compaction in the window the metric returns `None` and the segment returns
`None` , "nothing has been compacted" rather than "a compaction went badly". The segment's
own docstring had always promised that distinction; the resolver had been defeating it.

**Verdict on the method.** A governed `violation` is not evidence on its own. This one was
read straight into a casebook case without checking the events under it, and it took a
follow-on task that had to touch the same events to catch it. Check the event, not just the
verdict.

**Also learned.** `dataflux_critic` matched **no diagnosis rule** to any of the four
segments - they are newer than its rule set. A governed segment that fires with no
corresponding critic hint is half-instrumented. **Fixed 2026-08-22:** `critic_report` now
evaluates every gb_semantics segment and folds matching ones into its recommendations,
worst-severity first (`[semantics:<severity>] ...`), so no per-segment rule is needed and
every future segment is covered. See C-14.

**Verification.** `dataflux_summary`, `dataflux_errors`, `dataflux_critic`, plus
`nvidia-smi`/`free -h`/`vmstat` for the host-side check that ruled out C-03.

**Rollback.** N/A - observation run.

---

## C-10 — fp8 is 1.78x faster than near_lossless, and its tier bounce is 12x tighter

**Applicability signals.** Choosing a `gb-quant` quality tier for a diffusers pipeline on
this box. Or: setting any time-window threshold on tier movement.

**What was done (2026-08-21).** FLUX.2-klein-9B (33 GB cache, ~17 GB resident) through
ai-forge `workers/image/gen_image.py` with `GB_ORCH=1`, so `DiffusionOrchestrator` drives
real encode/denoise/decode phases. RTX 5070, 11264 MB T1. Two quality settings, same
pipeline, same steps/size. Every number below is from `tier_move` and `shim_decision`
dataflux events - no fixtures.

**Result.**

**Measurement conditions.** Not an idle box, on purpose: a desktop session and a browser
playing video ran throughout, holding ~598 MB of the 11264 MB T1 (`floorp` 226, `gnome-shell`
310, Xwayland 41, Steam 21) and time-slicing the GPU alongside inference. This is the real
operating condition on a consumer card, and it is the condition the constants below are
calibrated for. arXiv `2601.11743` (Nixie) describes exactly this setting.

| | `near_lossless` | `fp8` (n=2) |
|---|---|---|
| wall clock | **590.1 s** | **331.8 s / 325.3 s** |
| calibration | 252 + 147 layers, per-layer sensitivity | skipped |
| resident VRAM | 17.5 GiB (peak 18.7) | 17.5 GiB |
| transformer T1->T2 | 16.91 GB in 0.062 s | 16.91 GB in 0.063 s |
| transformer T2->T1 | 8.557 GB in 0.004 s | 8.557 GB in 0.005 s |
| **encode->denoise reversal** | **278.72 s** | **22.85 s / 21.48 s** |
| later reversal | 272.97 s | 268.90 s / 264.41 s |

**Verdict on quality tier.** **fp8 wins on wall clock by 1.79x** (328.6 s mean of two runs
vs 590.1 s), and the transfer costs are
identical - the entire difference is the per-layer sensitivity calibration that
`near_lossless` runs and `fp8` skips. Consistent with C-01 and with the operator's own
production experience. `near_lossless` buys quality, not throughput; spend it deliberately.

**The finding that mattered more.** The gap between those two reversal intervals is 12x,
and it broke a threshold. `gb_thrash.lapse_s` had been set to 30 s - a reasoned guess at
"faster than any pipeline legitimately needs". Against real data that guess is **wrong for
the fp8 path**: fp8's legitimate encode->denoise bounce is 22.85 s, *inside* the window, so
a healthy pipeline scored a thrash event (`thrash_events: 1` on the real dataflux row). It
did not declare thrashing only because `threshold=3` requires three, meaning a 3-image fp8
batch would have falsely declared it.

`near_lossless` never came close, because its slow calibration pushes the bounce to 278 s.
**A threshold validated only against the slow path would have shipped broken for the fast
one** - and no synthetic test would have shown it, because the fixture would have used
whatever interval the author already believed.

**Verdict on the constant.** `lapse_s` lowered **30 s -> 10 s**, which is 2.1x below the
fastest measured legitimate reversal (21.48 s). Replaying all three real runs through the
tuned detector now yields **0 thrash events** where fp8 previously scored 1 per run.
`tests/test_gb_thrash.py::test_real_healthy_runs_are_not_flagged` replays the captured
timestamps so this cannot regress, and
`test_genuine_ping_pong_is_still_caught` proves the tighter window did not blind it.
`epoch_s` followed to 200 s, deliberately shorter than the 264-279 s slow-path intervals so
a slow pipeline resets between phases instead of accumulating across a session.

False positives are the worse failure for this detector: one that cries thrashing on healthy
pipelines gets ignored, and is then worth nothing when something is genuinely wrong.

**Also measured.** `shim_decision` recorded `t2_spill` at `fb_phys_used_pct` **97.5-97.7%** -
physical VRAM properly filled before overflow, so **Rule #1 was not violated**. 4752 MB
spilled in one event at 97.7% fill. That is the tiering working as designed.

**Verification.** `dataflux_events(kind="tier_move")` and `dataflux_tier_moves()` carry the
per-move `thrash_events` / `thrash_active` fields added by this work.

**Rollback.** `GB_THRASH_LAPSE_S` overrides the constant without a code change.

---

## C-11 — DAMON was compiled, unread, and behind a 0400 wall

**Applicability signals.** You want to know which host pages are cold and are about to write
a heuristic for it. Or: a documented sysfs path does not exist and you are about to conclude
the feature is missing.

**What was found (2026-08-21/22).** `kernel_inference` compiles `CONFIG_DAMON`,
`DAMON_VADDR`, `DAMON_PADDR`, `DAMON_SYSFS` and `DAMON_STAT`, deliberately declining the
canned `DAMON_RECLAIM` / `DAMON_LRU_SORT` schemes in favour of runtime flexibility. That
flexibility was never exercised: nothing read it, while tier placement guessed.

**Two things the plan had wrong, both found only by touching the real box.**

1. **The path.** `/sys/kernel/mm/damon/stat/` does not exist. `DAMON_STAT` exposes itself as
   *module parameters*: `/sys/module/damon_stat/parameters/{enabled,
   memory_idle_ms_percentiles,estimated_memory_bandwidth,aggr_interval_us}`. Reading the
   documented-but-wrong path would have reported "DAMON not available" on a kernel where it
   was running fine.
2. **The permission.** All four are mode **0400, root-only**. An unprivileged tiering layer
   cannot read them at all.

**What was done.** `gb_damon.py` parses the parameters; `gb_supervisor` (already root) polls
it each tick and republishes a summary to `/var/lib/greenboost/damon_cold` at 0644 - the same
publish pattern `_RamMonitor` and `_VramMonitor` already use for `ram_pressure` /
`vram_pressure`. `gb_tiering.host_cold_status()` reads that. Running the tiering layer as
root, or shelling to `sudo`, would both have been worse for a read-only telemetry signal.

**Reading the data.** `memory_idle_ms_percentiles` is 101 values, P0..P100, of idle time in
ms. **A negative value means the region is being actively accessed** and the magnitude is how
long it has been hot - it is not idle time. Getting that backwards would report the hottest
memory on the box as its coldest.

**Result, live on this box after a full GreenBoost reinstall:**

```
hot_pct=33.7            idle_pct=66.3
cold_pct_above_200000ms=36.6
cold_pct_above_400000ms=18.8
cold_pct_above_800000ms=11.9
idle_p50_ms=200000      idle_p90_ms=1800000     max_idle_ms=1800000
hottest_ms=-12000000    est_bandwidth_bps=129493114
aggr_interval_us=200000000
```

**~12% of host RAM had been idle for over 13 minutes, with a 30-minute tail**, while
placement had no measured input at all. An earlier sample the same evening, on a quieter box,
read 20.8% hot / 79.2% idle with an 800 s maximum - the distribution moves a lot, which is
itself the argument for sampling it rather than assuming it.

**Verdict.** **Adopt, observational only.** Nothing consumes the verdict for a placement
decision yet, and `gb_damon` deliberately defines no default "cold" threshold -
`cold_pct_above(ms)` makes the caller state the line at the call site, because picking it is
a judgment call that should not hide inside a parser. A test asserts no default exists.

**Verified end-to-end**, not by unit tests: the operator's full reinstall deployed the new
modules from the repo, the root supervisor sampled the live kernel, wrote the file at
00:01:45, and the unprivileged consumer read every field back correctly.

**Also caught, by the project's own gate.** `check_dataflux_coverage` blocked the change
because `kind="damon_cold"` was emitted without a `KindSpec` in `gb_dataflux_kinds.py`. Worth
noting as a case of a repo gate doing exactly its job.

**Rollback.** Delete the published file and remove the `_DamonMonitor` poll from `_tick`;
the consumer already returns `{'available': False}` when the file is absent.

---

## C-12 — "dracut failed" was 6 dead kernels, and the fix it suggested was the command that failed

**Applicability signals.** An installer reports `initramfs regeneration failed`. The
remediation it prints is a regenerate-everything command. Running that command produces a wall
of `libkmod: ERROR ... .ko.zst: No such file or directory` and
`dracut[F]: image generation failed for kernel '<old>'`.

**What happened (2026-08-22).** `greenboost_setup.sh` warned twice that "the boot image may
still hold an old greenboost.ko (run: `sudo dracut --force --regenerate-all`)". Running that
by hand failed for **six** kernels: 7.0.0-14, -15, -22, -27, -28, -29.

**Mechanism.** This box has **9 kernels under `/lib/modules` and 2 with an actual initrd**
(`7.0.0-30-generic`, `7.1.9-hyphaed`). The other seven are half-removed: module tree present,
boot image gone. For those, dracut falls back to a Boot Loader Spec path under the ESP,
`/boot/efi/<machine-id>/<kver>/`, which does not exist on this machine, and fails.
`--regenerate-all` returns non-zero if *any* kernel fails, so six dead kernels turned a
**successful** regeneration of the running kernel into a failure warning.

**What was NOT wrong.** Nothing was broken. `/boot/initrd.img-7.1.9-hyphaed` regenerated
correctly at 00:23:27, `greenboost` appears **0 times** inside it (the exclusion works), module
v3.4 was loaded, and T3 was up with its 73 GB backing file. The `libkmod` noise is stale
`modules.dep` entries for purged kernels , cosmetic.

**Three defects, all in the reporting rather than the mechanism.**

1. **All-or-nothing exit status.** One ghost kernel fails the whole step.
2. **The remediation was the failing command.** An operator following the warning reproduces
   the failure exactly, and reasonably concludes something is badly wrong.
3. **Nothing verified the thing that matters.** No check that the new image is free of a stale
   `greenboost.ko` , which is precisely the C-05 incident (v3.4 built, v3.2 booted, T3 silently
   disabled). A regeneration can "succeed" and still bundle the old module.

**What was done.** `gb_initramfs_refresh` rewritten:

- enumerates kernels from **boot images**, not from `/lib/modules`, so ghosts are skipped
  rather than attempted (2 targeted here instead of 9);
- regenerates the **running kernel first** and lets only that decide pass/fail; other kernels
  are best-effort and reported separately;
- `gb_initramfs_retry_cmd` emits a **targeted** command , `dracut --force --kver 7.1.9-hyphaed`
  , which actually works, per generator;
- `gb_initramfs_verify_clean` inspects the resulting image and reports **clean / STALE /
  uninspectable**. Uninspectable is never reported as clean, because a check that cannot see
  is not a check.

Verify-then-report is the discipline borrowed from `nvidia-installer` (GPLv2 , **pattern only,
no code taken**; see `../nvidia-sources/study/LICENSES.md`).

**Verified against the real box**, unprivileged: generator correctly detected as `dracut`;
target list is exactly `{7.0.0-30-generic, 7.1.9-hyphaed}`; retry command is targeted;
`verify_clean` returns 2 (uninspectable, as expected without root to read
`/boot/initrd.img-*`) rather than falsely 0. `tests/test_initramfs_refresh.py` asserts all of
this against the machine's real `/boot` and `/lib/modules` , a mock built on the same wrong
assumption would have passed.

**Worth knowing.** `initramfs-tools` is **not installed** here; only `dracut 110-11`. The
installer's generator detection was right, and it installs exclusions for both toolchains
anyway.

**Rollback.** The exclusion configs are unchanged; only the refresh/report path moved. Reverting
restores the old behaviour, warnings and all.

---

## C-13 — a verification step aborted the install it was meant to protect

**Applicability signals.** An installer running under `set -e` aborts immediately after a step
that clearly succeeded. The last thing printed is a success line; the verdict line that should
follow is simply absent.

**What happened (2026-08-22).** The C-12 rewrite added `gb_initramfs_verify_clean`, which
returns non-zero as a **normal signal**: `1` = stale `greenboost.ko` in the image, `2` = could
not inspect. It was called like this:

```bash
gb_initramfs_verify_clean "$running"
case $? in
```

`greenboost_setup.sh` runs under `set -euo pipefail` (line 35). A **bare** command is not a
tested context, so `set -e` treats any non-zero return as fatal. `verify_clean` returned 2
(the image is root-readable only, and this ran before the check could read it), and the install
died:

```
✓ initramfs regenerated for 7.1.9-hyphaed (dracut)
✓ initramfs regenerated for 1 other kernel(s)
⚠ Install aborted (exit 1) , restoring pre-install runtime state…
```

The two lines above the abort are the C-12 fix working perfectly. The verdict line never
printed, which is the tell: the abort happened exactly where the verdict belonged.

**What it cost.** Nothing durable. The installer's own recovery restored the pre-install runtime
state: module v3.4 reloaded, `/dev/greenboost` present, T3 up with its 73 GB backing file,
supervisor and a2a active, 83 Python modules deployed, DAMON still publishing. **The abort was
loud and harmless** , which is the best failure mode available, and credit belongs to the
installer's rollback path, not to the code that broke.

**Why the tests missed it.** Every helper had a passing test. `gb_initramfs_verify_clean`
returning 2 was *asserted* as correct behaviour. What no test did was run the composed
`gb_initramfs_refresh` **under the shell options the installer actually uses**. The unit tests
ran under a default `bash -c`, where a non-zero return is inert.

This is the synthetic-test failure mode in its purest form: the parts were verified, the whole
was not, and the difference between the two was one `set -e`.

**Fixes.**

1. `gb_initramfs_verify_clean "$running" || vrc=$?` , consume the status in a tested context.
2. `gb_initramfs_refresh` ends with an explicit `return 0`. **A reporting step must never decide
   whether an install succeeded.** An unreadable boot image, or a failed regeneration of some
   unrelated kernel, is information, not a verdict.
3. `gb_initramfs_kernels` ends with `return 0` , its status was otherwise the last
   `[[ -d ... ]] && printf`, false whenever the final candidate lacked a module tree.

**Verification.** `tests/test_initramfs_refresh.py` now runs the real `gb_initramfs_refresh`
under a literal `set -euo pipefail`, asserts `REFRESH_RC=0`, asserts a verification verdict is
always printed (the line whose absence marked the abort), and asserts it survives a *failing*
regeneration. Also asserts both functions end in an explicit `return 0`.

**The general rule.** When adding a step to a script with `set -e`, run the composed step under
the script's own `set` options before shipping. Any helper that returns non-zero as a signal
rather than as an error must be called in a tested context , `if`, `||`, `&&`, or `while` ,
never bare.

---

## C-14 — the prefix metric said 100%; the prefix was 9.1%

**Applicability signals.** A governed metric whose value is derived from a boolean. Any
"share of X that did Y" computed by counting events rather than measuring the thing named.
Also: a compaction that feels expensive while the telemetry says it went fine.

**Mechanism.** `agent_compaction_prefix_kept_pct` never measured a prefix. It counted how
many compaction events had `head_kept > 0` and reported that proportion as a percentage of
prefix kept. Those are different quantities, and they only agree when a compaction either
preserves everything or destroys everything. Real compactions sit in between.

**What was done (2026-08-22).** `gb_prefix_guard` was wired into `_compress_context` so a
compaction computes, before it rewrites anything, how much of the previous reusable prefix
survives. Then a real conversation was driven against the served model to make a real
compaction happen: `Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS` on `127.0.0.1:11369`, 11 turns,
749 s of real decode, `max_tokens` 130, no tools. The compaction is the same call `/compact`
makes (`terminal/commands.py:781`).

**Result.** One real compaction, 22 messages in, 12 out.

| Signal | Value | Reading |
|---|---|---|
| `head_kept` | 2 | the pinned head survived , what the old proxy looked at |
| **old proxy would report** | **100.0%** | 1 of 1 compaction kept a head |
| **measured `prefix_kept_pct`** | **9.1%** | 2 of 22 chunks actually survived |
| `tokens_lost` | **1170** | of 1379 , tokens the cache held and must now be re-prefilled |
| `chars_per_token` | 3.857 | calibrated from 11 real `usage.prompt_tokens` samples |

The proxy was wrong by an order of magnitude, in the flattering direction, on the very
first real compaction measured. It is not a conservative approximation of the right
number; on this shape it is the opposite of it.

An independent recomputation from the pre- and post- message lists reproduced the emitted
event exactly (9.1%, 2/22 chunks, 1170 tokens), so the number is not the emitter agreeing
with itself.

**Verdict.** **Adopt the measurement; keep the proxy only for events that predate it.**
`_res_agent_compaction_prefix_kept_pct` now prefers `prefix_kept_pct` when present, falls
back to the `head_kept` proxy otherwise, and says which it used in `raw_source` , a reader
must be able to tell a measurement from an estimate without reading the resolver.

Two things this does NOT establish. It does not show compaction got better , the 9.1% is
what compaction has always been doing on this shape; it was simply invisible. And a single
compaction is not a distribution: `BROKE_PREFIX_PCT = 50.0` is still a structural argument
rather than a measured threshold, and stays labelled provisional until enough compactions
exist to derive it.

**Also landed in the same pass.** `critic_report` now evaluates every `gb_semantics`
segment and folds matching ones into its recommendations, worst-severity first. Before,
`dataflux_critic` diagnosed incidents only and this violation appeared in no
recommendation at all , C-09's "half-instrumented" observation. Confirmed after the run:
`[semantics:violation] agent_compaction_broke_prefix` now leads the list.

**Verification.**

```bash
python3 -c "import gb_semantics as S; print(S.resolve('agent_compaction_prefix_kept_pct'))"
# value 9.1 · basis measured · tokens_lost 1170
python3 -c "import gb_dataflux as d; print([r for r in d.critic_report(days=1)['recommendations'] if 'semantics:' in r])"
```

Regression cover: `tests/test_semantics_agent_metrics.py` (measured-beats-proxy, the op
filter, the basis-dependent threshold) and `tests/test_gb_dataflux.py` (the bridge, the
null contract, the stdout guard).

**Rollback.** Three independent pieces: drop the `prefix_fields` merge in
`_compress_context` and events stop carrying the number; the resolver falls back to the
proxy on its own when the field is absent; the semantics block in `critic_report` is a
self-contained `try/except`.

---

## C-15 — the prefix-shift alarm fired on every healthy turn

**Applicability signals.** A telemetry stream where one kind is emitted on essentially
every unit of work and everyone has learned to ignore it. Any "did X change?" check that
fingerprints a growing collection as a single blob. `agent_prefix_shift` warns that
correlate with nothing.

**Mechanism.** `greenboost_cli/core/prefix.py` splits the assembled prompt into six ordered
chunks and reports the first one whose hash moved, because that chunk invalidated
everything after it. Five of those chunks are genuinely atomic. The sixth, `history`, is
the whole conversation, and the call site joined it into one string:

```python
"history": "".join(str(m.get("content", "")) for m in session.messages[:-1]),
```

Appending turn N changes that string, so its fingerprint moved, so the module reported the
prefix as having moved , on a turn where every earlier byte was untouched and the engine
reused all of it. The module's own docstring rules this out explicitly: emitting on the
normal case "would bury the real signal in noise at one event per turn." It was doing
exactly that, and the guard it relied on (skip a change confined to the trailing `user`
chunk) never fired, because `history` sits before `user` in the order.

**What was done (2026-08-22).** Found in real telemetry, not by reading: an 11-turn
conversation driven against the served `Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS` emitted **14
consecutive `agent_prefix_shift` warns, every one `first_changed=history`**, on a
conversation that was a pure append from beginning to end.

`history` is now compared as an **ordered sequence of per-message digests**, and counts as
moved only when the previous messages are not a prefix of the current ones , the same
shared-prefix test as `gb_prefix_guard.common_prefix_len` and as the upstream radix tree
this came from (crosswalk `P5-12`). A plain-string `history` still works unchanged for any
caller that has not switched, so this is not a breaking contract change.

**Result.** Re-measured on the real path, same model, same code path:

| Phase | Turns / events | Before | After |
|---|---|---|---|
| Pure append | 7 real turns | 14 of 14 turns warned | **0 warns** |
| Real compaction | 1 rewrite, 14 -> 12 messages | indistinguishable from the above | **exactly 1 warn** |

The surviving warn is the right one: `first_changed=history`, `stable_prefix_chars=22207`,
`invalidated_chars=1189`. The instrument now speaks once, about the thing that actually
moved the prefix.

**Verdict.** **Adopt.** A per-turn warn on the healthy case is worse than no instrument:
it trains the reader to filter the kind out, which is how a real shift would have been
missed. Note this is not the same defect as C-09's , that one produced a violation from an
event of the wrong kind; this one produced a violation from the right event read at the
wrong granularity. They share a lesson: check the events, not just the verdict.

**Corroboration.** The two real compactions measured that evening, through the independent
`gb_prefix_guard` path (C-14), agree that a compaction is where the prefix actually goes:

| Compaction | messages | `prefix_kept_pct` | `tokens_lost` | `head_kept` |
|---|---|---|---|---|
| 01:42 | 22 -> 12 | 9.1% | 1170 | 2 |
| 02:00 | 14 -> 12 | 14.3% | 327 | 2 |

`head_kept` is 2 in both , the old proxy would have scored both as 100% preserved.

**Verification.**

```bash
# 4+ real turns, then a forced compaction, counting the events that land
python3 -c "import gb_dataflux as d; print(len([e for e in d.read_events(since_hours=1) if e.get('kind')=='agent_prefix_shift']))"
```

Regression cover: `greenboost-cli/tests/test_agent_evolution.py` , append is not a shift,
a rewrite still is, a dropped leading message still is, and the plain-string form still
behaves as before.

**Rollback.** Pass `history` back as a joined string at
`greenboost_cli/core/orchestrator.py`; `prefix.py` accepts both and reverts to the old
behaviour on its own.

---

## C-16 — the NVFP4 GEMM was 6.3x faster and it did not matter, until the quantizer was fused

**Applicability signals.** A quantized kernel with an impressive microbenchmark and no
end-to-end number. A backend that has sat behind a feature flag long enough that nobody
remembers whether it was ever built. Any "the layout is too subtle to derive safely" note.

**Mechanism.** `gb_cutlass` wraps CUTLASS example 79b's sm_120a block-scaled NVFP4xNVFP4
GEMM. It was inert for three separate reasons, discovered in order, each hiding the next:

1. **The extension had never been compiled.** `_COMPILED` was False. The `nvcc` on `PATH` is
   the distro's 12.4, which has no sm_120 target; CUDA 13.3 was installed at
   `/usr/local/cuda-13.3` and simply not selected.
2. **Once compiled, it still would not import** — `libc10.so: cannot open shared object
   file`. The package did `from ._gb_cutlass_C import gemm_nvfp4` *before* importing torch,
   so torch's lib dir was never loaded. A bare `except Exception` swallowed it, leaving
   `_COMPILED` False for a reason indistinguishable from "not built".
3. **The scale-factor layout was unreconciled.** `pack_nvfp4()` emits a flat
   `[MN, ceil(K/16)]` scale array; the GEMM indexes SFA/SFB through
   `Sm1xxBlkScaledConfig::tile_atom_to_shape_SF*`, a K-major swizzled atom addressed in
   *element* granularity with a stride-0 sub-mode of extent `SFVecSize`. The module's own
   header declined to derive this by hand, on the grounds that a wrong guess yields silently
   wrong numerics rather than a compile error.

**What was done (2026-08-22).** All three closed. The third was not solved by deriving the
CuTe convention more carefully — it was solved by not deriving it at all: the extension now
exposes `pack_sfa()`/`pack_sfb()`, which scatter the flat array using **the same layout
object the GEMM is configured with**, sized by `cute::cosize`. The two cannot disagree by
construction, and a future CUTLASS atom change follows automatically.

**Result.** RTX 5070 (sm_120), N=K=4096, CUDA 13.3, torch 2.13, 30 iterations after 5 warmup.

| M | cos vs dequant | cos vs bf16 | bf16 ms | GEMM ms | act pack ms | e2e ms | GEMM | **e2e** |
|---|---|---|---|---|---|---|---|---|
| 1 | 0.999999 | 0.9905 | 0.057 | 0.017 | 0.155 | 0.141 | 3.31x | **0.40x** |
| 16 | 0.999999 | 0.9910 | 0.027 | 0.017 | 0.133 | 0.138 | 1.63x | **0.20x** |
| 512 | 0.999999 | 0.9910 | 0.267 | 0.046 | 0.869 | 0.958 | 5.77x | **0.28x** |
| 2048 | 0.999999 | 0.9910 | 1.039 | 0.164 | 3.740 | 3.846 | 6.34x | **0.27x** |

Read the two cosine columns separately. Against a reference over the *same dequantized
operands* it is 0.999999 — the kernel and the scale-factor layout are correct. Against the
*true bf16* reference it is 0.991, which is NVFP4's own quantization cost, not a bug.

**Verdict.** **Conditional — do not wire the processor.** The GEMM is correct and up to 6.3x
faster than bf16, and end to end the path is a 2.5x-5x **regression** at every shape measured.
Quantizing the activation costs 0.13-3.74 ms against a 0.017-0.164 ms GEMM, because
`pack_nvfp4` rounds via a PyTorch `argmin` over the 8-entry E2M1 table — roughly 8x the memory
traffic of a plain read. Weights are packed once offline and are not the problem; activations
are packed on every forward and are.

`build_cutlass_nvfp4_processor()` therefore still returns `None`, but the reason has changed
from "the layout is unknown" to "the layout is known and the surrounding path is too slow to
use it". The next step is a fused CUDA activation quantizer — amax, E2M1 encode and
scale-factor scatter in one pass — which is P4-03's territory.

This does not overturn **C-01** (fp8 beat NVFP4 on this hardware on speed and quality); it
explains part of it and sharpens the rest. C-01's speed half now has a mechanism: the GEMM was
never the bottleneck. Its quality half stands independently — 0.991 against bf16 is below the
fp8 floor, so even a fast NVFP4 path would need the model-level gate (`niah_certify`,
`smoke_gate`) before routing production traffic. `available()` still requires
`GB_CUTLASS_ENABLE=1` on top of a successful build, and a test asserts it.

**Method note.** The impressive number and the useful number were different numbers. A GEMM
benchmark that packs its operands *outside* the timed region measures a kernel; a forward pass
does not get to do that. The bench now reports both columns side by side so the gap cannot be
read past.

**Verification.**

```bash
CUDA_HOME=/usr/local/cuda-13.3 PATH=/usr/local/cuda-13.3/bin:$PATH \
  GB_CUTLASS_PATH=~/Dev/greenboost_all/nvidia-sources/cutlass \
  python3 third_party/gb_cutlass/setup.py build_ext --inplace
GB_CUTLASS_ENABLE=1 python3 tests/bench/bench_cutlass_nvfp4.py
```

Regression cover: `tests/test_gb_cutlass_pack.py` — the format layer runs anywhere; the SF
layout and GEMM tests run only with the extension built on sm_120, and were confirmed to RUN
rather than skip (11 passed, 0 skipped). Full suite 2688 passed, 1 skipped.

**Rollback.** Delete the built `.so`; `_COMPILED` returns to False and every path reverts to
the gemlite/scaled_mm fallback. Nothing in the default configuration reads any of this, since
`GB_CUTLASS_ENABLE` is unset.

**Operational note — a GreenBoost reinstall silently un-builds this.** Confirmed 2026-08-22:
the installer's purge removes the compiled extension, and because it is opt-in and never built
by `make install`, nothing rebuilds it. `_COMPILED` goes False, `available()` goes False, and
every routed layer falls back to gemlite without an error, a warning, or a log line — the same
shape as C-04 (a fresh install does not reload the kernel module) and C-05 (a stale initrd
silently disables T3). If you are measuring NVFP4 after any reinstall, check
`gb_cutlass._COMPILED` before trusting a number, and rebuild with the command in
`tests/bench/bench_cutlass_nvfp4.py`'s docstring.

**Resolution, same day — the fused quantizer, and the verdict flips.** The blocker named above
was built rather than filed: `quantize_act_nvfp4()` does block absmax, UE4M3 scale encode, E2M1
rounding, nibble packing and the scale-factor scatter in ONE pass over the activation, one
thread per 16-element block, using CUTLASS's own numeric conversions rather than
reimplementations. Same shapes, same box:

| M | bf16 ms | PyTorch e2e | **fused e2e** | fused vs bf16 | cos vs bf16 | cos vs PyTorch path |
|---|---|---|---|---|---|---|
| 1 | 0.023 | 0.142 | **0.023** | 0.99x | 0.9904 | 0.99978 |
| 16 | 0.027 | 0.143 | **0.023** | 1.20x | 0.9910 | 0.99979 |
| 512 | 0.267 | 0.926 | **0.068** | 3.89x | 0.9910 | 0.99975 |
| 2048 | 1.037 | 3.924 | **0.240** | 4.64x | 0.9910 | 0.99975 |

Activation quantization at M=2048 went 3.740 ms -> ~0.076 ms, and the whole path from a 2.5x-5x
regression to a **4.6x speedup**. It agrees with the independent PyTorch implementation of the
same format to 0.9998, which is the real check on both.

**Revised verdict.** The *speed* objection is closed; the *quality* one is not. NVFP4 still
measures 0.991 against true bf16, below the fp8 floor, so
`build_cutlass_nvfp4_processor()` remains `None` pending `niah_certify` / `smoke_gate` on a real
model — a microbenchmark cannot grant that. What changed is which question is open: it is no
longer "is this fast enough to bother", it is "is 4-bit good enough here", and C-01 already
answers that with "not on this hardware" for the fp8 comparison.

**Method note, worth more than the kernel.** The first measurement said "don't bother" and was
right about the number and wrong about the conclusion. The regression was not NVFP4 being
unsuitable; it was one avoidable implementation detail — an argmin over an 8-entry table in
PyTorch — sitting in the hot path. A verdict of "reject" is only as good as the worst component
in the thing measured, so name the component before rejecting the idea.

---

## C-17 — the compaction head was counted in messages, so it bought 9% of the prefix

**Applicability signals.** A budget expressed in items when the items vary by orders of
magnitude. A "keep the first N" rule where N is a count. Any preserved-prefix number that is
stable across very different conversations — that stability is the tell, not the reassurance.

**Mechanism.** `_compress_context` pins a head, compacts a middle, keeps a tail. The head is
what makes the served prompt's leading tokens byte-identical turn to turn, and the engine can
reuse KV only up to the first byte that changed. `_HEAD_KEEP` was **2 messages**.

A message is not a unit of size. A one-line user turn and a 40 KB Bash result are both "one
message", and on this box's own recorded tool mix Bash was 102 of 124 calls. Pinning two of
them pins whatever they happened to weigh — which is why the two live compactions measured on
2026-08-22 kept `head_kept=2` both times and preserved **9.1%** and **14.3%** of the prefix,
losing 1497 tokens between them. The count was constant; the share it bought was not, because a
count cannot control a token budget.

Same class of error the repo already has a rule against — `checks/check_hardware_literals.py`
exists because a constant chosen by reasoning rather than measurement drifts away from the
thing it was supposed to track.

**What was done (2026-08-22).** The head became a TOKEN budget (`_head_span`), floored at the
old count of 2 so it can only ever pin more, capped so a middle always remains to compact, and
capped again so a single huge tool result cannot swallow the budget.

**Result.** A/B over the real `_compress_context` scored with the real `gb_prefix_guard`. The
old-behaviour arm reproduces **9.1%** exactly — the same number the live compaction produced
that day, which is why the rest of the table is trusted:

| `GB_HEAD_TOKEN_FRACTION` | prefix kept | window freed | msg tokens left |
|---|---|---|---|
| 0.00 (old) | 9.1% | 46.3% | 6855 |
| **0.10 (new default)** | **31.8%** | **34.1%** | **8413** |
| 0.25 | 45.5% | 18.5% | 10404 |
| 0.40 | 45.5% | 18.5% | 10404 |

**The best prefix number is the wrong default, and that is the finding.** 0.25 preserves the
most prefix and leaves 10404 message tokens. This box serves at ctx 24576 and spends ~13000 on
the system prompt plus MCP tool schemas, leaving ~11576 for messages — so 0.25 lands at 90% of
budget and the session re-compacts almost immediately. A compaction that frees nothing is worse
than the prefix it saved. 0.10 takes 3.5x the old prefix while still freeing a third of the
window.

**What the prefix is worth**, measured separately on the served model through gb-synapse
(`gb_bench_turn.py --edit-at`, Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS, ctx 24576, q4_0 KV):

| turn | reused tokens | new tokens | prompt ms | wall s |
|---|---|---|---|---|
| 3 (normal) | 1586 | 28 | 1336 | 4.629 |
| **4 (prefix rewritten)** | **1050** | **592** | **3952** | **7.313** |
| 5 (normal) | 1638 | 28 | 1339 | 4.633 |

A rewrite tripled prompt time and cost **+58% wall** on a 1.6k-token prompt. The agent's real
prompts carry ~13000 tokens before the conversation starts, and the 14-day window has TTFT at
~5.5 s for >=99% reuse against ~165.9 s below 50%.

**Verdict.** **Adopt at 0.10.** Ship the mechanism, not the maximum. The knob stays an env var
(`GB_HEAD_TOKEN_FRACTION`) because the right value is a property of the window and the tool
schema, both of which differ per box — a wider window can afford more, and the way to find out
is to sweep it and read `prefix_kept_pct` back off the `agent_context_edit(op=compact)` event,
not to reason about it.

**Method note.** The measurement that decided this was not the one the change was aimed at.
Prefix-kept alone said 0.25; it took also measuring what compaction FREED to see that 0.25 was
unusable. A single-metric optimum is an optimum of that metric, not of the system.

**Verification.**

```bash
gb synapse serve <recipe>                       # gate 4: never a direct engine call
python3 gb_bench_turn.py --turns 6 --filler-tokens 2000 --edit-at 4 --json
gb semantics resolve agent_compaction_prefix_kept_pct --json
```

Regression cover: `greenboost-cli/tests/test_agent_evolution.py` — the floor never drops below
the old count, the budget grows the head, a 40 KB tool result is refused, a middle always
survives, and a garbage env value degrades to the floor. 79 passed; full suites 2723 + 608.

**Rollback.** `GB_HEAD_TOKEN_FRACTION=0` restores the previous behaviour exactly, including the
9.1%. No code change needed.

---

## C-18 — docling killed the served model, because document conversion is GPU work

**Applicability signals.** A served model dying with a CUDA allocation error while nothing
obviously GPU-shaped is running. `server_running: false` with the proxy still up. Any
"preprocessing" step — OCR, document conversion, embedding, image resize — started while a
model holds most of the card.

**Mechanism.** GreenBoost fills VRAM to a governed 85-92% target on purpose: that is Rule #1,
and on this box a 17 GB model on an 11.9 GB card sits at ~86.7% physical fill with the overflow
in T2. The headroom that remains is sized for the engine's own transient allocations, not for a
second CUDA process.

`docling` runs its layout and table models on the GPU. Converting 16 arXiv PDFs took **1234 MiB**
in a `python3.13` process, and the engine then failed allocating dynamic shared memory:

```
cudaFuncAttributeMaxDynamicSharedMemorySize, nbytes_shared_total
```

That error names a *shared-memory* limit, which reads like a kernel-configuration problem and is
not one. It is what an out-of-VRAM condition looks like from inside a launch that needed a
larger dynamic SMEM carve-out than the driver would grant under pressure.

**What was done (2026-08-22).** Nothing deliberate, which is the point — the conversion was
started in the background while the model was serving, on the assumption that PDF conversion is
CPU work. It is not.

**Result.**

| Signal | Value | Reading |
|---|---|---|
| `server_running` | false | the engine died |
| `proxy_running` | true | the proxy survived, so the failure looks like a model bug |
| GPU memory used | 1977 MiB | after the engine exited |
| docling process | 1234 MiB | the second tenant |
| GPU util / temp | 1% / 50 C | not throttling, not busy — the card was simply taken |

Nothing was lost: the model file, the recipe and the T2/T3 pools were untouched, and the
conversions completed. The cost was a re-serve and one confusing error message.

**Verdict.** **Operational rule: on a single-GPU box, treat document conversion as a GPU tenant
and do not run it against a served model.** Either convert before serving, convert after
stopping, or pin docling to CPU. This generalises past docling — embedding models, OCR, image
pipelines and `nvidia-smi`-invisible torch processes all take the same headroom Rule #1
deliberately leaves thin.

**Method note.** The instinct on seeing that error was to suspect the change under test — a
compaction-head change that had just landed. Real telemetry named the actual tenant in one
command (`nvidia-smi --query-compute-apps`), and the change was uninvolved. That is the C-03
lesson again, from a new direction: check what is actually holding the resource before blaming
the thing you were working on.

**Verification.**

```bash
nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv
gb synapse status          # server_running vs proxy_running distinguishes engine death
```

**Rollback.** Re-serve. `gb synapse serve <model> --recipe <name>.yaml` — note the recipe
argument needs its `.yaml` extension; without it the resolver looks for an extensionless path
and reports "No such file or directory" for a recipe that is present.

---

## C-19 — "67% of prefill is recurrent replay" was a constant divided by a total

**Applicability signals.** A ratio whose denominator is a measurement and whose numerator is an
estimate. A "share of X" that stays suspiciously stable across very different workloads. Any
field named `*_est` being read as though it were `*_measured`. A plan whose premise rests on one
number nobody swept.

**Mechanism.** `gb_bench_turn.py` splits a turn's prefill into "real prefill" (tokens the engine
has never seen) and "recurrent replay" (re-running the 48 Gated DeltaNet layers over the whole
prompt, which the module's own docstring says this hybrid pays on every turn even at a 99.9% KV
hit rate). The engine reports one `prompt_ms` and never breaks it down, so the split is derived.

It is derived like this: `real_prefill_ms_est` is a **constant** — 443.8 in every run on record —
and `replay_ms_est` is `prompt_ms - 443.8`. So `replay / prompt_ms` is not a measurement of
replay. It is arithmetic on one number, and it will always look like a large share whenever
`prompt_ms` is large.

A governed metric `recurrent_replay_share` was built on top of it on 2026-08-22 and reported
**66.7%**, and crosswalk `Q7-01` — sparse recurrent checkpointing, the highest-value row in the
second study — was scoped to recover it.

**What was done (2026-08-22).** The plan itself said "governed metric first, mechanism second",
and the metric was swept before anything was built on it. Two sweeps, through gb-synapse on the
served model.

**Result — prompt length.** Warm turns, `--filler-tokens` 500 / 2000 / 6000:

| prompt tokens | prompt_ms | replay_est | real_prefill_est |
|---|---|---|---|
| 489 | 1273.1 | 829.3 | 443.8 |
| 1614 | 1279.7 | 835.9 | 443.8 |
| 4620 | 1283.6 | 839.8 | 443.8 |

**A 9.4x longer prompt cost 0.8% more.** Whole-prompt recurrent replay would scale nearly
linearly. `real_prefill_est` is byte-identical in all three, which is the tell.

**Result — after a deliberate prefix invalidation** (`--edit-at`), where replay should appear if
anywhere:

| prompt tokens | reused | new | prompt_ms |
|---|---|---|---|
| 517 | 423 | 94 | 1336.0 |
| 1642 | 1050 | 592 | 3767.1 |
| 4648 | 4056 | 592 | 3797.2 |

Cost tracks **new** tokens, not total length: 4056 reused and 592 new costs the same as 1050
reused and 592 new. The engine reprocesses the changed suffix and nothing else.

**Verdict.** **There is no whole-prompt recurrent replay on this engine.** The metric was
withdrawn the same day it shipped, and `Q7-01`'s premise with it. Leaving a disproven number
answerable would be worse than never having had it, so `recurrent_replay_share` is deregistered
and a test asserts it no longer resolves.

**What survives, and it is better.** The same sweeps expose a real cost the replay story was
hiding. `prompt_ms` is ~1.3 s **fixed**: unchanged across a 9.4x prompt-length range AND across
a 16x output-length range (`max_tokens` 8/32/128 → 1286/1307/1305 ms). A linear fit over the
edit data gives ~4.4 ms per new token plus ~1.15 s of constant. On an 8-token reply that is 1.29 s
of a 2.96 s turn — **44% of the wall clock before the first token**, and an agent's turns are
mostly short tool calls. Neither a smaller context nor a shorter reply touches it. It is setup,
and setup can be cut. Now governed as `warm_prefill_fixed_ms` with a
`warm_prefill_dominates_turn` segment, and opened as crosswalk `Q7-04`.

**Method note.** This is C-09's failure with the sign flipped. There, a governed violation was
read into a casebook case without checking the events under it. Here, a derived field was read
into a *plan* without sweeping it. Both passed every test, because neither was wrong as code —
`replay_ms_est` computes exactly what it says. The error was in the reading, and the only thing
that catches that is varying an input and seeing whether the number moves the way the story
requires. Three runs, about four minutes.

The plan's own sequencing is what saved it: had "metric first" not been step 3, the checkpointing
mechanism would have been built first and would have measured no improvement, because there was
nothing to improve.

**Verification.**

```bash
gb synapse serve <model> --recipe <name>.yaml
for f in 500 2000 6000; do
  python3 gb_bench_turn.py --turns 4 --filler-tokens $f --json --no-emit; done
gb semantics resolve warm_prefill_fixed_ms --json
```

Regression cover: `tests/test_semantics_warm_prefill.py` (9 passed), including an assertion that
the withdrawn metric no longer resolves.

**Rollback.** N/A — a metric was removed and replaced. `Q7-01` is rescoped, not reverted; no
mechanism was built on the false premise.

---

## C-20 — a real agent session costs 23 ms per missed prompt token, 5x what the microbenchmark said

**Applicability signals.** A microbenchmark that looks healthy while the real workload feels
slow. Any per-token cost measured at a prompt size the product does not actually run at. TTFT
complaints on a box whose decode rate looks fine.

**Mechanism.** Nine turns of a real `greenboost-cli` session on 2026-08-22 (an agentic
build task against `ai-forge`), served through gb-synapse on
`Qwen3.8-27B-Cold-Fusion-MTP-IQ4_XS` at ctx 24576. TTFT is almost entirely
`engine_prompt_ms` — the client and the proxy are not where the time goes — and it scales with
how much of the prompt the cache missed.

**Result.** Per turn, ordered in time. `total` and `missed` are derived from `reused_tokens`
and `hit_pct`:

| hit% | reused | total~ | missed~ | engine_ms | ms/missed token |
|---|---|---|---|---|---|
| 0.0 | 0 | — | — | 106,986 | — (cold start) |
| 99.5 | 5,827 | 5,856 | 29 | 2,732 | 93.3 |
| 59.5 | 5,884 | 9,889 | 4,005 | 78,194 | 19.5 |
| 85.1 | 9,953 | 11,696 | 1,743 | 37,568 | 21.6 |
| 92.6 | 11,767 | 12,707 | 940 | 20,555 | 21.9 |
| 97.5 | 12,787 | 13,115 | 328 | 8,710 | 26.6 |
| 98.0 | 13,167 | 13,436 | 269 | 7,120 | 26.5 |
| 95.2 | 13,479 | 14,159 | 680 | 16,361 | 24.1 |
| 79.0 | 14,217 | 17,996 | 3,779 | 79,217 | 21.0 |

**Median 23.0 ms per missed token.** TTFT median 20.6 s, max **107 s** on the cold first turn.
Decode was 1.7-5.7 tok/s, median 2.6.

**Verdict.** **Prompt-prefix preservation is the dominant agent-performance lever, by an order
of magnitude over anything else measured on this box**, and the arithmetic is simple enough to
carry around: at a realistic 18,000-token agent prompt, **one percentage point of cache miss is
~180 tokens is ~4.1 seconds**. The session's own spread makes the same point — 99.5% hit cost
2.7 s of engine time, 92.6% cost 20.6 s, 79.0% cost 79.2 s.

**The correction this case exists for.** `gb_bench_turn.py` measured ~4.4 ms per new token at a
1.6k-token prompt and ~1.3 s of fixed per-request cost (C-19). Both numbers are correct and
both are misleading about the product: the real agent prompt is 14,000-18,000 tokens, where the
per-token cost is **5x higher** (23 ms) because the model spills to T2 across PCIe at that size,
and the 1.3 s fixed term is noise next to a 20-79 s prefill. A microbenchmark run at a size the
workload never sees will mis-rank every optimisation that depends on size.

`Q7-04` was opened on the strength of that 1.3 s. It stays open — the cost is real — but it is
demoted: it is worth ~1.3 s per turn against a lever worth tens of seconds.

**Method note, and it is a warning about this repo's own instrumentation.** The governed metric
`agent_compaction_prefix_kept_pct` read **28.7% over "10 of 10 compactions"** while this session
ran. Every one of those ten events was written by an A/B *test script* run earlier the same day,
not by the session — the session performed **zero** compactions (all nine of its
`agent_context_edit` events are `op=calibrate`). A synthetic harness emitting into the
production flight recorder made a real metric report a number that described nothing that had
happened. It was caught only by filtering on timestamp and pid. **Benchmarks must not emit into
the same stream operators read**, or the stream stops being evidence.

**Verification.**

```bash
gb semantics resolve prompt_cache_hit_pct --json
python3 - <<'EOF'
import gb_dataflux as d, datetime
CUT = datetime.datetime(2026,8,22,15,15).timestamp()
for e in sorted([x for x in d.read_events(since_hours=6)
                 if x.get("kind")=="prompt_cache" and x["ts"]>=CUT], key=lambda x:x["ts"]):
    print(e["hit_pct"], e["reused_tokens"], e["engine_prompt_ms"])
EOF
```

**Rollback.** N/A — an observation of a real session.

**Fixed the same day.** Three changes, all additive:

1. `gb_dataflux.emit` tags every event `synthetic: true` when `GB_DATAFLUX_SYNTHETIC=1`, so a
   harness opts in once.
2. `gb_semantics` reads through a single `_read_events()` helper that drops tagged events. It has
   **eight** read sites, and the first attempt filtered exactly one of them — filtering seven of
   eight is the same as filtering none, which is why the helper exists rather than eight edits.
3. The queue that started this: an accepted prompt is now either consumed or **reported**.
   `prompt_queue.spill_unconsumed()` persists anything still queued at exit and the CLI prints
   it. The session that lost `"build it inside a folder named pinball_aug22_1530"` would now
   name the file it was saved to.

The ten already-written events are **not** retroactively tagged. Rewriting the log to make a
metric look right is a worse failure than the metric being wrong for two days, so
`agent_compaction_prefix_kept_pct` reads 28.7% from test data until they age out of the window.
It is recorded here rather than repaired quietly.

---

## C-21 — the stale-module check matched its own exclusion module's name

**Applicability signals.** A warning that fires on every run of the thing that is supposed to
prevent it. Any `grep <product-name>` over an artifact the product also writes tooling into. A
check whose true-positive case is serious enough that crying wolf is expensive.

**Mechanism.** `gb_initramfs_verify_clean()` answers one question: is `greenboost.ko` in the
boot image? A stale copy there loads instead of the freshly built module and silently disables
T3, because `/var` is not mounted that early (C-05). The check was:

```bash
grep -q "greenboost" <<<"$listing" && return 1
```

The bare product name. But the *exclusion machinery* is itself named after the product —
`/usr/lib/dracut/modules.d/99greenboost-exclude/`, `99-greenboost-exclude.conf`,
`zz-greenboost-exclude` — and dracut records the modules it installed inside the image. So the
successful exclusion put the string "greenboost" into the listing, and the check read that as
the failure it was designed to detect.

**What was done (2026-08-22).** Anchored on the artifact instead of the word:

```bash
grep -qE '(^|/)greenboost\.ko(\.(gz|xz|zst))?([[:space:]]|$)'
```

**Result.** Against the strings that actually occur in an image:

| listing entry | before | after |
|---|---|---|
| `.../updates/dkms/greenboost.ko` | STALE | STALE ✓ |
| `.../greenboost.ko.xz` | STALE | STALE ✓ |
| `.../dracut/modules.d/99greenboost-exclude/module-setup.sh` | STALE | clean ✓ |
| `etc/dracut.conf.d/99-greenboost-exclude.conf` | STALE | clean ✓ |
| `etc/initramfs-tools/hooks/zz-greenboost-exclude` | STALE | clean ✓ |
| `etc/tmpfiles.d/greenboost-gaming.conf` | STALE | clean ✓ |
| `usr/local/lib/libgreenboost_cuda.so` | STALE | clean ✓ |

**Verdict.** **Fix the check, not the image.** The exclusion was working; the report was wrong.
This is C-13's shape again — a verification step failing what it exists to protect — and the
cost here is subtler than a failed install: the warning it prints is REAL and important when it
is true, and a check that fires on every single install is how a true warning gets trained away.
Two installs on 2026-08-22 printed it; by the second it read as background noise.

**CONFIRMED 2026-08-22.** The owner ran it as root:

```
$ sudo lsinitrd /boot/initrd.img-7.1.9-hyphaed | grep -E 'greenboost\.ko'
$
```

No output. **The boot image does not contain `greenboost.ko`.** The exclusion was working on
every install that reported it had failed, T3 was never at risk, and the repeated
`sudo dracut --force` those warnings prompted was wasted work. The false positive is the whole
of the incident.

**Method note.** The temptation was to debug dracut's `omit_drivers`, because the message named
a stale module and dracut is where stale modules come from. Reading the checker first cost two
minutes and was the whole answer. When a check and the thing it checks disagree, the check is
a suspect too.

**Verification.** `tests/test_initramfs_verify_pattern.py` — 12 cases, split into the module
forms that must still be caught and the exclusion machinery that must not be. It also asserts
the pattern is not the bare word, so a future simplification cannot quietly reintroduce it.

**Rollback.** Restore the bare `grep -q "greenboost"`. It never missed a true positive; it
just could not tell one from the exclusion that prevented it.

---

## C-22 — the hardcoded-constant gate was 100% prose, and nothing ran it

**Applicability signals.** A `checks/` script nobody remembers the last green run of. A gate
whose findings are all in comments. Any check that greps source text without knowing which parts
of it are code.

**Mechanism.** `check_hardware_literals.py` exists because a constant chosen by reasoning rather
than measurement drifts away from the thing it was supposed to track — it is the guard behind
several of this casebook's own corrections. It flags `NNN MB` / `NNN GB` literals and tells you
to derive them from `gb_topology.py` instead.

Its comment skip was `stripped.startswith(("#", "//", "*", "/*"))`, which only ever catches the
**first** line of a comment block and no string at all. So a measured figure written into a
docstring continuation, a `KindSpec(doc="...")` string, or a shell `info "..."` message read as
a hardcoded constant.

**Result.** On a clean tree it produced **11 findings, all 11 prose**:

| where | what it flagged |
|---|---|
| `gb_dataflux_kinds.py:154,521` | measured figures inside `doc=` strings |
| `gb_synapse.py:5498-5806` | measured figures inside comment blocks |
| `greenboost_setup.sh:2817` | `info "Owner-workstation preset applied (... RTX 5070 12GB ...)"` |
| `greenboost_setup.sh:3662,3670` | the usage and error text of `t3-memory <size>` |

And it **exited 1 on every run** while **no test in the suite invoked it**, so it had been
failing unnoticed.

**What was done (2026-08-22).** `_strip_non_code()` blanks string and comment CONTENT before
matching, preserving line numbering so findings still point at the right line. Python is
tokenized, so that half is exact; shell and C get a quote-stripping heuristic, which is enough
to drop an `info "..."` message and never removes a bare literal. A file that will not tokenize
falls back to the heuristic rather than being silently skipped.

Repo now reports **0 findings, exit 0**, and `tests/test_check_hardware_literals.py` pins both
halves: real literals still flagged (`cap_mb = 12227MB`, `GB_NVME_POOL=114GB`), prose ignored,
line numbering preserved, and the repo-wide run asserted clean so it cannot rot unobserved again.

**Verdict.** **Fix the check, and wire it to the suite.** The second half matters more than the
first. A gate that is not executed by anything is not a gate, and this one had drifted so far
that its entire output was noise — which is the state in which a real hardcoded constant walks
straight through.

**Note on what was NOT done.** The obvious move was to add all 11 to
`checks/allowlists/hardware.txt`, which is what the check's own remediation text suggests. That
would have been wrong twice over: they are not sanctioned constants, they are not constants at
all; and allowlist entries are keyed by `path:line`, so eleven entries pointing at prose would
rot the moment anyone edited a comment above them.

**Method note.** This is C-21 an hour later, in a different file: a checker and the thing it
checks disagreed, and the checker was the one at fault. Both were found by reading the check
before debugging the subject. Two for two.

**Verification.**

```bash
python3 checks/check_hardware_literals.py; echo $?      # 0 findings, exit 0
python3 -m pytest tests/test_check_hardware_literals.py -q
```

**Rollback.** Delete `_strip_non_code` and restore the `startswith` test. The gate returns to
11 false positives and exit 1.

---

## C-23 — fp8 scaled_mm vs gemlite: the answer is batch size, not shape

**Applicability signals.** A backend flip that has been "pending a microbench" long enough that
nobody remembers whether the bench exists. Any routing policy keyed on layer shape alone.

**Mechanism.** `gb_kernel_backends._auto_policy()` ships `gemlite` for every layer and says why:

> "The flip to route fp8 GEMM-shaped layers to `scaled_mm` lives here and is intentionally
> disabled until the Stage-1 microbench proves the win on this hardware (owner rule: measured
> wins only)."

**The Stage-1 microbench did not exist.** The decision could not be taken either way, so the
default stood by default rather than by evidence. Written as
`tests/bench/bench_fp8_backends.py`.

**Result.** RTX 5070 (sm_120), bf16 activations, fp8 e4m3 weight-only, CUDA-event timed,
30 iterations after 10 warmup. `vs gemlite` > 1 means `scaled_mm` is faster than the incumbent.

| in | out | M | bf16 ms | gemlite ms | scaled_mm ms | vs gemlite | cosine |
|---|---|---|---|---|---|---|---|
| 4096 | 4096 | 1 | 0.056 | 0.054 | 0.049 | **1.10x** | 0.999308 |
| 4096 | 4096 | 16 | 0.028 | 0.062 | 0.046 | **1.34x** | 0.999318 |
| 4096 | 4096 | 512 | 0.267 | 0.320 | 0.194 | **1.65x** | 0.999322 |
| 4096 | 11008 | 1 | 0.147 | 0.074 | 0.112 | 0.66x | 0.999322 |
| 4096 | 11008 | 16 | 0.154 | 0.064 | 0.117 | 0.55x | 0.999325 |
| 4096 | 11008 | 512 | 0.701 | 0.827 | 0.444 | **1.86x** | 0.999323 |
| 11008 | 4096 | 1 | 0.147 | 0.074 | 0.081 | 0.91x | 0.999332 |
| 11008 | 4096 | 16 | 0.157 | 0.065 | 0.083 | 0.78x | 0.999320 |
| 11008 | 4096 | 512 | 0.755 | 0.846 | 0.507 | **1.67x** | 0.999323 |

Correctness is uniform: cosine 0.9993 against a bf16 reference at every shape, comfortably above
the 0.99 fp8 floor. Numerics are not the deciding factor here; scheduling is.

**Verdict.** **Do not flip `_auto_policy` as written, because the axis it would key on is the
wrong one.** The comment proposes routing "fp8 GEMM-shaped layers (large in/out)" to
`scaled_mm`. But shape is not what separates the wins:

- **At M=512, `scaled_mm` wins everywhere**, 1.65x-1.86x — including the two wide shapes.
- **At M=1 and M=16 on the wide shapes, gemlite wins**, and not marginally: 0.55x-0.78x, so
  routing on shape alone would make those layers up to **1.8x slower**.
- On the square 4096x4096, `scaled_mm` wins at every batch.

The rule the data supports is a **batch threshold**, with shape as a secondary term — and
picking that threshold needs the batch distribution the real diffusion pipeline actually
produces, which a synthetic microbench cannot supply.

**What this does and does not authorise.** It authorises benching `scaled_mm` on the real
pipeline (ai-forge, `GB_ORCH=1`). It does not authorise flipping the policy. C-16 is why: a 6.3x
kernel win there was a 3.5x end-to-end **loss** once per-call cost was counted, and C-20 is the
same lesson from the other side — a microbench at a size the workload never runs at mis-ranks
every optimisation that depends on size. This bench prints that caveat in its own verdict so it
cannot be quoted without it.

**Method note.** The first run of this bench reported "gemlite available: False" and quietly
compared `scaled_mm` against **bf16** — producing a clean-looking "up to 1.90x" that answered a
question `_auto_policy` never asked. gemlite is vendored under `third_party/` and reached via
`gb_quant._ensure_vendored_paths()`; the bench had not added it to `sys.path`. **A benchmark
that cannot construct the incumbent is not a comparison**, and it now says INCONCLUSIVE and
refuses a verdict rather than falling back to a baseline nobody is choosing between.

**Verification.**

```bash
python3 tests/bench/bench_fp8_backends.py            # GPU must be free
python3 tests/bench/bench_fp8_backends.py --json out.json
```

**Rollback.** N/A — a measurement. `_auto_policy` is unchanged and still returns `gemlite`.

---

## Open questions worth a case when answered

- Does GPU↔NVMe P2P DMA actually beat the bounce-buffer path on this box?
  `CONFIG_PCI_P2PDMA` and `CONFIG_IO_URING_ZCRX` are compiled and the path is recorded as
  theoretical. Measure before integrating (crosswalk `P3-02`).
- What is the real thrashing window at module granularity? See C-08.
- Does rotation (random Hadamard) before scaling recover enough int4/NVFP4 quality to
  change C-01's verdict? (crosswalk `P4-03`).
- Do measured GPU access counters and DAMON host-side cold-page evidence agree? Where
  they disagree is the finding (crosswalk `P2-01`, `P3-01`).
- What is the real distribution of `prefix_kept_pct` across compactions on this box? One
  compaction measured 9.1% (C-14). `BROKE_PREFIX_PCT = 50.0` is structural until that
  distribution exists , derive it, do not keep defending it.
- Does the safetensors/torch path (vendored gLLM) have its own formula-vs-measured gap?
  C-07's ~2.9x is llama.cpp-specific by construction and must not be transplanted; the
  torch path needs its own cudaMalloc-interception measurement.
- Is the compute-graph reserve sized against the wrong variable? `_compute_reserve_gb` is
  `max(0.75 GiB, 8% of the device's VRAM)`, which passes the no-reference-box-literal rule
  while scaling with the *card* , but llama.cpp's graph workspace scales with the *model*
  (layers x hidden x ctx x batch). Two cards running the same model at the same ctx need
  the same workspace and get different reserves. One real datapoint exists (a 2176 MB
  buffer against a 978 MB reserve, 2026-08-02, from temporary shim diagnostics) and one
  datapoint is not a formula. Instrument the graph buffer per (model, ctx), sweep ctx, then
  fit , keeping 8% as a floor so the change can never reserve less than today
  (crosswalk `P3-06`).
