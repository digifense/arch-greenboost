# GreenBoost as a resource orchestrator and a resource consumer (SP62-01), 2026-10-11

Scope: this 62 GiB RAM, 12 GiB GPU, 32-thread workstation (host `ncore`). Read-only: `/proc`, `/sys`, `journalctl`, `systemctl show`, `nvidia-smi` queries and the source tree. Nothing was loaded, started, installed or applied. Every number carries a label: **measured** (command output on 2026-10-11 between 09:43 and 09:47 CEST), **read** (source or document) or **inferred** (reasoned, not observed). Companion files: `patches-round2/swap-0001-single-swapfile.patch` (not applied), `privsplit-design.md`, `services-audit.md`, `runtime-audit.md`, `installer-audit-round4.md`, `security-audit.md`, `shim-rt-patches.md`, `../arbiter-clients.md`, and in the trading project `docs/room-architecture/gpu-arbiter.md`, `greenboost-coexistence.md`, `PLAN.md` ("SP51 to SP62").

## 1. The short version

GreenBoost is a small consumer of this machine's RAM today and a large potential one. Its own processes weigh 23 MB (supervisor) and 5 MB (A2A gateway) as measured by their cgroups, and the T2 pinned-RAM tier holds 0 MB right now. What it does hold is policy: it set the machine's swap layout, three of its sysctls, and the Ollama defaults (32k context, keep-alive) that produce the 8.6 GB embedding model on the card.

What it costs in practice. Two swap files at equal priority (8 GB `/swap.img` plus the 24 GB GreenBoost file) is the layout the engine's cgroup swap limit and the desktop notification ran into: swap 31.6 of 32.0 GB (MiB figures: 31648 of 32767) used with 34 GB RAM free earlier today. Separately, a model that should need about 2 to 3 GB for a short embedding window is loaded at a 32k context, takes 8.4 GB of the 12 GB card, is evicted and reloaded about every 90 seconds, and leaves 94 MiB free for the desktop at 09:43.

What is not broken. The supervisor and gateway are idle and well behaved (0 restarts, no reclaim fired since 2026-10-10, no kernel OOM kill attributed to GreenBoost, no GreenBoost process in the kernel's kill list). The kernel module's T2 guard refuses an allocation that would leave under 4 GB available. The privilege split exists as code (`privsplit/`, 541 lines, tests) and is not installed.

The fixes that matter, in order: (1) one swapfile, installer patch ready; (2) stop the supervisor's Loop O/Q from owning `vm.swappiness` and `vm.watermark_scale_factor` (they fight the programme and drift); (3) cap Ollama's server-wide context and keep the installer from writing 32768 for every model; (4) one unload authority with a lease check; (5) extend `privsplit/` rather than build a second root helper.

## 2. What GreenBoost takes from the host, and where

### 2.1 T2: pinned system RAM

| Item | Value | Label | Where |
|---|---|---|---|
| T2 allocated now | 0 MB (0 of 42 GB); `Unevictable` 544 kB, `HugePages_Total` 0 | measured | `/sys/class/greenboost/greenboost/status`, `/proc/meminfo` |
| Module parameters | `virtual_vram_gb=42`, `physical_vram_gb=11`, `safety_reserve_gb=4`, `kv_reserve_mb=704` (880 at 09:44, the orchestrator changes it), `t3_max_gb=73`, `nvme_pool_gb=73`, `nvme_swap_gb=128` (marked DEPRECATED in `hw_info`), `use_hugepages=1`, `idle_cleanup_sec=30` | measured | `/sys/module/greenboost/parameters/*` |
| What a T2 allocation is | `alloc_pages(GFP_KERNEL \| __GFP_ZERO \| __GFP_COMP \| __GFP_NOWARN)` 2 MB pages (`greenboost.c:1506`), user pages pinned `FOLL_LONGTERM` (`:1165`) | read | `greenboost.c` |
| Guard | refuses when `si_mem_available() - size < safety_reserve` (`greenboost.c:1419-1433`); the cap is RAM minus reserve (`:2212`) | read | `greenboost.c` |
| Shrinker | none registered ("we register no shrinkers", `greenboost.c:715`) | read | `greenboost.c` |
| Memcg accounting | no `__GFP_ACCOUNT` anywhere in `greenboost.c` | read (grep), so T2 pages are inferred to be charged to no cgroup | `greenboost.c` |
| Shim pre-registration cap | 25 percent of MemTotal per process, floor 4 GB, overrides `GREENBOOST_T2_POOL_MB`, `GREENBOOST_POOL_PREREG_MB/PCT` (`greenboost_cuda_shim.c:5585-5610`); that is 15.7 GB on this box, per process that loads the shim | read | shim |
| Pool the shim reports | `GREENBOOST_VIRTUAL_VRAM_MB=43008` in the Ollama unit | measured | `ollama.service.d/99-greenboost.conf` |

Why it matters for the budgets. The kernel guard looks at `MemAvailable` only. It does not know about swap fullness, any cgroup limit, the engine's budget or a future `memory.low` for the desktop. If a T2 load runs, up to about 37 GB (status line "T2 available 37299 MB") of unswappable memory can be pinned outside every cgroup, while swap is already full. That is double accounting in the bad direction: the programme's per-class budgets would not see it, and the kernel cannot reclaim it. It does not happen today (T2 is 0) because on this Blackwell card T2 is weights-only and the loaded model sits in VRAM. Label: inferred for the worst case, measured for today's zero.

### 2.2 T3: NVMe store and the swapfile

| Item | Value | Label |
|---|---|---|
| T3 store | `/var/lib/greenboost/t3_store`, 0 bytes, `t3_max_gb=73`, pressure ok | measured |
| Swapfile | `/var/lib/greenboost/swapfile`, 25,769,803,776 bytes (24 GiB), mode 600, mtime 2026-05-04 | measured |
| `/proc/swaps` | `/swap.img` 8,388,604 KiB priority -1; GreenBoost file 25,165,820 KiB priority -1 (both -1) | measured |
| Counters since boot | `pswpout` 83,270,496 pages, `pswpin` 20,484,105, `zswpout` 203,653,435, `zswpwb` 83,213,614, `Zswap` 4.17 GB pool holding 10.2 GB, `oom_kill` 53 | measured |
| zswap | enabled, zstd, `max_pool_percent=20` | measured |

`zswpwb` (83.2 M) is almost equal to `pswpout` (83.3 M): nearly every page that reached disk went through zswap first and was written back from it, so the pool acts as a pass-through to the swap files rather than as a cache that avoids disk (inferred from the two counters). The GreenBoost file is only the spill target; it is not the reason pages go cold.

How the swapfile got there, and why "adequate" never decided anything. The text at `greenboost_setup.sh:105-110` says "when no adequate swap exists" and declares `GB_SWAP_MIN_GB=8` ("minimum existing swap to consider adequate") and `GB_SWAP_MAX_GB=120` ("cap"). Both variables are written once and read nowhere (`grep -n GB_SWAP_MIN_GB\|GB_SWAP_MAX_GB greenboost_setup.sh`: lines 109 and 110 only). The only place that creates the file is `cmd_feed` (`greenboost_setup.sh:10656`, the feeder-side command, lines 10680-10711): it sizes T3 as `max(2 x T1, 16)` GB (T1 = 12 GB here gives 24 GB, which matches the file), checks only the size of its own file (`_cur_swap_gb`), caps at 80 percent of free disk, then runs `fallocate`, `mkswap`, `swapon -p 10` and appends `/var/lib/greenboost/swapfile swap swap defaults,nofail 0 0` to `/etc/fstab`. It never reads `/proc/swaps` for other swap.

Two consequences. First, `/swap.img` (8 GB, Ubuntu's default) did not stop it. Second, the live priority 10 from `swapon -p 10` is lost at the next boot because the fstab line has no `pri=`; both files come back at -1 and the kernel round-robins between them. The owner's request ("only 1 swap file") is therefore a code fix and not a configuration choice. The audit's earlier "equal priority" statement is confirmed: both -1 (measured above). Section 6 and the patch change this.

The uninstall path (`:4999-5006`) removes the file and its fstab line only inside `if [[ -f "$GB_SWAP_FILE" ]]`, so if an owner script deletes the file first (as `ops/owner/29-single-swapfile.sh` does) the fstab line stays and every boot tries to activate a missing file (the `nofail` hides the error). The manifest (`tools/manifest/manifest.json`) records the fstab append as a `line_edit` with `steps: ["cmd_feed:10708"]`, which will shift once the patch lands; regenerate it.

### 2.3 Sysctls it owns

| Key | Installed by | Live | Also changed at run time by | Label |
|---|---|---|---|---|
| `vm.swappiness` | `99-zzz-greenboost.conf` = 10; `95-greenboost-t2.conf` deliberately does not set it | 10 | `gb_orchestrator` Loop O (10) and Loop Q (5 under PSI, back to 10); `tune` also writes it live (`greenboost_setup.sh:7362`); revert resets to 60 (`:4152`) | measured |
| `vm.dirty_ratio` | `99-zzz-greenboost.conf` = 40 | 40 | `tune` (`:7367`), revert resets to 20 | measured |
| `vm.dirty_background_ratio` | `99-zzz-greenboost.conf` = 10 | 10 | Loop Q (5 then 10) | measured |
| `vm.min_free_kbytes` | `95-greenboost-t2.conf` = 1,048,576 | 1,048,576 | nothing | measured |
| `vm.watermark_scale_factor` | `95-greenboost-t2.conf` = 150 | **100** | Loop Q (150 under PSI, then "10" clamped to a 50-step) | measured |
| `vm.compaction_proactiveness` | `95-greenboost-t2.conf` = 20 | not read here | nothing | read |
| THP `enabled` | `tune` writes `always` (`:7359`) | `[always]` | nothing | measured |

Drift, measured in the supervisor journal: `09:32:52 lever=watermark_scale_factor 100->150 ... reason=psi_mem_pressure`, `09:34:21 150->100 ... psi_mem_cleared`. Loop Q asks for 10 on "cleared" (`gb_orchestrator.py:1337`), but `set_watermark_scale_factor` is a stepped lever with range 10 to 300 and step 50 (`gb_control.py:619`), so the restore lands on 100, not on the installed 150 and not on the baseline 150 saved in `/run/greenboost/os_tune_baseline.json` (measured). The machine therefore idles on a value that no file asks for. Loop Q's swappiness 5 under memory pressure is also the wrong direction on this machine: with swap holding cold anonymous pages and the page cache being squeezed, a lower swappiness pushes reclaim onto file pages (inferred from kernel reclaim behaviour; not measured here, to be measured in SP53 before being relied on).

### 2.4 The shim's pool caps

The shim caps T2 overshoot after patch `shim-0005-rt13-pool-cap.patch` (race: charged after allocation at three sites; test with 16 threads and ASan, see `shim-rt-patches.md`). That patch and `shim-0004-rt07-dlsym-versioning.patch` are proposals in `patches-round2/`; whether they are in the installed `libgreenboost_cuda.so` is not verified here. The per-process pre-registration cap (25 percent of RAM, 15.7 GB here) is applied by each process that preloads the shim, including every Ollama runner, so N runners could each register up to that; label inferred from the code path (the "sibling Ollama runner" warning dedupe at `:5612` shows that several runners do load it).

## 3. The actors, with privileges, limits and watchdogs

| Actor | Runs as | Limits (measured by `systemctl show`) | Watchdog and restart | What it does under pressure |
|---|---|---|---|---|
| `greenboost-supervisor` | root, full bounding set including `CAP_SYS_MODULE`, `CAP_SYS_ADMIN` | `MemoryMax`, `MemoryHigh`, `MemorySwapMax` infinity; `OOMScoreAdjust=0`; `OOMPolicy=stop`; no `ProtectKernelTunables` | `Type=notify`, `WatchdogSec=2min` (drop-in `zz-19`), `StartLimitBurst=5/600 s`, `NRestarts=0`; env `GB_ORCH_ACTUATE=1`, `GB_OS_TUNE=1` | VRAM warn/crit logging, Loop E tier demotion (24 events since 2026-10-10), Loops O to S (governor, GPU clocks, power, vm.*), idle reclaim, reaping orphaned serves |
| `greenboost-a2a` (gateway) | root, same capabilities, 127.0.0.1:8790 | all infinity | `Restart=on-failure`, `RestartSec=10`, no watchdog; drop-in hardening `10-hardening.conf` (NoNewPrivileges etc.); `zz-20-actuation.conf` forces `GB_ORCH_ACTUATE=0` (wins over `override.conf`'s 1) | no autonomous action; verbs reachable by callers (see SEC-01 in `security-audit.md`) |
| `greenboost-boot-guard` | root, oneshot | none | `TimeoutStartSec=300` | module load only |
| gb-synapse (`gb_synapse*.py`) | user session (MCP stdio processes, 9 to 24 MB each, up to 6 per agent session) | none | none | serves llama-server on explicit request; takes the lease (`greenboost.synapse.serve`, 60 s wait) |
| Ollama | `ollama` user, `Restart=always`, `RestartSec=3` | all infinity, 6.2 GB cgroup memory now | none | `OLLAMA_MAX_LOADED_MODELS=1`, `OLLAMA_KEEP_ALIVE=5m`, `OLLAMA_CONTEXT_LENGTH=32768`; LD_PRELOAD of the shim |
| `privsplit/` brain and root helper | not installed (`systemctl list-unit-files 'greenboost-root-helper*'` is empty) | design: `CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_RAWIO CAP_MAC_ADMIN` | `WatchdogSec` in design | design only |

The three reclaim and unload paths, each with its trigger:

1. Supervisor idle reclaim (`gb_supervisor.py:1347-1362`): only when the shim phase file says `DEEP_IDLE`, GPU utilisation is under 1 percent and three consecutive 10-second polls agree. Then `_ollama_unload_models` sends `keep_alive: 0` to Ollama; the SIGTERM sweep (`_aggressive_reclaim`) runs only with `GB_SUPERVISOR_AGGRESSIVE_RECLAIM=1`, which is not set. Measured: zero "triggering reclaim" lines since 2026-10-10. So the supervisor is not the source of today's unloads.
2. `gb_reclaim.run_reclaim` (reached through the MCP tools `reclaim_plan`/`reclaim_run` in the caller's own uid, and the A2A gateway as root): Ollama unload first, then `stop()` of synapse servers, then SIGTERM and SIGKILL (`gb_reclaim.py:404-428`) for processes holding `/dev/greenboost` or at least 512 MB of GPU compute, with a protected-name list and an ancestor guard. Needs `confirm`. Not seen running.
3. Ollama's own keep-alive expiry plus requests from clients: `/api/generate` with `keep_alive: 0` lands in about 40 ms in the Ollama log (measured: 09:41:33 and 09:43:06, each followed by a model load 12 to 13 seconds later).

Do they fight the kernel, systemd-oomd or a governor?

- **Kernel and oomd.** `systemd-oomd` is active (earlyoom is not); `user.slice` and `system.slice` report `ManagedOOMMemoryPressure=auto`, `ManagedOOMMemoryPressureLimit=0`, and `user@.service` defaults to `kill` at 50 percent (`/usr/lib/systemd/system/user@.service.d/10-oomd-user-service-defaults.conf`, measured). GreenBoost's units carry no `ManagedOOM*` setting and `OOMScoreAdjust=0`, so under pressure the kernel and oomd choose victims with no GreenBoost input, and the supervisor and Ollama (6.2 GB) are as killable as an agent shell. Nothing in GreenBoost kills for memory reasons except the opt-in SIGTERM sweep and `run_reclaim`, so there is no kill duel. Risk is the reverse: Ollama with `Restart=always` and no memory cap is the largest non-engine RAM and VRAM holder and a restart loop candidate.
- **A reclaim loop between the supervisor and the kernel.** Loop Q raises the watermark and drops swappiness while PSI `some` is high and restores when it clears (09:32:52 raise, 09:34:21 clear: 89 seconds). Every transition rewrites three sysctls; the programme's governor will also want to write them. Two writers on `vm.swappiness`, `vm.watermark_scale_factor` and `vm.dirty_background_ratio` will oscillate and one will undo the other. That is the double accounting the programme asked to avoid. Measured oscillation: yes (journal above); measured harm: not shown.
- **Unload storm.** Between 08:56 and 09:46 the embedding model (Qwen3 Embedding 8B, `size_vram` 8,648,120,073 bytes) was loaded at 08:56:11, 09:04:25, 09:40:06, 09:41:43, 09:43:17 and 09:46:29 (Ollama `general.name` lines), with `/api/generate` unloads of 40 to 57 ms in between and 22 "loaded runners" since 00:00. The cause is a client that unloads after each batch and another that embeds again (inferred: the Ollama log shows `127.0.0.1` for every call and no process name; `ss -tnp` showed no established connection at the moment of the check). Each reload reads about 4.7 GB of weights and allocates the 32k KV cache; with `OLLAMA_MAX_LOADED_MODELS=1` any different model evicts it. The supervisor did not cause it and cannot stop it because unload paths do not consult the lease.
- **Lease is bypassed by unload paths.** `gb_lease` is asked by clients before a load; the supervisor, `run_reclaim` and Ollama's expiry do not ask it before an unload (grep: `gb_lease` appears in `gb_actuation.py`, `gb_control.py`, `gb_lease*.py`, `gb_snapshot.py`, `gb_synapse*.py`, not in `gb_supervisor.py` or `gb_reclaim.py`). Also the engine's `/tmp/invest-gpu.lock` (an `flock` file, mtime 09:43) and `gb_lease.py` are two different mutual-exclusion systems; Ollama honours neither.

## 4. The stray loads seen on 2026-10-11

**qwen3-embedding resident at 8.6 GB with a 32k context.** Measured at 09:43 to 09:47: `/api/ps` reports `qwen3-embedding:latest`, 7.6B, Q4_K_M, `size_vram` 8,648,120,073, `context_length` 32768, `expires_at` five minutes after the last call; `nvidia-smi` shows `llama-server` 8,438 MiB on a 12,227 MiB card with 11,752 MiB used in total (free 475 MiB, the supervisor logged CRITICAL "free VRAM 94 MiB" at 09:43:20); `ps` shows `llama-server ... -c 32768 -np 1`, RSS 1.52 GB now (2.7 to 2.9 GB earlier, as reported).

Who sets the 32768. Chain, from the source:

1. `greenboost_setup.sh:2174-2183`: on a compute-capability 12 GPU `kv_pool_gb=GB_PHYS` (11), and the ladder `>=8` gives `GB_OLLAMA_CTX=32768` (65536 at 16 GB and 131072 at 32 GB; the owner preset at `:2959` forces 131072).
2. `greenboost_setup.sh:3327-3330` and `:3229` write `OLLAMA_NUM_CTX` and `OLLAMA_CONTEXT_LENGTH` = `${GB_OLLAMA_CTX}`, `OLLAMA_MAX_LOADED_MODELS=1` and `OLLAMA_KEEP_ALIVE=${GB_OLLAMA_KEEP_ALIVE:-5m}` into `ollama.service.d/99-greenboost.conf` (installed file, measured).
3. These are server-wide defaults: every model, including an embedding model that needs 512 to 2048 tokens, gets a 32k slot unless the request passes `num_ctx`. The `/v1/embeddings` calls in the log (`n_ctx_slot = 32768`, `task.n_tokens` 48 to 365) show a 32k window used for prompts of a few hundred tokens.
4. The synapse path is different and already correct: `gb_synapse_backends.py:1366` caps embedding serves at `min(entry.ctx_length or 8192, 8192)`. The offending path is Ollama through the installer, not gb-synapse.
5. Keep-alive: the installed value is 5 minutes; until 2026-10-10 19:29 it was `-1` (kept as `99-greenboost.conf.bak-keepalive-2026-10-10-1929`, measured), which would have pinned the model for good. Cluster's `contextual_rag.py` names `qwen3-embedding:4b` (3 to 4 GB, "unloaded after", lines 8 and 52); the model actually loaded is the 8B `:latest`, so the caller is not that code path (inferred; the caller of `/v1/embeddings` was not identified from GreenBoost's side).

Who may unload. Authority is spread: the standing owner rule lets the trading app, agents and DB jobs unload Ollama and gb-synapse servers (logged by the engine in `engine/var/gpu_unloads.jsonl`, one line so far, `gpu-measure-unload-test`); GreenBoost's own unloads are the supervisor DEEP_IDLE path, `run_reclaim` and `synapse_stop`/`synapse_pause`; and the model's own keep-alive timer. No single component may veto another, and the engine holding `/tmp/invest-gpu.lock` does not stop any of them.

**The 8B reader loaded by an agent.** The Ollama log shows a burst of `/api/chat` calls ending 09:29:45 followed by an `/api/generate` unload, and "Qwen3 0.6B" loaded at 09:26:41 (measured). The loader is an agent job with no arbiter lease visible in GreenBoost's logs; `OLLAMA_MAX_LOADED_MODELS=1` made it evict the embedding model, which a client then reloaded. QC4's decision (`gpu-arbiter.md`, two slots, per-request `num_ctx: 2048`, `ops/owner/26-ollama-model-slots.sh`) is not applied (the unit still says 1). Whether two slots fit 12 GiB is unmeasured.

## 5. Findings

Severity: High = can contribute to an OOM, a stuck card or a crash loop today; Medium = wrong owner or a fight that costs reliability; Low = hygiene. "Target" is the SP62 task that carries the fix.

| ID | Sev | Finding | Evidence | Fix proposal | Target |
|---|---|---|---|---|---|
| GBR-01 | High | Installer provisions a second swapfile without reading system swap; `GB_SWAP_MIN_GB`/`GB_SWAP_MAX_GB` are dead variables | `greenboost_setup.sh:109-110` (only mentions); `:10680-10711` (`cmd_feed`); `/proc/swaps` shows two -1 files | `patches-round2/swap-0001-single-swapfile.patch` (section 6) | SP62-02 |
| GBR-02 | Medium | fstab line has no `pri=`; `swapon -p 10` is lost after reboot, both files run at -1 | `/proc/swaps` priorities; `:10708` | `pri=10` in the patch; with one file moot but correct when the owner re-enables | SP62-02 |
| GBR-03 | Medium | Uninstall removes the fstab line only when the swapfile still exists | `greenboost_setup.sh:4999-5006`; owner script 29 deletes the file first | fstab cleanup moved out of the `-f` test (in the patch) | SP62-02 |
| GBR-04 | High | Ollama gets a 32768 context for every model from the installer ladder; an embedding model takes 8.4 GB of a 12 GiB card | `greenboost_setup.sh:2179-2181, 3327-3330`; `/api/ps` `context_length 32768`; nvidia-smi 8,438 MiB; supervisor CRITICAL "free VRAM 94 MiB" | Installer: write `OLLAMA_CONTEXT_LENGTH` at 8192 by default (owner override), clients pass `num_ctx` (2048 for embeddings) through `gpu.ollama_request_opts`; apply QC4 slots only after a measurement | SP62-04 |
| GBR-05 | High | Unload and reload ping-pong of an 8B embedding model every about 90 s, nobody owns it | Ollama journal: loads at 09:40:06, 09:41:43, 09:43:17, 09:46:29; 22 runner loads since 00:00; unloads 40 to 57 ms | One unload authority: engine arbiter; unload paths call `gb_lease` first; embeddings keep-alive 5m (or `-1` only in the slot design); batch embedding clients so one load serves a whole batch | SP62-04 |
| GBR-06 | Medium | Supervisor Loops O and Q own `vm.swappiness`, `vm.watermark_scale_factor`, `vm.dirty_background_ratio`; watermark drifts to 100 (installed 150); swappiness 5 under pressure is the wrong lever here | `gb_orchestrator.py:1245, 1322-1338`; `gb_control.py:619` (step 50); journal 09:32:52 and 09:34:21; `/run/greenboost/os_tune_baseline.json` | Unit drop-in `GB_OS_TUNE=0` for vm.* (keep CPU/GPU levers), or remove the vm.* calls from Loop Q; installer `GB_VM_SYSCTL=0` (patch) so the programme is the only writer | SP62-02 and SP62-03 |
| GBR-07 | Medium | T2 pinned pages are outside every cgroup and have no shrinker; the guard reads `MemAvailable` only (not swap fullness, not cgroup budgets) | `greenboost.c:715, 1419-1433, 1506`; no `__GFP_ACCOUNT` | Lower `safety_reserve_gb` is wrong direction: raise it for the programme (budget file read by the module via the helper), or keep T2 at 0 for weights on this card (decision needed); add swap-used and PSI to the guard through the supervisor's `ram_pressure` file | SP62-03 |
| GBR-08 | Medium | Supervisor and gateway run as root with the full capability set and no memory, `ManagedOOM` or `OOMScoreAdjust` settings; supervisor has `WatchdogSec` but the gateway has none | `systemctl show` (all infinity, `OOMScoreAdjust=0`); `privsplit-design.md` (not installed) | Install the split (brain as `greenboost`, helper with 3 capabilities); until then drop-in `MemoryHigh=512M`, `MemoryMax=1G`, `OOMScoreAdjust=-100` for supervisor and `MemoryMax=512M` for the gateway; Ollama `MemoryHigh` per the SP52 class budget | SP62-03 |
| GBR-09 | Medium | Ollama `Restart=always`, `RestartSec=3`, no memory cap: the largest GreenBoost-launched consumer (6.2 GB cgroup now) and a restart-loop candidate | `systemctl show ollama`; unit text | Drop-in `Restart=on-failure`, `StartLimitBurst`, `MemoryHigh` below the class budget, `OOMScoreAdjust` above the engine's | SP62-04 |
| GBR-10 | Medium | Three unload paths and two lock systems (`gb_lease`, `/tmp/invest-gpu.lock`) that do not know each other | grep of `gb_lease` users; supervisor and reclaim do not import it | `gpu.py` and `gb_lease` merge into one arbiter owner; `gb_reclaim` and the supervisor ask `gb_lease.holder()` and refuse to unload a held model; log every unload to one file | SP62-04 |
| GBR-11 | Low | Supervisor's "CRITICAL free VRAM" has no effect, only a log line (a card at 94 MiB free for the desktop) | journal 09:43:20 | Act through the arbiter: lease class P0 preempts the P4 embeddings, not a model kill | SP62-04 |
| GBR-12 | Low | Module parameter `nvme_swap_gb=128` still present although "DEPRECATED", and the owner preset forces `GB_NVME_SWAP=128` (`:2952`) | `/sys/module/greenboost/parameters/nvme_swap_gb`; `hw_info` | Remove the preset line; keep the parameter ignored | SP62-02 |
| GBR-13 | Low | `tune` resets `vm.swappiness=60`, `vm.dirty_ratio=20` on revert regardless of what the programme set | `greenboost_setup.sh:4152` | `GB_VM_SYSCTL=0` skips the reset (in the patch) | SP62-02 |
| GBR-14 | Info | Shim patches 0004 and 0005 are not verified as installed | `patches-round2/`, `shim-rt-patches.md` | Verify with `strings` on the installed `.so` at the next installer round | SP62-02 |

Previously reported and still relevant for the privilege design: SEC-01 (unauthenticated root gateway; now forced to `GB_ORCH_ACTUATE=0` by `zz-20-actuation.conf`, measured), SVC-04 (stale phase file keeps the performance envelope on, mitigated by `_maybe_release_envelope`), SVC-12 (`_aggressive_reclaim`). Not repeated here.

## 6. One swapfile: what changes in the installer

Owner decision: exactly one swapfile, `/swap.img`, created by `ops/owner/29-single-swapfile.sh`, which also writes `/etc/greenboost/gb-swap.conf` with `GB_SWAP_AUTO=0`. (At 09:47 `/etc/greenboost/gb-swap.conf` did not exist yet and `/proc/swaps` still listed both files with `/swap.img` mostly drained, so the script appears to be mid-run or not yet complete; check `swapon --show` again before relying on any number above.)

The patch (`patches-round2/swap-0001-single-swapfile.patch`, `git apply --check` is clean against the working tree, not applied) does these things:

1. **Detect the system swap.** `gb_swap_other_gb` sums `/proc/swaps` entries that are not `GB_SWAP_FILE` and rounds to whole GB (an 8 GB swapfile lists 8,388,604 KiB, so a plain integer division would call it 7 GB and miss `GB_SWAP_MIN_GB=8`). `gb_swap_auto_ok` refuses provisioning when that sum is at least `GB_SWAP_MIN_GB`.
2. **Honour `GB_SWAP_AUTO=0`.** `gb_swap_conf_get` reads `KEY=digits` lines with `sed`; the file is parsed and never sourced, so a root-owned file with a stray command cannot run code (tested).
3. **Gate the only creator.** `cmd_feed` calls `gb_swap_auto_ok` before `fallocate`/`mkswap`/`swapon`, so the first branch prints the reason and does nothing. `GB_SWAP_MAX_GB` is now applied to the size.
4. **fstab and priority.** New line `... swap swap defaults,nofail,pri=10 0 0`.
5. **Uninstall and manifest.** fstab line removal no longer depends on the file existing. The manifest's `line_edit` entry for `/etc/fstab` changes text and line number: regenerate with `python3 tools/manifest/gbmanifest.py` after applying (generated file, so it is not in the patch). The dry-run line at `:7199` (prints the swapfile removal) is left as is: it only lists what a true uninstall would remove, and it already checks `-f`.
6. **Tunables ownership.** `GB_VM_SYSCTL=0` in the same conf makes `_tune_persist_sysctl` write a comment-only drop-in, skips the live `sysctl -qw vm.swappiness/dirty_*` in `tune`, and skips the vm.* reset on revert. Default (no conf) keeps the 172-byte file that `test_sysctl_equal.sh` checks. This patch does not touch `95-greenboost-t2.conf` (min_free_kbytes, watermark_scale_factor, compaction): moving those to the programme is a decision for SP53 because the T2 guard assumes `min_free_kbytes` high. The supervisor's own writers are not installer code: set `GB_OS_TUNE=0` through a unit drop-in written by an owner script, or take the vm.* calls out of Loop Q (GBR-06).

Owner file to write once, by the owner script (it already writes the first two lines): `GB_SWAP_AUTO=0` and `GB_VM_SYSCTL=0`. Single ownership table after the change:

| Kernel tunable | Single owner |
|---|---|
| swap layout, `vm.swappiness`, `vm.page-cluster`, zswap parameters, `vm.dirty_*` | resource programme (SP53) |
| `vm.min_free_kbytes`, `vm.watermark_scale_factor`, `vm.compaction_proactiveness` | resource programme, with GreenBoost's request for T2 recorded as input (SP53 decides) |
| THP mode, CPU governor, GPU clocks and power | GreenBoost supervisor while a GPU phase is active, restored from baseline on idle |

**Test to add** (in the patch): `tests/installer/test_single_swapfile.sh`, fake root, 14 checks, no sudo, nothing deleted: no swap allows provisioning; 8 GB `/swap.img` blocks it; GreenBoost's own file is not counted; `GB_SWAP_AUTO=0` blocks it even with no swap and names the file in the message; a command inside the conf is not executed; `GB_VM_SYSCTL=0` leaves the drop-in without `vm.` keys and the default writes the three keys; static checks that `cmd_feed` calls the helper, honours the cap, writes `pri=10` and that uninstall has the fstab cleanup outside the file test. Run result on a scratch copy of the patched script: 14 passed, 0 failed. It is also listed in `tests/installer/run.sh` by the patch. The container gate (`tests/installer/container_gate.sh`) must run once after applying; it was not run here (no installer run was allowed). Note that `tests/installer/` is untracked in this repository (`git status` shows `?? tests/installer/`); the patch applies to the files as they are in the working tree.

## 7. What the resource governor (SP54) and the privileged helper (SP53-02) reuse or replace

| GreenBoost piece | Verdict | Reason |
|---|---|---|
| `gb_lease.py` (classes P0 to P4, aging, fencing, budgets, `GB_LEASE_CLIENT_BUDGETS`) and `gb_lease_client.py` | **Reuse as the GPU half**; extend to RAM, swap, CPU and I/O request fields (`host_ram_mib` is recorded, not enforced) | already tested with a fake card; the governor needs one arbiter, not two |
| Engine `gpu.py` + `/tmp/invest-gpu.lock` | **Merge** into the lease (one holder record, the file lock becomes the lease's fence) | two lock systems today |
| `gb_supervisor.py` poll loop, sd_notify, watchdog, snapshot writer (`/var/lib/greenboost/pub/snapshot.json`) | **Reuse** as telemetry input (PSI, RAM, VRAM, `ram_pressure`, `vram_pressure`) | works, 23 MB, `WatchdogSec=2min` |
| Supervisor Loops O and Q vm.* levers | **Replace** by governor policy; keep CPU/GPU levers | single sysctl owner |
| Loop E tier demotion, KV reserve changes | **Keep** (GPU-internal, not host-memory) | no host double accounting |
| `gb_reclaim.run_reclaim` | **Replace the kill part** with the governor's `cgroup.kill` of a scoped unit; **keep** the Ollama unload (`keep_alive: 0`) and synapse `stop()` behind the lease | it kills by process, outside any cgroup |
| `gb_control.py` lever framework (bounds, step, baseline file, restore) | **Reuse the pattern** (range, step, captured baseline, audit decision) for any governor lever; fix the restore bug (GBR-06) | restore landed on a value nobody set |
| `privsplit/gb_root_helper.py` (SO_PEERCRED, enum-only args, rate limit per verb, audit line per request, 541 lines) and `gb_helper_client.py` | **Reuse as the SP53-02 helper**; do not write a second root helper | matches the owner rule (fixed verbs, peer check, audit) |
| Helper verbs | **Add**: `swap-activate`/`swap-deactivate` on the one allowed path, `cgroup-set` (allow-listed unit names, keys `memory.high/max/low/min`, `memory.swap.max`, `memory.zswap.max`), `memory-reclaim` (`memory.reclaim` write, rate-limited), `sysctl` allow-list adds `vm.watermark_scale_factor`, `vm.page-cluster`, `vm.compaction_proactiveness`; **remove or leave unused**: `module-load/unload`, `pcie-maxreadreq`, `gpu-*`, `apparmor-reload` stay GreenBoost-only; `drop-caches` kept with its 60 s limit | current `VM_KEYS` (`gb_root_helper.py:43-45`) lacks `vm.watermark_scale_factor`, the very key Loop Q writes, so installing the split unchanged would silently break Loop Q |
| Helper caller check | **Extend**: allow uid `greenboost` (brain) and the invest engine's uid separately, each with its own verb set | today one allowed uid list for all verbs |
| `greenboost_setup.sh` swap, sysctl and Ollama drop-in writers | **Replace** by `GB_SWAP_AUTO=0` and `GB_VM_SYSCTL=0` and a programme-owned Ollama drop-in (`zz-` name, as `ops/owner/26`) | one owner per tunable |
| Per-client budgets, class numbers | **Reuse**, measure first (class numbers are proposals in `gpu-arbiter.md`) | unmeasured |

Order that avoids breaking anything: apply the swap patch and the conf (SP62-02), then the helper verbs and unit limits (SP62-03), then the Ollama context, slot and unload policy with the fake card (SP62-04); the final installer round repeats at the end of the programme.

## 8. Not verified here

- Who sends the `/v1/embeddings` calls and the 40 ms unloads (no process name in Ollama's log; needs an access log or `ss -tnp` as the owning user at the moment of a call).
- Whether two Ollama slots fit 12 GiB, and the true footprint of a 2048-token embedding window (needs a GPU run, not allowed).
- That T2 pages are charged to no cgroup (read from the source; confirm with a scratch cgroup and `memory.stat` once a GPU run is allowed).
- That the installed `libgreenboost_cuda.so` contains shim patches 0004 and 0005.
- The kernel's reclaim effect of swappiness 5 on this box (reasoned, not measured).
- The state of `ops/owner/29-single-swapfile.sh` at the time of reading: `/proc/swaps` changed between 09:43 and 09:47 (`/swap.img` used 8.3 GB then 0.19 GB), which looks like a swap drain in progress by another actor.
