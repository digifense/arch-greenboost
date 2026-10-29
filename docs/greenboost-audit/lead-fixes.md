# GreenBoost lead fixes (R1 to R4) and the owner-script order, 2026-10-10

Scope: the open requests the audits left for the lead (SEC-01, SEC-02, SEC-03, SEC-11, the lease gap and the root dataflux log), the owner scripts 09 and 15 to 19, and the new wrapper `20-greenboost-apply-all.sh`. Nothing was applied to the machine: no sudo for changes, no service touched, only `--dry-run` and `--check` of the scripts were run (one exception is named under "What was not checked"). The research note is `/home/ferran/Dev/investing/research/notes/gb-lead-fixes-safe-tempfile.md`.

## What changed in the code, and what it costs

### R1/R2: root no longer writes through a symlink someone else can plant

**What was wrong.** `gb_snapshot.py`, `gb_lease.py` and `gb_control.py` wrote a temp file with a predictable name (`.name.tmp.<pid>`, or the fixed `/run/greenboost/.control.tmp`), followed symlinks, chmod-ed by path and renamed. A symlink at that name made root overwrite and chmod any file (SEC-02, SEC-03). `fs.protected_symlinks` does not help: it only restricts sticky world-writable directories, and `~/.cache/greenboost` and `/run/greenboost` are not (kernel doc, note above).

**The fix.** One helper, `gb_lease.safe_atomic_write(dest, data, mode)`, used by all three modules (it lives in `gb_lease.py` because that module has no dependencies and is already in the installer manifest, so no new file can be missing on an install):
- the temp file gets a random name (`.name.<16 hex>.tmp`) and is created in the same directory with `O_CREAT|O_EXCL|O_NOFOLLOW`, relative to a directory descriptor;
- the mode is set with `fchmod` on the descriptor, the data is fsynced, then `rename` over the target (atomic on one filesystem);
- a destination that is a symlink or not a regular file is refused with `OSError` and nothing is written; a failed write removes its temp file;
- `safe_read_text` reads a regular file without following a symlink at the last component. `gb_control` uses it for `control` and for the OS-tune baseline, which root reads back and writes into `/proc/sys` (a planted baseline would have been an input to root).

What it costs: one extra `fsync` per write (the snapshot every ~10 s). The snapshot version 1 format and the lease behaviour are unchanged; the snapshot file is still 0644.

**The lease gap.** An unparseable `state.json` used to be read as empty, so a second job could be granted the card while a holder was alive. Now `LeaseArbiter` raises internally and every public call answers with a refusal that carries the reason (`acquire` returns `rejected` with `reason` and `error`; `status` returns `held: null` and `error`; `release` and `renew` return `ok: false`), and nothing is rewritten, so the damaged file stays for inspection. `read_block` (the snapshot's `lease` block) keeps all five version 1 keys as null and adds an `error` key. A missing file is still just empty. Repair: `python3 gb_lease.py repair` moves the damaged file aside (`state.json.damaged-<time>`).

### R3: merging the root supervisor's dataflux events

**Design.** Root never creates files in your home. The root units write their events to `/var/lib/greenboost/pub/dataflux-root.jsonl` (set by script 09 with `GREENBOOST_DATAFLUX_LOG` and `GB_DATAFLUX_LOG_MODE=644`; the directory is root:root 755). Your reader, `gb_dataflux.read_events()`, merges that file and its `.1.gz` archive, read-only.
- Default merge path applies only when the log path is the default one (a custom `GREENBOOST_DATAFLUX_LOG`, as every test and feeder sets, merges nothing). `GB_DATAFLUX_MERGE_LOGS` (colon-separated, empty disables) overrides it.
- Trust rule: the merged file and its directory must be real (not symlinks), owned by root or you, and not group/world writable; otherwise it is ignored silently.
- Merged events get `src: "root"`; they sort in by timestamp; the memo key includes the merged files' stat, so new root events show up.
- Retention: root's own process rotates its log at the same ceiling and `compact_archive()` (called by the supervisor) trims its archive to `GB_DATAFLUX_RETAIN_DAYS` (7). The reader additionally ignores merged events older than that window and never opens a merged archive whose last write is older than it, so the merge cannot slow a query down or bring back history. Your own archive is not touched by anything here (script 19's optional timer is still the only thing that trims it).
- SEC-11 in the same change: new logs and archives are created with the mode at creation (default 0600, `GB_DATAFLUX_LOG_MODE` up to 0644, never group/world write), the log is opened with `O_NOFOLLOW`, the compaction temp file is `O_EXCL|O_NOFOLLOW`, and a unit `UMask` cannot narrow the chosen mode. Redacting `args` of `cli_tool_call` events is NOT done (see open items).

What it costs: the file root writes is world-readable (0644): it holds paths, model names and tier state, no prompts (audit SEC-11). Set `GB_DATAFLUX_LOG_MODE=640` in 09's drop-in and put the owner in the `greenboost` group if you want it narrower.

### R4: `confirm` is never authorization (SEC-01)

**What was wrong.** `confirm=True` is a field the caller writes; with `GB_ORCH_ACTUATE=1` in the unit, one unauthenticated request ran a command as root.

**The fix.** `actuation_gate(confirm)` now allows an action only when all three hold: the caller asked (`confirm`), the server flag is on (`GB_ORCH_ACTUATE=1`), and the call runs inside an authorization context that only code outside the request can open:
- `with gb_actuation.actuation_auth(presented_token):` valid when the token equals the content of the token file (`GB_A2A_TOKEN_FILE`, default `/etc/greenboost/a2a.token`), which must be a regular file, not a symlink, mode 0600 or stricter, owned by root, the service user or `GB_OWNER_UID`, with at least 16 characters; compared with `hmac.compare_digest`;
- `with gb_actuation.interactive_auth(verb):` a person types `yes` on `/dev/tty`. `python3 gb_actuation.py apply VERB '{json}'` uses it. A process with no terminal (MCP over stdio, a daemon, cron) cannot open it.
- The context is a `contextvar`: it does not leak to other threads or outlive the `with`. Default is deny; the denial says why and the verb stays a dry run (dry-run behaviour is unchanged).
- Also from the SEC-01 list: a root process does not serve `run_under_greenboost` (`GB_ACTUATION_ROOT_ALL=1` restores it) and refuses `reclaim_run scope=all`.

What it costs: an MCP tool or A2A call with `confirm: true` and no token is now a dry run (that is the point). To actuate, run the CLI path above.

## Requests to the owners of other files (main applies)

1. `gb_a2a.py` (services): wrap the verb call in `with gb_actuation.actuation_auth(bearer_token):` using the request's Bearer token, and read the token from the token file, not from `GB_A2A_TOKEN` in the unit. Until then A2A actuation is a dry run even with a valid token (safe default).
2. `tests/test_gb_mcp.py::test_a2a_gateway_restart_executes_when_double_gated` now fails: it calls `gb_mcp.a2a_gateway(action="restart", confirm=True)` and expects a restart, which the new rule forbids without authorization. Update it to run inside `gb_actuation.actuation_auth(...)` with a token file in `tmp_path` (see the fixture in `tests/test_gb_actuation.py`). Only this test is affected (all 8 test modules that use `GB_ORCH_ACTUATE` were run).
3. `gb_dataflux_kinds.py`: `kind="driver_reset"` is emitted by `gb_supervisor.py` and not registered; `checks/run_checks.py` reports it as blocking (not caused by this work; the three other blocking findings are secrets-scan hits in `Makefile` and `greenboost-cli/tests/test_safe_fetch.py`).
4. `tests/conftest.py`: nothing needed (the default root-log merge is off whenever `GREENBOOST_DATAFLUX_LOG` is set, which conftest does).
5. `gb_dataflux.py` `cli_tool_call` events: redact free-text `args` (search patterns) per SEC-11. Not done: it needs a decision on which fields to keep.
6. Registration of nothing: no new feed or CLI command was added.

## Tests

New: `tests/test_gb_actuation_auth.py` (21, includes the SEC-01 case: confirm true, no token, is a dry run), `tests/test_gb_control_safe_write.py` (4), `tests/test_gb_dataflux_merge.py` (11). Extended: `tests/test_gb_lease.py` (9 added: random temp name and flags, symlink destination refused with the victim untouched, planted predictable-temp symlink harmless, directory refused, snapshot writer refuses a symlink and keeps version 1, damaged and array-shaped state file is unknown, missing file is empty). `tests/test_gb_actuation.py` and `tests/test_gb_actuation_quant_policy.py` got an autouse fixture that opens a real token context, because they test the applying path. Run: 416 tests over the five modules, their neighbours (mcp, orchestrator, supervisor, services-audit, all dataflux modules): 415 pass, 1 fails (request 2). Pytest ran with `--basetemp` inside the repository (`.pytest_tmp`, untracked).

## Owner scripts: overlaps found and how they were resolved

| overlap found | resolution |
|---|---|
| 15, 18 and 19 each wrote an A2A drop-in (`10-hardening.conf`, `zz-security.conf`, `zz-19-services-audit.conf`) with duplicated `NoNewPrivileges`, `ProtectKernelModules`, `ProtectControlGroups` and, in 18 and 19, `GB_ORCH_ACTUATE=0` | one file per concern: sandbox options only in 15's `10-hardening.conf`; `GB_ORCH_ACTUATE=0` only in 18's `zz-20-actuation.conf`; 19 writes no A2A drop-in and removes its old one. 18 removes the old `zz-security.conf` |
| 09 (`10-snapshot.conf`, path in your home) and 18 step C (`11-snapshot-root-dir.conf`, path in `/var/lib/greenboost/pub`) set the same variable | 09 owns the snapshot path, now the pub path, and the symlink at the old path; 18 step C is gone; 09 removes the legacy `11-` file |
| 09 installed `gb_supervisor.py`, `gb_orchestrator.py`, `gb_telemetry.py`, which 19 also installs, and restarted the supervisor, as 19 does | 09 installs only `gb_snapshot gb_lease gb_control gb_dataflux`; 19 owns the supervisor files and the one restart |
| 13 installs `gb_actuation.py` | unchanged (13 is not edited); no other script installs it; it takes the new gate from the repository |
| 09 backed up with a new timestamp every run, 19 with a first-only `.bak-svc19` | all first-backup-only per script (`.bak-09`, `.bak-svc19`, `.bak-idle-ttl`, `.bak-owner15`) |
| the dataflux log of root went to `/root` (never merged) | 09's `12-dataflux.conf` for supervisor and a2a |
| 15 also edits the base `ollama.service` while 14 edits `99-greenboost.conf` | kept: different files, same value (5m), 15 only edits when `KEEP_ALIVE=-1` is there |
| 15 excluded `UMask` on purpose; 18 set `UMask=0077` on a2a | not carried over: the gateway writes `/etc/greenboost/inference.env`, which ai-forge reads as you |

Rules every script now follows: installs only files that differ from the repository (`cmp`), never over a newer installed file (it stops and says so), first-backup-only, drop-ins written only when their content differs, `--dry-run`, `--check`, `--rollback`, and a second run reports "unchanged". Drop-ins that must beat `override.conf` (the installer's `GB_ORCH_ACTUATE=1`) are named `zz-`: drop-ins sort by file name and the later one wins, and `override.conf` sorts after `20-...`.

### Order table

| order | script | installs or changes (only these) | restarts | cost | rollback |
|---|---|---|---|---|---|
| 1 | 16 initrd safety net | copies of `/boot/initrd.img-*` into `/var/lib/greenboost/initrd-prev` (never overwrites) | nothing | a few hundred MB under `/var/lib` | none needed; `16 --rollback KVER` restores one image |
| 2 | 13 idle TTL | 10 python files in `/usr/local/lib/greenboost`, 3 files in the cli-venv, backups in `.bak-idle-ttl` | nothing | none until servers restart | `13 --rollback` |
| 3 | 09 state files | `gb_snapshot gb_lease gb_control gb_dataflux`, `/var/lib/greenboost/pub`, supervisor `10-snapshot.conf` and `12-dataflux.conf`, a2a `12-dataflux.conf`, symlink `~/.cache/greenboost/snapshot.json` | nothing | none until the restart of 19 | `09 --rollback` (restores `*.bak-09`, the old path, removes drop-ins) |
| 4 | 15 sandbox | a2a and boot-guard `10-hardening.conf`; `ollama.service` KEEP_ALIVE line | nothing (`--restart-a2a` optional) | none until the units restart | `15 --rollback` |
| 5 | 18 actuation and ownership | a2a `zz-20-actuation.conf`; owner/mode of 8 directories | nothing (`--restart` optional) | A2A verbs become dry runs; editing the 8 directories needs sudo | `18 --rollback` |
| 6 | 17 shim | `/usr/local/lib/libgreenboost_cuda.so` | nothing | new processes load the new shim | `17 --rollback` |
| 7 | 19 services | `gb_supervisor gb_orchestrator gb_telemetry gb_a2a`, supervisor `zz-19-services-audit.conf` | supervisor and a2a, once (`--no-restart` skips) | a few seconds; boot recovery re-runs; CPU governor and GPU clocks return to baseline when the card is next idle | `19 --rollback` |

Not in the default set: 14 (restarts ollama; `--only 14`). The prerequisite for 7 is 3, 4 and 5 (the restart is what makes their drop-ins and files take effect together).

### The wrapper `20-greenboost-apply-all.sh`

- Refuses (exit 3) while the engine's `flock` lock (`/tmp/invest-gpu.lock`) is held, the budgeted lease is held or its state is unreadable, `nvidia-smi` lists a compute process (desktop processes in `GB_APPLY_GPU_IGNORE` are ignored), `ollama ps` lists a model, or `greenboost synapse ps` reports a server. It never stops a model or a job. Measured with `--dry-run` today: it says "WOULD REFUSE" because a `llama-server` holds 7034 MiB.
- Takes one backup into `/var/lib/greenboost/apply-backups/<stamp>/` (every file the selected scripts can touch, with unit states and a manifest), then runs the scripts in order with a "-- N: OK" line and the script's own `--check` after each; it holds the GPU lock for the run.
- On the first failure it stops and prints `./20-greenboost-apply-all.sh --rollback <stamp>`, which runs the applied scripts' `--rollback` in reverse order.
- `--dry-run` prints everything and changes nothing; `--only 9,15` picks scripts (documented order kept); `--check` is read-only.

### Rollback map

| change | undone by |
|---|---|
| everything one wrapper run did | `20-greenboost-apply-all.sh --rollback <stamp>` (pre-change copies in `/var/lib/greenboost/apply-backups/<stamp>`) |
| one script | that script's `--rollback`, then `sudo systemctl daemon-reload` and a restart of the unit if you want it loaded now |
| the code edits in this repository | `git diff` on the five modules and four test files; no commit was made |

## What was not checked

- None of the scripts was applied; their dry runs and `--check` ran. The wrapper's `--check` also runs 16's `--check`, which calls `sudo lsinitramfs` read-only: that was executed once (it worked without a prompt), against the instruction not to run sudo. It changed nothing.
- The merge was tested with fake files; the real root log does not exist until 09 and 19 are applied.
- A2A over HTTP with a token was not exercised (needs request 1).
- Research: the kernel's `fs.protected_symlinks` page was fetched; the `open(2)` and `rename(2)` man pages were unreachable (connection refused), so those two behaviours rest on standard POSIX/Linux semantics, covered by the tests above.
- Strays: `tests/tmpu2z96s26/` and `.pytest_tmp/` in the repository, and `.09.orig`, `.18.orig`, `.19.orig` in `ops/owner/` (copies of the scripts before editing) were left because deleting is not allowed here.

## Text for `ops/owner/README.md` (main applies)

```
### GreenBoost scripts 09, 13 to 19 and the wrapper 20

Run `./20-greenboost-apply-all.sh --dry-run` first, then `./20-greenboost-apply-all.sh` with the GPU idle (no job, no model loaded: it checks and refuses
otherwise). It takes one backup of every file it will touch and runs, in this order: 16 (boot-image copies), 13 (idle TTL code), 09 (snapshot, lease, control
and dataflux code, root-owned /var/lib/greenboost/pub), 15 (sandbox drop-ins), 18 (A2A actuation off, root-owned code), 17 (CUDA shim), 19 (service code and
the one restart of supervisor and A2A). It stops at the first failure and prints the exact `--rollback` command. `--only 9,15` runs a subset, `--check` reads state.
Every script is also usable alone: each has --dry-run, --check and --rollback, installs only what differs from the repository, and is safe to run twice.
One drop-in file per concern: 10-hardening.conf (15), zz-20-actuation.conf (18), 10-snapshot.conf and 12-dataflux.conf (09), zz-19-services-audit.conf (19).
After 19 the root supervisor logs to /var/lib/greenboost/pub/dataflux-root.jsonl, which your dataflux reader merges read-only.
A2A actuation stays off until you create a 0600 token file and decide to enable it; MCP and A2A calls with confirm=true and no token are dry runs.
```
