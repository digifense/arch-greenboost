# Services audit (GA3): supervisor, orchestrator, telemetry, A2A, lease and snapshot

Written 2026-10-10 by the services agent. Scope: `gb_supervisor.py`, `gb_orchestrator.py`, `gb_telemetry.py`, `gb_a2a.py` and their tests. Read only: `gb_snapshot.py`, `gb_lease.py`, `gb_dataflux.py`, `gb_control.py`, `gb_actuation.py`, the installed units and the trading engine's `resources.py`. Nothing was installed, restarted or loaded. Every code change below is in the repository only and takes effect after the owner runs `/home/ferran/Dev/investing/ops/owner/19-greenboost-services.sh` (dry run printed, not executed).

Labels: **measured** (a command or a measurement on this machine), **read** (read in the code or a unit file), **inferred** (follows from what was measured or read, not reproduced).

## What the owner should know first

The most serious thing found is not in the pressure logic. The A2A gateway runs as root, listens on 127.0.0.1:8790 without a password, and has a verb (`run_under_greenboost`) that runs any command. Its "double gate" (`confirm=True` and `GB_ORCH_ACTUATE=1`) is not a gate against a caller, because the caller supplies `confirm`. Any process on this machine, and any web page open in a browser on it, could have run a command as root. Nothing shows that anyone did. The code now refuses actuation without a token and refuses browser-shaped requests; the unit change that also turns actuation off is in script 19.

What it costs in practice: nothing today if nobody used the gateway (nothing in this repository or in the trading project calls port 8790). What is not broken: the supervisor, the lease and the snapshot work and the engine reads the snapshot correctly.

The fix that matters most to the trading work: the supervisor keeps the CPU governor, GPU clocks and power limit in "performance" for hours with the card idle (measured), and its own events never reach the dataflux log you read (measured). Both are fixed in code or have a request below.

## Step 0: research

Sources kept in `/home/ferran/Dev/investing/research/notes/` (hyperresearch ids): `systemdservice` (Type=notify, WatchdogSec, Restart), `sd_notify` (WATCHDOG=1, EXTEND_TIMEOUT_USEC), `systemdunit` (StartLimitIntervalSec and StartLimitBurst), `ensuring-data-reaches-disk-lwnnet` (write, fsync, rename), `analyzing-xid-errors-with-the-xid-catalog-xid-errors` (which Xid needs which action), `rmmod8-kmod-debian-bookworm-debian-manpages` (rmmod refuses a module in use unless forced), `logrotate8-logrotate-debian-bookworm-debian-manpages` (rotation and retention vocabulary), `private-network-access-introducing-preflights-blog-chrome-for-developers` (why a page can reach 127.0.0.1 services). Eight sources used, three fetches failed (a man page host, a CVE record page, the NVIDIA persistence page); no further search was run for them.

What the research changed:
- **Xid 79 is not a reload case.** The NVIDIA catalogue lists 79 (GPU fell off the bus) with the action "restart bare metal"; 95, 119 and 120 are "reset GPU". The supervisor treated every Xid line as a reason to run `rmmod nvidia` (SVC-01). A driver reload cannot restore a lost PCIe link.
- **systemd's default start limit never trips this unit.** The default (5 starts in 10 s) cannot be reached with `RestartSec=10`, so `Restart=on-failure` loops forever (SVC-11).
- **Boot recovery can exceed the unit's own start timeout** (about 100 s of worst-case subprocess timeouts against `TimeoutStartSec=90`); `EXTEND_TIMEOUT_USEC` is the supported answer (SVC-02).
- **Adversarial point on the watchdog:** a watchdog that is only pinged between ticks kills a slow but healthy tick (an Ollama unload, an archive rewrite). The code pings inside the tick as well, and the unit uses 120 s.
- **Atomic replacement is write, fsync, rename** (LWN note). The state files written by root now do exactly that, with a random temp name (SVC-05).

## Measurements (read-only, 2026-10-10 about 19:45, idle card, ferran's session only)

| What | Supervisor (pid 3282483) | A2A (pid 5598) | How |
|---|---|---|---|
| CPU over 60 s | 4 ticks of 10 ms = 0.07 % of one core | 0 ticks | `/proc/<pid>/stat` utime+stime, measured |
| Wakeups (context switches) | 623 in 60 s = 10.4 per second | 120 in 60 s = 2.0 per second | `/proc/<pid>/status`, measured |
| Resident memory | 38 MB (systemd cgroup: 20.6 MB) | 31 MB | measured |
| Threads | 2 | 1 | measured |
| Restarts since start | `NRestarts=0`, up since 16:03 | `NRestarts=0`, up since 2026-10-09 09:24 | `systemctl show`, measured |
| Watchdog | `WatchdogUSec=0` (none) | none | measured |

The CPU cost is negligible; the wakeup cost is the one worth fixing (a 0.1 s sleep loop in `run()`, read at the old `gb_supervisor.py` loop). After the change the supervisor blocks once per 10 s tick (inferred; the script's `--check` measures it after install). dataflux: `dataflux.jsonl` is 41.9 MB, holds 6.8 days (2026-10-04 to 2026-10-10), 49,851 snapshot events, about 6 MB per day, so the 69 MiB cap rotates it in about 4 days (measured, inferred rate).

## Findings

Severity: Critical = a local unprivileged process or web page gains root. High = root can be made to damage the system or an irreversible action can fire wrongly. Medium = wrong behaviour with a real cost. Low = hygiene.

| id | sev | file:line | summary | status |
|---|---|---|---|---|
| SVC-01 | High | `gb_supervisor.py` `_run_recovery`, `_reset_nvidia_driver:372` | `rmmod nvidia` on any journal text with "Xid" and "GPU" | fixed in code, install pending (script 19) |
| SVC-02 | Medium | `gb_supervisor.py` `run`, `_wait_next_tick:1187`, `_extend_timeout` | 10 wakeups/s, no watchdog, start timeout shorter than recovery, handlers installed after recovery | fixed in code, unit change in script 19 |
| SVC-03 | Critical | `gb_a2a.py` (`do_POST`, `_authed`, `_browser_like:124`) | unauthenticated root command execution on loopback | fixed in code, unit change in script 19 |
| SVC-04 | Medium | `gb_telemetry.py:707`, `gb_supervisor.py:305`, `gb_orchestrator.py:1277` | a dead phase writer is read as live; performance envelope never released | fixed in code |
| SVC-05 | High | `gb_orchestrator.py:1536`; requests for `gb_snapshot.py:175`, `gb_control.py:208,280` | root writes through predictable temp names in directories a user can write | orchestrator and supervisor fixed; two requests open |
| SVC-06 | Medium | `gb_supervisor.py:1199` `_reap_orphaned_serves` | one observation of "proxy gone" stops a serving engine | fixed in code |
| SVC-07 | Medium | `gb_supervisor.py` `_run_recovery`, `_patch_apparmor` | AppArmor policy edited and service restarted on three unrelated words | fixed in code |
| SVC-08 | Low | `gb_a2a.py:227` | 2 wakeups/s, unbounded body, no connection timeout, token compared with `==` | fixed in code |
| SVC-09 | Medium | `gb_orchestrator.py:1563` | an inference process can overwrite the supervisor's `orch_state.json` | fixed in code |
| SVC-10 | Medium | `gb_supervisor.py` (emit and compaction use root's HOME) | supervisor events never reach the owner's dataflux log; the owner's archive is never compacted | request + optional timer in script 19 |
| SVC-11 | Medium | `greenboost-supervisor.service` | crash loop never stops; no state-file schema versions | unit change in script 19; schemas not changed |
| SVC-12 | Low | `gb_supervisor.py:744` `_aggressive_reclaim` | SIGTERM to every holder of `/dev/greenboost`, opt-in | left as is, documented |
| SVC-13 | Low | snapshot contract | `gpu_processes` and several blocks absent, `reserve_mib` meaning | read, no action needed |

### SVC-01 (High): the driver reload had no real guard

Evidence (read): the old `_run_recovery` classified `xid_fault` with `"Xid" in jq_all and "GPU" in jq_all`, where `jq_all` is every journal line of the last 30 minutes, and then ran `rmmod nvidia_drm nvidia_modeset nvidia` and `modprobe nvidia`. Three consequences:
1. The supervisor logs `Xid GPU fault , forcing NVIDIA driver module reset` itself. A restart within 30 minutes (and `Restart=on-failure` restarts every 10 s) matched its own line and reloaded the driver again: a self-feeding loop (inferred from the code; the old expression returns True for that log line, checked by reading it).
2. Any unrelated line containing both words matched. "GPU" is in most desktop journals.
3. Any Xid matched, including the application faults (13, 31, 43, 45) that NVIDIA lists as app errors, and 79, which a reload cannot fix (catalogue: restart bare metal).
`rmmod` without `-f` refuses a module in use (man page note), so a busy driver survives; the real hazard is the partial case: three modules in one call, `nvidia_drm` and `nvidia_modeset` removed, `nvidia` refused, and only `modprobe nvidia` run afterwards, which leaves the display modules gone.

Effect: a driver reload at boot or on a supervisor restart without a wedged GPU; with a desktop or a model server on the card, a half-unloaded driver stack.

Fix (done, `tests/test_gb_services_audit.py`): a fault is `xid_fault` only for a kernel `NVRM: Xid (PCI:...): N` line with N in `GB_SUPERVISOR_XID_RESET_CODES` (default 95, 119, 120, the catalogue's "reset GPU" codes). The reload then needs: not switched off (`GB_SUPERVISOR_XID_RESET=0`), no reload in the last 6 hours (persisted stamp `/var/lib/greenboost/xid_reset_ts`, `GB_SUPERVISOR_XID_COOLDOWN_S`), no process holding `/dev/nvidia*`, and it removes only the modules that were loaded and brings the whole stack back with `modprobe nvidia_drm`. A `driver_reset` event is emitted. Tested with fakes: self-line, prose, app Xid, Xid 79, cooldown across a simulated 10 s restart, busy device, disabled switch, partial module set.

Status: fixed in code; installed copy still old until script 19.

### The destructive-action inventory (every action that changes state outside GreenBoost's own files)

| Action | Where | Guard before | Guard after the audit |
|---|---|---|---|
| `rmmod nvidia*` + `modprobe` | recovery | none (SVC-01) | kernel Xid line with a reset code, cooldown, device not held, off switch |
| `modprobe greenboost` | recovery | module absent | unchanged, benign, 15 s timeout |
| `GB_IOCTL_RESET` (clears the kernel OOM guard) | recovery | device exists | unchanged; also runs on `--recover`, low risk |
| Edit `/etc/apparmor.d/local/...`, `apparmor_parser -r`, `systemctl restart apparmor` | recovery | three loose substring tests | one line naming the stub; reload and restart only if the file was changed (SVC-07) |
| Unload every Ollama model (`keep_alive: 0`) | tick, phase DEEP_IDLE | 3 confirmed polls and GPU under 1 % | phase from a dead writer now reads as unknown, so it cannot confirm (SVC-04) |
| `gb_synapse.stop(model)` | tick, orphan reaper | `proxy_error` and engine alive, one tick | the same condition on 3 consecutive ticks (SVC-06) |
| SIGTERM every pid holding `/dev/greenboost` | tick, `_aggressive_reclaim` | opt-in `GB_SUPERVISOR_AGGRESSIVE_RECLAIM=1`, only after the Ollama unload failed | unchanged (SVC-12) |
| CPU governor, EPP, NUMA balancing, swappiness, GPU persistence, clock lock, power limit | orchestrator Loop O to R | `GB_OS_TUNE=1` (set in the unit), not gaming | released after 300 s without load (SVC-04) |
| KV, safety and workstation reserve, T3 cap | orchestrator Loops A to E | `GB_ORCH_ACTUATE=1` (set in the unit), hysteresis, ratchets | unchanged |

Nothing in the orchestrator kills a process or unloads a module. `GpuHealth` and the ECC ratchet only gate KV growth.

### SVC-02 (Medium): wakeups, watchdog, timeouts, signal handlers

Evidence: 10.4 wakeups per second measured; `WatchdogUSec=0` measured; `TimeoutStartSec=90` measured against a recovery whose worst case is lsmod 5 s, modprobe 15 s, three journalctl at 10 s, the thermal pause 10 s, rmmod 20 s and modprobe 20 s (read). `signal.signal` was installed after recovery (read), so a stop request during recovery was ignored.

Fix (done, tested): the loop is one `Event.wait` per tick; with `WATCHDOG_USEC` set it pings `WATCHDOG=1` at half the interval and inside long ticks; recovery sends `EXTEND_TIMEOUT_USEC=180000000`; handlers are installed first; the thermal pause waits on the stop event. The unit gets `WatchdogSec=120` and `TimeoutStartSec=200` from script 19.

What the watchdog does and does not do: it restarts a supervisor whose tick hangs (an NVML call stuck on a wedged GPU is the realistic case). It does not detect a supervisor that runs but decides wrongly.

### SVC-03 (Critical): the A2A gateway is a root command runner on loopback

Evidence:
- **Measured:** `greenboost-a2a.service` runs as root (`/proc/5598` owner root), has no `User=`, and sets `GB_ORCH_ACTUATE=1` twice (unit and `override.conf`). `curl http://127.0.0.1:8790/.well-known/agent.json` from this unprivileged session returned the AgentCard with no credential.
- **Read:** `gb_actuation.VERBS` includes `run_under_greenboost` (executes an argv list), `reclaim_run` (kills processes) and `tier_actuate`. `actuation_gate(confirm)` allows the call when the request itself says `confirm: true` and the server has `GB_ORCH_ACTUATE=1`. `_authed()` returned True whenever `GB_A2A_TOKEN` was unset (the loopback default). The handler never checked `Content-Type`, `Origin` or `Host`.
- **Inferred, not tried:** a POST with `{"method":"run_under_greenboost","params":{"command":["..."],"confirm":true}}` would execute as root. A web page can send that POST as a "simple" cross-origin request (a `text/plain` body, no preflight) and a DNS-rebinding page can read the replies. I did not send a POST; running it would have been the exploit.
Effect: local privilege escalation from any user process, and remote-triggered through a browser. Nothing in this repository or the trading project calls the gateway.

Fix (done, tested with a real loopback socket on an ephemeral port): without `GB_A2A_TOKEN` a request with `confirm` true is refused (error -32001) and only dry runs are served; with a token it is compared in constant time; a request with an `Origin` header, a `Host` that is not the bind address, or a non-JSON `Content-Type` is refused (403, 415); the body is capped at 1 MiB (413); each connection times out after 10 s; the rate table is bounded. Unit change in script 19: `GB_ORCH_ACTUATE=0` for this unit (named `zz-19-...` so it sorts after `override.conf`), `NoNewPrivileges`, `ProtectKernelModules`, `ProtectControlGroups`.
Not done and worth a decision: running the gateway as an unprivileged user (needs a check of which verbs need root) or removing the service, since nothing uses it. Its purpose (a delegating agent discovering this cluster and invoking verbs) is covered by the MCP servers, which use the same verb table.
Attack surface after the fix: local read access to the AgentCard (hardware description) and dry-run plans.

### SVC-04 (Medium): a stale phase file keeps the performance envelope on

Evidence (measured): `/run/greenboost/phase` said `phase=INIT`, written by pid 3469642, which did not exist (`ls /proc/3469642` fails), read as current for 1000 s. `os_tune_baseline.json` shows the baseline (`powersave`, clocks unlocked); the live state was `scaling_governor=performance`, `energy_performance_preference=performance`, NUMA balancing 0, swappiness 10, GPU persistence on, clocks locked 697 to 2790 MHz (`orch_state.json` control block), `nvidia-smi` power limit 300 W with the card at 1005 MHz. `orch_state.json` recent decisions: Loop O "engaged" five times between 19:36 and 19:44, each time a model-load phase, never "restored". Loop O only restores on an IDLE or DEEP_IDLE phase, and the file is rewritten only on a phase change and never deleted (read).
Effect: the 32-thread CPU runs its performance governor and the GPU clock range stays locked while nothing uses the card, which costs idle power and fan noise, not correctness. Part of the pattern is also the installer's persistent `vm.swappiness = 10` (`/etc/sysctl.d/99-zzz-greenboost.conf`), unrelated to the orchestrator; on this memory-tight box that is a question for the installer owner.
Fix (done, tested): `gb_telemetry.read_phase_file` and the supervisor's `_read_phase` return "" when the writer pid is gone (unknown, never current); Loop O releases the envelope after `GB_ORCH_ENVELOPE_IDLE_S` (default 300, 0 disables) with no GPU load above 5 % and no live perf phase. Not broken: a model load that is alive keeps its phase, so a slow load is not cut short.

### SVC-05 (High): root writes into directories a user can write, with predictable names

Evidence:
- **Measured (sandbox copy, my scratch directory):** `gb_snapshot.write_snapshot` writes `.snapshot.json.tmp.<pid>` with `write_text`, which follows a symlink. I planted a symlink with the supervisor's name pattern and the victim file received the JSON. The supervisor runs this as root into `/home/ferran/.cache/greenboost/` (drop-in `10-snapshot.conf`), a directory ferran owns, and the supervisor's pid is public (`systemctl show`).
- **Read:** `gb_orchestrator._write_state_file` (old) wrote `/run/greenboost/orch_state.tmp` as root; `/run/greenboost` is `root:ollama 0775` and ferran is in group ollama (`id`). `gb_control.py:208` (`_CONTROL_TMP.write_text`) and `:280` (`_OS_BASELINE_FILE.write_text`) write in the same directory as root; a group member can delete a root-owned file there and plant a symlink.
Effect: a process running as the owner (or in group ollama) can make root overwrite any file with JSON. Overwriting is enough to break the machine (`/etc/fstab`, a unit file), and partly controlled content is a step toward code execution. This needs a local foothold, so I rate High, not Critical.
Fix in my files (done, 1 test): the orchestrator and the supervisor write through `mkstemp` (random name, `O_EXCL`) then `os.replace`; the supervisor's pressure, recovery and ECC files use the same helper with fsync. Open requests (not my files): see R1 and R2.

### SVC-06 (Medium): one observation of "proxy gone" stops a serving engine

Evidence (read): `gb_synapse.ps()` reports `proxy_error: "proxy process is gone"` whenever the engine pid is alive and the proxy pid is not, which also happens during `serve()`'s proxy-only restart; the supervisor then called `gb_synapse.stop(model)` on the first sighting. An engine minutes into a 35B load is lost.
Fix (done, 2 tests): stop only after `GB_SUPERVISOR_REAP_CONFIRM_POLLS` (default 3, 30 s) consecutive ticks; a recovered proxy resets the count. Not provable here: how long the real restart window is (not measured), so 30 s is a conservative guess, not a measured bound.

### SVC-07 (Medium): AppArmor remediation on three unrelated words

Evidence (read): fault class `apparmor` required only `"DENIED"`, `greenboost` and `apparmor` to appear somewhere in 30 minutes of journal, on any lines. `_patch_apparmor` then ran `apparmor_parser -r` and `systemctl restart apparmor` even when its rule was already present (restart reloads every profile on the box).
Fix (done, 2 tests): one line must contain `apparmor="DENIED"` and `libgreenboost_audit`; the parser and restart run only when the file was changed.

### SVC-08 (Low): A2A hygiene

`serve_forever()` default poll of 0.5 s (2 wakeups/s measured) is now 5 s; unbounded `Content-Length`, no socket timeout, `==` token comparison and an unbounded rate table are fixed under SVC-03's tests.

### SVC-09 (Medium): who owns `orch_state.json`

Evidence (read): every `ReactiveOrchestrator`, including the process-mode one inside each inference process (`gb_init.py:229`), writes `/run/greenboost/orch_state.json`; the temp name was shared. `resource-contract.md` bug 2 (`vram_pressure: true` with 78 % of VRAM free) is consistent with a process-mode writer replacing the daemon's file, but I did not reproduce that (the live file was written by the supervisor and showed `vram_pressure: false`).
Fix (done, 3 tests): a process-mode orchestrator does not overwrite a supervisor file younger than 60 s; temp names are random.

### SVC-10 (Medium): the supervisor's events go to root's home, and the owner's archive is never compacted

Evidence: `gb_dataflux._log_path()` defaults to `Path.home()/.local/share/greenboost/dataflux.jsonl`. The supervisor runs as root with no `HOME` override (read, unit and drop-in; script 09's comment says "its own HOME would be /root"). **Measured:** zero events with the supervisor's pid (3282483) in the owner's log, and none of the five Loop O decisions recorded in `orch_state.json` between 19:36 and 19:44 appear as `actuation` events. `/root` is not readable here, so where they go is **inferred**. Second consequence, **measured:** the owner's `dataflux.jsonl.1.gz` holds 102,146 events back to 2026-08-21 (50 days old) although the retention is 7 days, because `compact_archive()` is called only from the supervisor's tick, on root's copy. Run on a copy it drops 99,976 events in 0.5 s.
Effect: the flight recorder you read is missing everything the supervisor decides (pressure transitions, actuations, DAMON, orphan reaps); the archive retention claim is false for you. No size problem: the live file is 41.9 MB under a 69 MiB cap and rotation already exists in `gb_dataflux.py:700` (gzip archive, `GB_DATAFLUX_RETAIN_DAYS`).
No rotation code was needed in my files; the rotation and retention design is in `gb_dataflux.py` (not mine) and is sound; the gap is who runs it. Request R3. Optional in script 19: `--with-compaction-timer` installs a daily user timer that compacts the owner's archive. It is off by default because it deletes 98 % of the existing history.

### SVC-11 (Medium): crash loop and schema versions

Evidence (read, measured): `Restart=on-failure`, `RestartSec=10`, no start limit set; the default limit (5 starts per 10 s) cannot trip at one start per 10 s, so a crash loop is infinite and re-runs boot recovery (two `journalctl` calls, `lsmod`, `modprobe`) every 10 s. `NRestarts=0` today, so this has not happened. Script 19 sets `StartLimitIntervalSec=600`, `StartLimitBurst=5`.
Schema versions: the pressure files (`vram_pressure`, `ram_pressure`), `orch_state.json` and the lease `state.json` carry no version; the snapshot does (`version: 1`) and the engine checks it. Adding a `schema=1` line to key=value files could break their readers (`gb_vitals_helper`); not changed.

### SVC-12 (Low): `_aggressive_reclaim`

Default off (the unit sets no override). If switched on it would SIGTERM every holder of `/dev/greenboost` after a 30 s DEEP_IDLE with the GPU under 1 %, which includes a trading job between GPU bursts. Keep it off; I did not add a guard I cannot prove.

### SVC-13 (Low): snapshot contract v1 against the engine's reader (read, and one measured sample)

Reader (`engine/src/invest/resources.py`, `GreenBoostBackend.snapshot`): needs `version == 1`, `ts` at most 30 s old, `used + free = physical` within 1 MiB, returns the keys in `CONTRACT_KEYS`; anything else falls back to the built-in backend with the reason. Live sample at 19:46: version 1, fresh, 3,185 + 9,042 = 12,227 MiB, `virtual_mib` 117,760 labelled separately: it passes. The supervisor writes it every 10 s tick, so it stays under 30 s unless a tick stalls; the watchdog now bounds that.
Differences from the contract text: the sample has `tier_processes` but not `gpu_processes`, and no `gpu`, `cpu`, `memory`, `pressure`, `disk`, `thermal` blocks (absent means unknown, which the contract allows); `tiers_mib` is null; `vram.reserve_mib` is 256 (the lease's 5 % with a 256 MiB floor is 611 MiB on this card, the orchestrator's workstation reserve is 225 MiB: three numbers for "reserve"; the contract defines it as memory kept for the desktop and KV, so which one is meant is for the lead). The writer's temp file follows symlinks (SVC-05, R1).
Budgeted lease against the contract (read `gb_lease.py`): state is one JSON file under an flock; a record whose pid is gone or whose `/proc` start time differs is dropped; a live holder is never evicted and is shown overdue; the queue is bounded; `cancel` writes a control file and never signals. This matches `budgeted-lease.md`. Gaps: a state file that fails to parse is silently treated as empty (`gb_lease.py:125`), which would forget every holder and grant a second one; no fsync before the rename; `state.json` has no schema version. Low, because the arbiter runs as the user and a torn file needs a disk fault. Nothing was run against the real card.

## Process by process

| Process | Startup | Shutdown | Watchdog | Restart | State files | Time |
|---|---|---|---|---|---|---|
| supervisor | recovery before READY=1, now with timeout extension | SIGTERM sets the stop event, sentinel rename, orchestrator resets GPU clocks (volatile clock lock only; governor and sysctl stay by design, now released by the idle timer) | none before, `WatchdogSec=120` after script 19 | on-failure, now start-limited | atomic writes; `running` sentinel written non-atomically (a pid, in a root-only directory) | wall-clock strings without a zone in the pressure files; ticks on monotonic time now |
| orchestrator (inside the supervisor) | topology calibration, ECC state restored from `/run` (tmpfs, so "persistent ECC state" is lost at reboot: a consumer card reports no ECC, so no effect here) | `stop()` resets clocks | via the supervisor | via the supervisor | `orch_state.json` atomic, one writer | monotonic for the timer |
| telemetry | provider chain; the `TelemetryManager` thread is not used by the supervisor | `stop()` joins | n/a | n/a | reads only | freshness of `shim_stats` uses wall clock against the shim's wall clock (a clock step makes it stale or fresh wrongly for up to 30 s; low) |
| A2A | binds or refuses non-loopback without a token | KeyboardInterrupt only; SIGTERM kills it, nothing to clean | none (`Type=simple`) | on-failure, 10 s | none | n/a |
| lease arbiter | no daemon | n/a | n/a | n/a | flock plus atomic replace | wall clock for waiter ttl (a clock step could drop waiters) |

Concurrency, supervisor against lease arbiter against engine: the supervisor never opens the lease files for writing (`gb_snapshot` only reads them); the arbiter and the supervisor therefore cannot race on the lease. The supervisor and the engine share `snapshot.json` (single writer, atomic replace) and `/run/greenboost` (many writers; fixed for the orchestrator file, requests open for `gb_control`).

Idle behaviour: Ollama keeps a model 5 minutes (`OLLAMA_KEEP_ALIVE=5m`, measured in the unit); the supervisor's DEEP_IDLE reclaim is a second, slower path that depends on a phase file written by the shim inside the Ollama runner (now ignored when that process is gone). A gb-synapse model is not reclaimed by the supervisor at all: its own idle TTL in `gb_synapse_api.py` handles that (default 300 s in `gb_synapse.py:4938`; the installed copy lacks it until owner script 13 is run; `--sleep-idle-seconds` is off, `GB_SYNAPSE_SLEEP_IDLE_SECONDS=-1`). Measured now: `/api/ps` shows no model loaded.

## Requests for files I do not own

- **R1 (`gb_snapshot.py:175`, lead):** `write_snapshot` must not follow symlinks as root. Replace `tmp.write_text(...)` with `tempfile.mkstemp(dir=path.parent, prefix=...)` (random name, `O_EXCL`), fsync, `os.replace`. Same change in `gb_lease.py` (`_txn`, line 140, and `cancel`, line 316) for hygiene. Demonstrated in the sandbox (SVC-05).
- **R2 (`gb_control.py:208` and `:280`, whoever owns it):** same fix for `_CONTROL_TMP` and `_OS_BASELINE_FILE` in `/run/greenboost`, and open the baseline file with `O_NOFOLLOW`.
- **R3 (`gb_dataflux.py`, plus the supervisor unit):** let the root supervisor write where the owner reads. Cleanest: a second log path the reader merges (for example `GB_DATAFLUX_EXTRA_LOGS=/var/lib/greenboost/dataflux-supervisor.jsonl`, file mode 0644, rotated and compacted by the supervisor itself), so root never creates files in the owner's home. A plain `GREENBOOST_DATAFLUX_LOG` drop-in pointing into the owner's directory would work until the first rotation, then root recreates the file as root-only and the owner's readers lose it. Until then SVC-10's events stay unseen.
- **R4 (`gb_actuation.py`, lead):** `actuation_gate` should not treat a caller-supplied `confirm` as authorization on any network-reachable path; the A2A layer now enforces a token, but the MCP tools that share the table rely on the same flag.
- **R5 (registration for main):** no new feed was added; nothing to register. If the compaction timer is wanted inside the app instead, the module is `gb_dataflux.compact_archive` run daily at nice 19.

## Owner script 19

`/home/ferran/Dev/investing/ops/owner/19-greenboost-services.sh`: `--dry-run` (run: it only prints), `--check` (read-only, no sudo, ran: reports the installed copies differ, watchdog 0, supervisor wakeups about 10 per second), real run, `--rollback`, optional `--with-compaction-timer`. It runs the tests first, backs up each installed file once (`.bak-svc19`), installs four files, writes two drop-ins, runs `systemd-analyze verify`, restarts the supervisor and the A2A service. It restarts no model server. After it: `./19-greenboost-services.sh --check` should show a watchdog of 2 minutes and under one supervisor wakeup per second.

## Tests

`tests/test_gb_services_audit.py`: 32 tests, fakes and an ephemeral loopback port only, no root, no GPU, nothing written to the real dataflux log (autouse fixture). Neighbours run with it: `test_gb_supervisor.py`, `test_supervisor_host_mem_emit.py`, `test_gb_orchestrator.py`, `test_gb_telemetry.py`, `test_gb_actuation.py`, `test_sse_telemetry_incremental.py`: 335 passed. The fixes were written together with their tests; I did not run the new tests against the old code (the shared working tree has other agents' uncommitted edits, so I did not stash), so "fails before, passes after" is shown for the Xid self-match and the symlink write by reading and by the sandbox run, not by a before/after test run.

## Not verified

- Whether anything outside this repository calls port 8790, and whether any request ever reached it as a POST (the gateway's own events go to `/root`, which I cannot read, SVC-10).
- Where the supervisor's dataflux events actually land (`/root`, inferred).
- The proxy-only restart window in `gb_synapse.serve` (SVC-06's 30 s is a guess).
- Behaviour on a real Xid: no real fault was provoked and no module was touched.
- Supervisor wakeups after the change (inferred 0.1 per second; `--check` measures it after install).
- Whether `systemd-analyze verify` accepts the drop-ins on the installed systemd version (the script runs it before the restart).
- ECC and thermal paths (no hardware to exercise them).
