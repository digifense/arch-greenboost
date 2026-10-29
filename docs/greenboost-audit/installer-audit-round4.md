# GreenBoost installer audit, round 4 (final, SP41-29), 2026-10-11

Scope: `greenboost_setup.sh` (15,279 lines), `install_module.sh`, `greenboost_boot_guard.sh`, `configure_boot_machine.sh`, `gb_diag_read.sh`, Makefile install targets, `tools/manifest/`, `privsplit/`, `tests/installer/`, and the project's own `/home/ferran/Dev/investing/install.sh`. Inputs: rounds 2 and 3, `shim-patch-build-check.md`, `shim-rt-patches.md`, `docs/room-architecture/shellcheck-sweep.md`. Evidence labels: **measured** (read-only command today), **read** (source, file:line), **ran** (test or container).

Rules kept: no installer run on this machine, no sudo, no systemctl, no module load, no GPU. The only containers were the two gate runs (one at a time, `nice -n 15`, free RAM above 30 GiB). No `rm`, no git change. Patch 0001 was not applied.

## Summary in plain words

The installer is in good shape: the container gate passes twice (install then uninstall leaves a tree identical to the one before, 0 installed paths missing from the manifest), the installer tests pass (24, 14, 29) and the 33 manifest tests pass, and shellcheck finds 0 errors in every installer script.

The final round found one real defect: the new lease client `gb_lease_client.py` was in no install list. `gb_actuation.py`, `gb_synapse.py` and `gb_synapse_mcp.py` import it, so after an install the verbs "run under GreenBoost", the synapse "serve" and "cli_prompt" would fail with `ModuleNotFoundError`. Measured: it is absent from `/usr/local/lib/greenboost` today. Fixed (list entry plus a test). A second defect: the privsplit owner template would stop at `useradd` because the group `greenboost` already exists (measured: gid 972). Fixed. Third: the project's `install.sh` could run `uv sync` under a running replay (measured: three jobs alive now). A guard is added.

What it costs you in practice: nothing now; the replay was not touched. What is not broken: boot, the loaded module, ollama, the A2A gate (`GB_ORCH_ACTUATE=0` in the A2A unit).

Verdict: **safe to reinstall: yes, with two conditions** (section 8): wait until the replay and the other jobs are finished (the project install now refuses while they run), and do not apply patch 0001. The order of steps and rollback are in section 8.

## 1. Rounds 1 to 3, re-verified against the current source

Status: **fixed**, **partly**, **open**, **owner**. Lines in `greenboost_setup.sh` unless named.

### Round 1

| id | status | evidence |
|---|---|---|
| INS-01 ollama keep-alive | fixed | 3224 (delete), 3330 `${GB_OLLAMA_KEEP_ALIVE:-5m}`; installed unit measured 5m (round 2) |
| INS-02 library copy | fixed | `gb_atomic_install`; Makefile 435-444 tmp+mv |
| INS-03 `sed -i` without backup | partly | `gb_backup_once` and `gb_managed_write` where it matters; the rest are line edits in the manifest |
| INS-04 feeder sudoers, host keys | partly | `visudo -c -f` before `mv` (3698, 11668); still `NOPASSWD: /bin/bash` and `/usr/bin/python3` (11668) and `StrictHostKeyChecking=no` at 35 sites |
| INS-05 preview | fixed for uninstall (`--dry-run`); install preview out of scope | round 3, gate step 1 and 3 |
| INS-06 boot image | fixed | 327-361, first-only `.orig` copy at 339 (patch 0007) |
| INS-07 sudoers, `environ` | fixed (validation); R3 open | 3698; `gb_diag_read.sh:23` still `cat /proc/<pid>/environ` of any pid, passwordless by rule |
| INS-08 `eval echo ~` | fixed | `gb_user_home` |
| INS-09 ollama installer | partly | 6336-6341 private dir, optional `GB_OLLAMA_INSTALL_SHA256`; feeders 12077 unpinned |
| INS-10 `lsmod \| grep -q` | fixed | none left; boot guard reads `/sys/module/greenboost` (105); here-strings elsewhere (43, 114 ...); test covers all scripts |
| INS-11 Arch and Rocky drift | partly | uninstall delegates to the main script; their install flows still lag (no boot guard, atomic installs), shellcheck 13 and 22 warnings |
| INS-12 boot guard timeout | fixed | `greenboost-boot-guard.service:14` is 300; 6720 and `configure_boot_machine.sh:75` apply the same sed |
| INS-13 uninstall leaves things | fixed | gate: install then uninstall, tree diff empty; `coverage`: 148 covered, 0 not covered, 6 reviewed |
| INS-14 purge deleted its backup | fixed | 5056 keeps `backup` |
| INS-15 `/tmp` names, pip | partly | root logs in `GB_LOGDIR`; 21 `/tmp/gb_` names remain (feeder scripts); `GB_PIP_CONSTRAINTS` opt-in (5893, 6051) |
| INS-16 GRUB drop-in | fixed | `_gb_grub_dropin_render`, tests 29 |
| INS-17 NVIDIA setting | owner | section 7 |
| INS-18 unsandboxed units | partly | installer units unchanged (3092-3185); owner drop-ins harden a2a and the boot guard |
| INS-19 hardware preset | owner | section 7 |
| INS-20 Secure Boot | partly | warning only, `gb_warn_secure_boot` 7012-7013, no signing |
| INS-21 empty sysctl backup | fixed | 4609 `sysctl -a -e` |
| R1 timeout | fixed | INS-12 |
| R2 Makefile | partly | `cp $(NETD)` and the 32-bit audit copy are not atomic (not mine) |
| R3 `environ` | open | request kept |

### Round 2 (R2-xx)

| id | status | evidence |
|---|---|---|
| R2-01 `local ... _empty=$(( _filled ))` | fixed | split in two at 3633-3634, 14652-14653, 14740-14741 (patch 0014); not re-run on a box without build dependencies |
| R2-02 sysctl double writer | **owner**, open | `_tune_persist_sysctl` 7395 still rewrites the file with 3 keys; patch 0001 not applied (section 7) |
| R2-03 `--ignore-errors` | fixed | 4609 |
| R2-04 token and synapse dir purge | fixed | 5056 |
| R2-05 INS-10 re-opened | fixed | see INS-10 |
| R2-06 build before purge | fixed | `_gb_preflight_build` 6512, called at 6553 and 14841 |
| R2-07 unattended with live GPU jobs | fixed | 6461-6463 refuses without `GB_ASSUME_YES=1`; but see R4-04 on what counts as a live job |
| R2-08 synapse servers not restarted | open | only ollama and llama-server go into `GB_STOPPED_SERVICES` (4891); `_gb_stop_synapse` 4788 |
| R2-09 19 `systemctl restart` | open | count still 19; no `GB_NO_RESTART` |
| R2-10 uninstall | fixed | round 3 |
| R2-11 purge not restorable | open | `_gb_backup_create` 4599 unchanged in scope |
| R2-12 line-wise edits of foreign drop-ins | open | 3229-3252 |
| R2-13 login-shell exports, `.pth` | open (idea) | `GB_PTH_ROOTS` opt-in exists (5714) but is not the default |
| R2-14 `git pull` then `exec` | open | 1740-1795 |
| R2-15 initrd backup | fixed | 339 |
| R2-16 turboquant edit of a stamped file | open | |
| R2-17 `pkill -9 -x greenboost-netd` in `install-libs` | open | Makefile 435, 487 |
| R2-18 `dkms autoinstall &>/dev/null` | open | 6709 |
| R2-19 `cuda-toolkit` unprompted | partly | 695 still unprompted; round 3 made a failure a warning |
| R2-20 non-atomic heredoc writes | open | 29 `cat >` sites |
| R2-21 `/tmp/gb_*` | partly | see INS-15 |
| R2-22 pid file kill as root | partly | the unload path checks owner and command line (4430-4433); the start path at 6358 is unchanged |
| R2-23 rsync owner | fixed | `--no-owner --no-group` 5506-5585 |
| R2-24 umask | fixed | 36 `umask 022` |
| R2-25 `ld.so.preload` block | open | top-of-script block still rewrites for any root call |
| R2-26 A2A actuation default | fixed (a2a); supervisor ships 1 by design | 3185 `GB_ORCH_ACTUATE=0` (a2a); supervisor unit 3124 `=1` and `GB_OS_TUNE=1`, measured live today |
| R2-27 firewall and swap file never closed | open | uninstall removes the swap file (round 3); no firewall rollback |
| R2-28 SC1087 | fixed | 0 shellcheck errors |
| R2-29 privsplit user and units | partly | an owner template exists (R4-02); not part of the installer or manifest |
| R2-30 ownership boundary | open (note) | |

### Round 3

All nine container-found bugs stay fixed (gate green twice). `uninstall --dry-run`, the no-prompt uninstall, `install_module.sh --uninstall` and the idempotent second uninstall pass.

## 2. What changed since round 3

`git diff` (read-only) on the five installer files: 1,068 insertions and 270 deletions, all of it uncommitted. Patch state (`git apply --check` forward and reverse, plus source reading): applied 0002, 0003, 0005, 0007 to 0011, 0014, arbiter-0001; 0004, 0006, 0012, 0013 are in the source (a later edit stops the reverse check from matching). Not applied: 0001 (owner decision), shim-0004, shim-0005, and `patches/0003-shim-free-ordering...` (the shim patches are not installer patches; the build check applies cleanly, 23 warnings before and after).

New since round 3 and relevant to an install:

- New Python modules `gb_lease.py`, `gb_lease_client.py`, `gb_damon.py`, `gb_evict_policy.py`, `gb_prefix_guard.py`, `gb_snapshot.py`, `gb_thrash.py`: all but `gb_lease_client.py` are in the install list. Python import check over the 84 listed modules: `gb_lease_client` (imported by `gb_actuation.py:415`, `gb_synapse.py:5014`, `gb_synapse_mcp.py:552`, unguarded) was missing. `gb_supervisor.py` and `gb_vitals_helper.py` are installed by their own step (3063-3067).
- `privsplit/` (helper, client, units, owner template): not installed by the installer.
- Four MCP servers are registered by `cmd_register_mcp` (6237-6240) plus the CLI one (6284); the list matches the files.
- The manifest was regenerated after the fix (173 entries, coverage 148/0/6).

## 3. New findings

| id | sev | what | evidence | status |
|---|---|---|---|---|
| R4-01 | high (latent, broke the lease path on any fresh install) | `gb_lease_client.py` not in `_py_files`; unguarded imports in `gb_actuation`, `gb_synapse`, `gb_synapse_mcp` | measured: not in `/usr/local/lib/greenboost`; `checks/check_python_manifest.py` reported it as blocking; also absent from owner scripts 09 (FILES line 24) and 19 (line 30) | **fixed**: `greenboost_setup.sh:5337` now `gb_snapshot.py gb_lease.py gb_lease_client.py`; test added at `tests/installer/test_static_and_grub.sh:39`. **Request** (not my files): `ops/owner/09-greenboost-snapshot.sh` FILES must list `gb_lease_client.py`, and 19 must copy it before `gb_actuation.py` goes in |
| R4-02 | medium | `privsplit/install-privsplit.sh.template` runs `useradd --user-group greenboost`, which fails when the group exists; the installer creates that group (gid 972, member the owner, measured) | read, measured | **fixed**: `--gid greenboost` when the group exists; `--dry-run` shows it |
| R4-03 | medium | the privsplit socket is `SocketGroup=greenboost` mode 0660; the owner is in that group, so every member of the cluster-key group can call the root helper verbs | `units/greenboost-root-helper.socket`, `getent group greenboost` | open (design note: the verb list is the boundary; decide before the brain switch) |
| R4-04 | medium | the installer's live-job detection (6405-6440) looks at shim mappings, `nvidia-smi` compute apps and llama-server, `ollama runner`, `gen_i...` names. A trading-engine job or replay is not a shim holder, so it is shown as "unrelated" and an unattended run proceeds. It never reads the arbiter lease directory | read; no `lease` reference in the installer | open (idea): refuse when `gb_lease` reports a holder, or `/tmp/invest-gpu.lock` (what `ops/owner/20` guard a does) is held; until then use `ops/owner/20`, which has both guards |
| R4-05 | low | installer tests leave `/tmp/gbinst.*` sandboxes (20 of them now, 36 to 40 KB each, `/tmp` is RAM) | `tests/installer/lib.sh:11`, `ls /tmp` | open (not removed: no `rm` outside the harness); add a trap in `run.sh` when removal is allowed |
| R4-06 | info | `cmd_register_mcp` runs the assistant CLI's `mcp add --scope user` for the invoking user, which writes that CLI's default config directory; with several account directories the servers may land in another one than the owner's | 6268, 6284 | open (note) |
| R4-07 | info | `lib/gb_*.sh` have shellcheck SC2148 (no shebang, sourced files): 3 errors only when shellchecked standalone | shellcheck | no action (they are sourced; the sweep uses `-x` from the callers) |

Counts: 1 high, 3 medium, 1 low, 2 info (all new in this round: R4-01 and R4-02 fixed, R4-03 to R4-07 open).

## 4. Gate, tests, static checks (ran)

| check | result |
|---|---|
| `tests/installer/container_gate.sh ~/.cache/gb-final-gate` (before the fix) | `GATE-EXIT=0`, 10 PASS; 8,573 paths before, 3,634 added, 0 not in the manifest; `install_module.sh` install and uninstall: tree diff empty |
| same, `~/.cache/gb-final-gate/after-fix` (after R4-01) | `GATE-EXIT=0`, 10 PASS; 3,635 added (the new module), 0 not in the manifest |
| `tests/installer/run.sh` | write primitives 24, initramfs 14, static and GRUB 29 (28 plus the new check), 0 failed |
| `python3 -m unittest discover -s tools/manifest/tests` | 33 tests OK (before and after regenerating the manifest) |
| `gbmanifest.py coverage` | 148 covered, 0 not covered, 6 reviewed, 19 not applicable |
| `bash -n` | clean on the five installers, boot guard, `gb_diag_read.sh`, Arch, Rocky, `fix_build_ownership.sh`, `lib/*.sh`, the privsplit template, `tests/installer/*.sh`, `install.sh` |
| shellcheck 0.11.0 `-x` | errors 0 on every installer script. Warnings: main 76, Arch 13, Rocky 22, `install_module.sh` 0, boot guard 0, `configure_boot_machine.sh` 0, `gb_diag_read.sh` 0, privsplit template 0, `install.sh` 0 |
| fake-card arbiter tests (`test_gb_lease.py`, `test_gb_lease_arbiter.py`, `test_gb_lease_client.py`, `test_gb_actuation_lease.py`) | 61 passed, 0.6 s, no GPU |
| `checks/check_python_manifest.py` | blocking before the fix, clean after |

Not done in this round: R2-01 on a box with the build dependencies missing (apt is stubbed in the gate), real DKMS, module load, a reboot, Arch and Rocky installs, the Makefile outside the install targets.

## 5. The project's own `install.sh` (`/home/ferran/Dev/investing/install.sh`)

| question | answer | evidence |
|---|---|---|
| idempotent? | yes: `uv sync --inexact`, `pnpm install --frozen-lockfile`, `tauri build`, then overwrite of the `.desktop` and icon | lines 93-100, 105-122 |
| never runs sudo? | yes: `sudo` appears only inside echoed hints (`sudo apt|nala install ...`) | grep |
| `ops/system-deps.apt` | read with `dpkg -s`; missing required packages stop the script with one hint line, optional ones are a note; `nala` is preferred when present; nothing installs | 80-91 |
| missing docker or git | both are in the tool list (64); the script prints the missing names and exits 1 before any change. `--no-build` skips the list (docker and git are not needed to reinstall the launcher) | 62-72 |
| failure paths | the engine import check (96) happens after `uv sync` and says "nothing was stopped"; a failed pnpm or tauri step stops under `set -e` before the launcher is touched | 92-100 |
| leaves the running engine and replay alone? | **not fully**: after the build, `stop_old` (125) sends TERM then KILL to this checkout's `invest serve` and `invest copy daemon` and the window, and restarts the user service `invest-copy.service`; then it reopens the window if it was open. That is the documented update behaviour, not a bug, but it is a restart. Jobs (own process group) are not signalled | 28-49 |
| `uv sync` under a running replay | measured today: `replay-stock-ext` (pid 3916151), `panel`, `rec` are alive and run `engine/.venv/bin/python3`. Before this round nothing stopped `uv sync` from replacing packages under them | `engine/var/jobs/*/job.json` |
| edge | `mine()` matches any process whose command line contains the binary path (an editor or `tail` with that path in its arguments would be killed by `stop_old`) | 29 |

Guard added (the only edit to this file): `live_jobs()` reads every `engine/var/jobs/*/job.json`, keeps the states `preflight`, `running`, `pausing`, `resuming` (the engine's own `ACTIVE` tuple in `jobs.py:38`) and requires the recorded pid to still have the recorded `/proc` start time (the engine's `pid_matches`). Before step 1 the script now prints the live jobs, "Nothing was changed", and exits 3, unless `--force` is given (then it warns and continues). `--force` can appear anywhere; `--help`, `--uninstall` and `--no-build` are unaffected. Ran: with the three live jobs it refused with rc 3 before touching anything; `bash -n` and shellcheck are clean. The engine pid itself (`invest serve`) is not a reason to refuse: the script replaces it at the end by design, and jobs are independent processes.

Recommendation for the owner (not done, a behaviour choice): make `stop_old` skip, or ask, when `live_jobs` is not empty, so that a `--no-build` reinstall also leaves a running engine alone.

## 6. Coexistence with the other GPU clients (read-only reasoning plus the fake-card tests)

| client | what the installer does to it | verdict |
|---|---|---|
| trading engine and replay | not a shim holder, so not detected as a GPU user (R4-04). `uv sync` is a separate script (section 5, guarded). `.pth` and `sitecustomize.py` are written into the invoking user's conda envs and `PYTHONPATH` is exported in login shells (R2-13) | do not run the installer while a replay runs; ops/owner/20 refuses on the engine GPU lock |
| owner session hook | no direct effect; it reaches the card through `gb_lease_client`, which was not installed (R4-01) | fixed; with `GB_LEASE_OFF` unset a missing module is a hard error, so the fix matters |
| ollama | up to 7 `systemctl restart ollama` (R2-09), drop-in edits (R2-12), keep-alive now 5m | restart interrupts a request in flight; open |
| gb-synapse | the purge stops its servers and does not bring them back (R2-08); the lease wraps each serve | open: re-serve by hand after a reinstall |
| RAG | no restart, same `PYTHONPATH` exposure | no change |
| desktop (Invest Desk window) | `install.sh` restarts it; greenboost installer does not touch it | note |
| arbiter | the installer takes no lease and does not read the lease directory; it ships `gb_lease.py` and now the client. The 61 fake-card tests pass (busy holder, queue, block flag, no-fit, budgets, held env, repair) | gap R4-04 stays open |

## 7. The two open owner decisions

### Patch 0001 (sysctl persist keeps the definitive file)

What it does: `_tune_persist_sysctl` (7395) would stop rewriting `/etc/sysctl.d/99-zzz-greenboost.conf`, so the long definitive block of `cmd_tune_sysctl` (7800 onward) would apply at the next boot, notably `vm.overcommit_memory = 1` and `vm.max_map_count = 2147483642` (read at 7857-7864).

Evidence against applying it as is (measured today):

- The machine has run for weeks on the thin file: `vm.overcommit_memory = 0`, `vm.max_map_count = 1048576`, `vm.min_free_kbytes = 1048576` (from `95-greenboost-t2.conf`), swappiness 10. The T2 pool, ollama and the replay work with it.
- `CommitLimit` is 65.8 GB and `Committed_AS` is 94.4 GB: mode 0 (heuristic) accepts this; mode 1 removes the last refusal, so a runaway allocation (replay with 8 workers, a model load) ends in the OOM killer, not in a failed `malloc` that the process can handle. RAM is 62 GiB with 33 GiB swap.
- 1,048,576 mappings is already 16 times the kernel default of 65,530; 2,147,483,642 buys nothing a real model needs (the comment says "any realistic case") and makes a leak of mappings unbounded.
- The supervisor runs with `GB_OS_TUNE=1` and actuates `vm.*` at run time (unit 3124-3125, measured live), so the file is a boot floor, not the last word.

Recommendation: do **not** apply 0001. Keep the machine as measured and make the code say the same thing: remove `vm.overcommit_memory = 1` and set `vm.max_map_count = 1048576` in the long block of `cmd_tune_sysctl` (7857-7864), keep the compaction and cache-pressure lines, and then let `tune` leave a file that already has the definitive header alone (the 0001 guard). If the owner wants mode 1 for a reason beyond what is measured (a model refused at load with "cannot allocate memory"), try it live first with `sysctl vm.overcommit_memory=1`, watch one soak, then persist it. Reversible either way: delete the file and `sysctl --system`.

### INS-17 (NVIDIA `PreserveVideoMemoryAllocations`) and INS-19 (hardware preset)

INS-17. The installer writes `/etc/modprobe.d/99-nvidia-greenboost.conf` with `NVreg_PreserveVideoMemoryAllocations=0` (3425-3428) for a faster shutdown. Measured: `/etc/modprobe.d/nvidia-graphics-drivers-kms.conf` sets `=1`, the kernel command line sets `nvidia.NVreg_PreserveVideoMemoryAllocations=1`, and the loaded driver reports `PreserveVideoMemoryAllocations: 1`. The installer's line is dead configuration: it never takes effect here, so the claimed 10 to 30 s shutdown gain is not delivered, and the file contradicts the distro's own suspend support. Were the other two settings removed, `=0` would stop the driver from saving GPU memory across suspend and resume, which breaks every GPU client after a resume. Recommendation: stop writing the file (delete step 2c at 3422-3430 and its uninstall line), and if the owner has a real shutdown stall, handle it with a measured fix on the kernel command line in the one place that already wins. Reversible: the file is a manifest entry and uninstall removes it.

INS-19. `set_owner_workstation_params` (2938) hard-codes this machine (RTX 5070 12 GB, 14900KF, 64 GB DDR4, 4 TB NVMe). It is reached only with `--owner-workstation` in full mode (14822-14828); the default path is `detect_hardware`. Risk is low. Recommendation: keep it as an explicit opt-in, run `detect_hardware` as well and print a warning when a preset value differs from the detected one (a preset that is wrong for a replaced GPU or RAM change should not be silent); no default change.

## 8. Verdict and the order of owner steps

**Safe to reinstall now: yes, conditionally.** Conditions: (1) the replay (`replay-stock-ext`) and the other jobs have finished or are paused (the `install.sh` guard and `ops/owner/20` guard a both refuse otherwise); (2) patch 0001 stays unapplied; (3) `gb_lease_client.py` reaches `/usr/local/lib/greenboost` (the main installer now installs it; owner scripts 09 and 19 do not, see R4-01).

Steps (the owner runs them; nothing here was run by an agent):

1. Finish or pause the replay. Check: `grep -l running /home/ferran/Dev/investing/engine/var/jobs/*/job.json` lists live job records (the install.sh guard also checks the pid).
2. `/home/ferran/Dev/investing/ops/owner/00-preflight.sh`.
3. `/home/ferran/Dev/investing/ops/owner/20-greenboost-apply-all.sh --dry-run`, then `--check`, then `20-greenboost-apply-all.sh` (order 16, 13, 09, 15, 18, 17, 19; one backup under `/var/lib/greenboost/apply-backups/<stamp>/`; the single restart is in step 19).
4. Only if the full installer is wanted: `sudo ./greenboost_setup.sh uninstall --dry-run` (changes nothing), then `sudo ./greenboost_setup.sh full-install` with no `GB_ASSUME_YES`; afterwards `sudo greenboost restore` is available (the pre-install snapshot now holds the sysctl state). Then re-serve any gb-synapse model by hand (R2-08).
5. Install the helper only after the above is verified: `privsplit/install-privsplit.sh.template --dry-run`, then run it as root; the brain switch stays a manual second step (privsplit README).
6. Verify (round 2 list, still valid): `/etc/greenboost/a2a.token` and `/etc/greenboost/synapse/` still exist; `ls /usr/local/lib/greenboost/gb_lease_client.py`; the new backup's `sysctl_state.conf` is not empty; `systemd-analyze security` for the three units; one reboot with the boot guard check.
7. Then, from the project: `/home/ferran/Dev/investing/install.sh` (guarded; `--force` only on purpose).

Rollback, in order of reach: `ops/owner/20-greenboost-apply-all.sh --rollback [STAMP]` (reverse order of the scripts applied); `ops/owner/99-rollback.sh` (earlier work); `sudo greenboost restore` (governor, scheduler, sysctl snapshot); `sudo ./greenboost_setup.sh uninstall` (removes what the install wrote; proven in the container by an empty tree diff; keeps the dataflux history and the `video` group membership); `install-privsplit.sh --rollback` (helper units; leaves the `greenboost` user); `/var/lib/greenboost/initrd-prev/*.orig` holds the first copy of the boot image from before GreenBoost; `16-initrd-safety-net.sh` copies are never overwritten.

## 9. Files changed in this round

| file | change |
|---|---|
| `greenboost_setup.sh` | `gb_lease_client.py` added to the install list (5337) |
| `privsplit/install-privsplit.sh.template` | `useradd` uses the existing group |
| `tests/installer/test_static_and_grub.sh` | new check: every imported module is in the install list |
| `tools/manifest/manifest.json` | regenerated for the new installer sha |
| `/home/ferran/Dev/investing/install.sh` | live-job guard and `--force`, help text |
| `docs/greenboost-audit/installer-audit-round4.md` | this file |

Gate output: `~/.cache/gb-final-gate/` (before the fix) and `~/.cache/gb-final-gate/after-fix/`.

## 10. Decisions applied (SP41-54)

1. Sysctl (R2-02): patch 0001 was not applied. The long definitive block of `cmd_tune_sysctl` is deleted. `cmd_tune_sysctl`, `tune` and the install path now all go through `_tune_persist_sysctl`, so the file is the same 172 bytes every time (swappiness 10, dirty_ratio 40, dirty_background_ratio 10). No new tunable was added: `vm.overcommit_memory` stays at the kernel default (0) and `vm.max_map_count` at its current value (1048576, set outside this file). The feed/connect network lines stay an idempotent append. Help text for `tune-sysctl` and the code comments now say this.
2. INS-17: the installer no longer writes `/etc/modprobe.d/99-nvidia-greenboost.conf` (`NVreg_PreserveVideoMemoryAllocations=0`). The driver here reports 1 from the distro file and the kernel command line, so the file was dead. Uninstall and purge still remove a file left by an older install.
3. Manifest regenerated (170 entries): one writer for the sysctl file, no nvidia file entry except the two removal entries. `gbmanifest.py` now folds guarded idempotent appends into the file entry it follows; two tests replaced (one writer, no nvidia write).
4. Checks: `bash -n` and `shellcheck -S error` clean; `tests/installer/run.sh` 4 scripts all pass (new `test_sysctl_equal.sh`, 7 checks: install-written equals tune-written byte for byte); manifest tests 34 OK; `gbmanifest.py coverage` 0 not covered; container gate exit 0 (empty tree diff after install and uninstall, 0 paths outside the manifest).
