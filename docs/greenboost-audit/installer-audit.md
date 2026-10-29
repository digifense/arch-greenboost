# GreenBoost installer audit (GA5), 2026-10-10

Scope: `greenboost_setup.sh` (14,995 lines when the audit started, not 3,900), `greenboost_setup_arch.sh` (1,449), `configure_boot_machine.sh` (101), `greenboost_boot_guard.sh` (read as part of the boot path). `install_module.sh`, `greenboost_setup_rocky.sh`, `fix_build_ownership.sh`, the Makefile and `gb_diag_read.sh` belong to other owners or were out of reach; they are named under "not checked".

Evidence labels: **measured** (a read-only command on this machine, today), **read** (source), **inferred** (reasoned, not run). No sudo, no restart, no module load was used. Nothing outside the repository and `/home/ferran/Dev/investing` was written.

## Summary in plain words

The installer is a 15,000-line script that rebuilds and rewrites a large part of `/etc`, `/usr/local`, the boot image and GRUB with `set -euo pipefail` and no preview mode. It is carefully written in many places (the boot guard, the initramfs exclusion, the live-GPU check), and I found nothing that makes this machine unbootable on its own: the GRUB change is a kernel-parameter drop-in, and a bad preload library is ignored by the loader, not fatal. What I did find is a set of places where it replaces files non-atomically, edits files it does not own without a backup, cannot show you what it is about to do, and leaves things behind when it uninstalls.

What this costs you in practice: nothing is failing today. The risk is at the next reinstall: a copy interrupted at the wrong second, a hand-edit of the Ollama drop-in silently overwritten, a boot image regenerated with no way back.

What is NOT broken: the kernel module and shim installed on this machine, the Ollama drop-in (keep-alive is already 5m), the DKMS signing (Secure Boot is off here, and DKMS signs the module anyway).

The fixes I could prove are in the scripts, with tests. The ones that change the installed system are owner scripts 15 and 16 (not run).

## Findings

Severity is the damage if it goes wrong at the next install, not how likely it is. Status: **fixed** (in the scripts, tested), **partly**, **open**, **request** (needs a file I do not own).

| id | sev | what | evidence | fix | status |
|---|---|---|---|---|---|
| INS-01 | medium | The base `ollama.service` still carries `OLLAMA_KEEP_ALIVE=-1`; `sys-configs` injected it with `sed`, and `gen-inference-config` printed it. Only the drop-in's `5m` hides it. | measured: `/etc/systemd/system/ollama.service:11`; read: `greenboost_setup.sh` `cmd_install_sys_configs`, `cmd_gen_inference_config` | both now use `${GB_OLLAMA_KEEP_ALIVE:-5m}`; owner script 15 fixes the installed base unit | fixed in source; installed unit via script 15 |
| INS-02 | high (medium here) | `cp "$audit_src" "$audit_dest"` rewrites `libgreenboost_audit.so` in place. That file is the one `/etc/ld.so.preload` maps into every process. A process starting mid-copy maps half a library; a process that has it mapped can get SIGBUS. The main `cmd_install` already does tmp+rename; this one call did not. | read: sys-configs step 6; measured: `/etc/ld.so.preload` is absent today, so no process maps it now | `gb_atomic_install` (temp file in the same directory, `install -m`, `mv -f`) | fixed, tested (inode changes, old reader still sees old bytes) |
| INS-03 | high | Files the installer does not own are edited in place with no backup: `sed -i` on `/etc/systemd/system/ollama.service`, on **other people's** drop-ins (it deletes any line naming one of 22 variables), on `vllm.service` and `text-generation-inference.service`. The "managed file, do not edit" drop-in `99-greenboost.conf` is overwritten with `>` and no hand-edit check. | read: sys-configs 1, 1b, 1c; the 38 `sed -i` in the script | `gb_backup_once` (first copy only, `.gb-orig`, never overwritten) before each `sed -i`; `gb_managed_write` (atomic, hash stamp on the last line, a mismatch or an unstamped older file is kept as `.gb-prev-<time>` and a warning names it, identical content is a no-op) for `99-greenboost.conf` and the GRUB drop-in | fixed for those files; the other managed files (units, udev, modprobe, sysctl, profile.d) still use `cat >` |
| INS-04 | high | `feeders setup-sudo` writes `<user> ALL=(root) NOPASSWD: /bin/bash` and `/usr/bin/python3` on the feeder: passwordless root for that account. It sends the sudo password over `ssh -o StrictHostKeyChecking=no`, and 35 call sites across the script do the same, although `_gb_ssh_opts` (pinned or accept-new host keys) exists and says it replaces them. The file was validated only after being written. | read: `cmd_feeders_setup_sudo`; measured: `/etc/greenboost/cluster.conf` lists feeder `192.168.50.246 omen ferran`, so the path is live for this owner | the remote command now writes `.greenboost.new`, runs `visudo -c -f`, and only then renames | **partly**: validation fixed. Scope (`NOPASSWD: ALL` shell) and host-key checking are open: the replacement needs a feeder to test on |
| INS-05 | high | No preview anywhere. Counted in the script: 38 `sed -i`, 115 `rm`, 48 mutating `systemctl`, 30 heredoc writes to files, 17 `update-grub` mentions, 5 boot-image regenerations. The only `--dry-run` is `gen-inference-config`. A preview you cannot trust is worse than none, so I did not add a flag that covers only some commands. | measured by grep | write primitives honour `GB_DRY_RUN=1` (used by the tests, deliberately not a user flag); the real fix is the plan-then-apply design below | open (design) |
| INS-06 | medium | `gb_initramfs_regen_one` ran the generator with all output sent to `/dev/null`, kept no copy of the previous image, and treated exit 0 as success. A generator that exits 0 with a truncated file (full `/boot`) leaves GRUB nothing to load for that kernel. | read; measured: `/boot` is 2.0 GB with 443 MB used, images are 46 to 48 MB mode 0600 | previous image copied to `/var/lib/greenboost/initrd-prev` (off `/boot`, only if 2x free), the new one must be non-empty and listable, otherwise the old one is put back; generator log kept | fixed, tested with fake generators (good, truncating, failing) |
| INS-07 | medium | `/etc/sudoers.d/greenboost-diag-read` was written, then validated with `visudo`; a bad file would sit in place until removed. `gb-diag-read environ <pid>` prints any process's environment as root with no password, so it discloses any token in any process. | read; measured: both files are installed | validated in a dot-named temp file, renamed only if valid. The `environ` exposure is a request (file `gb_diag_read.sh` is not mine): restrict it to the owner's own processes or drop `environ` | fixed (validation); request R3 |
| INS-08 | low | `eval echo "~${SUDO_USER}"` in two places. | read | `gb_user_home` (`getent passwd`) | fixed, tested with a hostile name |
| INS-09 | medium | The optional Ollama install (opt-in `GB_INSTALL_OLLAMA=1`) downloaded `https://ollama.com/install.sh` to the fixed name `/tmp/gb_ollama_install.sh` and ran it as root, locally and on every feeder, with no pin. | read; measured: `fs.protected_regular=2` and `protected_symlinks=1` already stop the classic pre-planted-file attack on this machine | private `mktemp -d`; optional `GB_OLLAMA_INSTALL_SHA256` pin (no default pin: the URL serves whatever is current) | partly: location fixed; an unpinned script run as root remains, by owner opt-in |
| INS-10 | medium | `lsmod \| grep -q` under `set -o pipefail` (5 sites: 4 in the Arch script, 1 in `configure_boot_machine.sh`). The main script documents this exact bug (grep exits at the first match, lsmod gets SIGPIPE, the module reads as absent) and fixed it there. The other 15 `\| grep -q` pipelines in the main script are over small outputs; `dmidecode ... \| grep -qi` (ECC detection) can false-negative, with no effect beyond a wrong label. | read | `gb_module_loaded` in the Arch script; `grep -q ... <<< "$(lsmod)"` in `configure_boot_machine.sh` | fixed, covered by a static test |
| INS-11 | high | The Arch script says in its header that it "execs into greenboost_setup.sh" so fixes land automatically. It does not: it has its own `cmd_install`, `do_purge`, `cmd_install_sys_configs`, `cmd_tune_grub` and 30 more functions (see drift list). It has no initramfs exclusion (0 mentions of initramfs or mkinitcpio, against 69 and 5), no boot guard (0 against 16), no `gb_atomic`/backup logic. The 2026-08-21 stale-module incident fix exists only in the Debian script. | measured by grep and function-length comparison | none: cannot be tested here (no Arch machine) and a half-ported fix is worse | open |
| INS-12 | low | Three versions of the boot-guard unit: repo file says `TimeoutStartSec=60`, the main installer rewrites it to 300 after copying, `configure_boot_machine.sh` copied the 60 version and added no dataflux path. | measured: installed unit has 300 and the dataflux `Environment=`; read: all three scripts | `configure_boot_machine.sh` applies the same `sed` as the main script | partly; request R1 (change the repo unit to 300) |
| INS-13 | medium | Uninstall does not undo the install. Never removed by `do_purge`/`uninstall`: `/usr/local/sbin/greenboost_boot_guard.sh`, `/usr/local/sbin/gb-diag-read` and `/etc/sudoers.d/greenboost-diag-read`, `/etc/tmpfiles.d/greenboost.conf`, the eBPF tracer, `99-greenboost-feed.conf`. The sudoers rule outliving the script it permits is the one that matters. `ops/owner/99-rollback.sh greenboost` restores two files (`libgreenboost_vmm_override.so`, `gb_vitals_helper.py`) from the newest `.bak-*`. | read: removal greps return 0 `rm` lines for these paths; measured: all of them are installed today | design: a manifest that `uninstall` walks (below). Not patched piecemeal because the purge runs as part of every reinstall | open |
| INS-14 | medium | Full Install takes a backup (`_gb_backup_create`) and then the purge runs `rm -rf /etc/greenboost`, which deleted the backup it had just made. The backup that survives is the one `cmd_install` takes after the purge. The backup is also thin: grub, ld.so.preload, a sysctl dump, governor, one NVMe scheduler, an `override.conf`; it has no units, no drop-ins, no udev/modprobe/sysctl files. | read: `cmd_full_install` order (backup line 14665, purge 14720); measured: one backup directory, and its `sysctl_state.conf` is 0 bytes | the purge keeps `backup/` across the wipe | fixed (static test); the content gap is part of the manifest design |
| INS-15 | medium | `pip install` runs as root with no pins or hashes: `"$_src[mcp,rag]"` pulls sentence-transformers and torch (multi-GB) into `/usr/local/lib/greenboost/cli-venv`; the synapse engine installs more; only `sglang_kernel==0.4.5+cu130` is pinned. An sdist's build step runs as root. About a dozen predictable `/tmp/gb_*.log` files are written as root (harmless here because of `protected_regular`). `python3.14` is not hardcoded in the scripts (the venv uses the system `python3`; `_gb_resolve_ml_python` picks 3.13/3.12/3.11 for the heavy engine): the `python3.14` path you saw is the system interpreter's directory name inside the venv. | read; the pip lines | not changed: needs a constraints file with hashes built from a working install, which is a decision for the owner | open |
| INS-16 | medium | GRUB drop-in written with `>` then `update-grub 2>&1 \| grep -v '^$' \| sed`. grub-mkconfig sources `/etc/default/grub.d/*.cfg` as shell, so a syntax error there makes every later `update-grub` (every kernel upgrade) fail; and under pipefail an `update-grub` that prints nothing would itself read as failure. The bad-flag case needs a bad rendered flag; today's flags are constants and the live file is valid. | read; measured: live `/proc/cmdline` carries all five flags and the drop-in sources cleanly | rendered text is checked with `bash -n`, written atomically, `update-grub` output goes to a log, and a failed `update-grub` puts the previous drop-in back | fixed, tested (render, idempotency, source, injection rejected) |
| INS-17 | medium | Contradictory NVIDIA setting: the installer writes `options nvidia NVreg_PreserveVideoMemoryAllocations=0` ("shutdown fix") but the kernel command line already has `nvidia.NVreg_PreserveVideoMemoryAllocations=1`, and the loaded module reports `1`. The installer's fix is silently overridden. | measured: `/sys/module/nvidia/parameters/NVreg_PreserveVideoMemoryAllocations` = 1; `/proc/cmdline`; `/etc/modprobe.d/99-nvidia-greenboost.conf` | not changed. `=1` is what suspend/resume wants (inferred); the owner decides whether the shutdown hang the comment describes is real on this card | fixed: the modprobe file is no longer written (covered by test_sysctl_equal.sh) and the effective value is 1 (`/proc/driver/nvidia/params`, verified 2026-10-28) |
| INS-18 | medium | The three root services have no sandboxing: `systemd-analyze security` 9.6 (a2a), 9.6 (supervisor), 9.5 (boot guard), all `User=` empty (root) with the full capability set. The a2a gateway exposes `run_under_greenboost`, which runs a command, so a compromise of the loopback port is a root command. Least privilege per service is limited by what each does: the supervisor tunes governor, GPU clocks and sysctl; a2a kills processes and writes `/etc/greenboost`; both read `/tmp/greenboost_shim_stats` (so `PrivateTmp` would break them). | measured: `systemctl show`, `systemd-analyze security`; read: `gb_actuation.VERBS` | owner script 15 adds only options that cannot change behaviour (`NoNewPrivileges`, `LockPersonality`, `RestrictSUIDSGID`, `ProtectHostname`, `ProtectClock`, plus `ProtectControlGroups` on the boot guard). Offline score: a2a 9.4 to 8.7, boot guard 9.4 to 8.4. The supervisor is untouched. A real reduction needs a2a to run as the owner with ambient capabilities: a redesign, see SEC findings | partly (script 15, not run) |
| INS-19 | low | `--owner-workstation` applies a hardcoded preset (i9-14900KF, RTX 5070, 64 GB, golden cores 4-7, `GB_OLLAMA_CTX=131072`, virt 51 GB). The repo's own rule forbids hardware-shaped constants. It is opt-in and the live install did not use it (live context 32768, virtual 43,008 MB). Driver version is detected and recorded but never checked against a floor; compute capability only toggles the Blackwell flag. | read; measured: live drop-in values | not changed | open (low) |
| INS-20 | low | Secure Boot: the installer has no MOK handling (0 mentions). On a Secure Boot machine without an enrolled key the module builds and then fails to load; the boot guard would retry `dkms install --force` on each boot. It cannot block boot. Here Secure Boot is off and DKMS signs the module anyway (signer "ncore Secure Boot Module Signature key"). | measured: `mokutil --sb-state`, `modinfo greenboost` | none | open (note) |
| INS-21 | info | `sysctl` backup is empty and the `--restore` path restores only governor, scheduler and that empty file; "rollback" is therefore narrower than its name. | measured: 0-byte `sysctl_state.conf` | covered by manifest design | open |

## Bootability: what can and cannot leave the machine unbootable

I could not prove "cannot", so each path is listed with what it needs to go wrong.

| step | worst case | why the boot survives (or does not) |
|---|---|---|
| initramfs regeneration | a bad image for a kernel | before: no copy, no check. Now: copy off `/boot`, sanity check, automatic restore. GRUB can always pick another installed kernel entry. read + tested with fakes, not on a real `/boot` |
| initramfs exclusion (`omit_drivers+=" greenboost "`, a dracut module, an initramfs-tools hook) | the image lacks a needed driver | it omits only `greenboost`. The hook is installed for both generators. read |
| GRUB drop-in | bad kernel parameters; a syntax error breaking `update-grub` | parameters are tuning only (`skew_tick`, `nohz_full`, `rcu_nocbs`, THP); live boot has used them. A syntax error stops updates, not booting; now pre-checked and rolled back. read + measured + tested |
| `/etc/ld.so.preload` | a broken library listed there | glibc skips a preload it cannot load ("cannot be preloaded ... ignored", ld.so(8)); the installer also strips stale entries at the top of the script. inferred from the man page, absent on this machine |
| `/etc/fstab` | a swap line for a missing file | appended with `nofail`, so a missing swapfile does not stop boot. read |
| boot guard | holds boot | `TimeoutStartSec=300` (installed) with `Before=sysinit.target`: a hung DKMS build could delay boot up to 5 minutes, then it is killed; every script path exits 0. A delay, not a brick. read; the 300 s is a measured installed value |
| AppArmor `unix-chkpwd` override | login/sudo denials | a local override file only adds `mr` rules; the global `abstractions/base` injection that breaks snaps is opt-in (`GB_APPARMOR_FULL_INSTALL=1`). read |
| DKMS autoinstall | no module for a new kernel | boot guard rebuilds; no module means no GreenBoost, not no boot. read |

## Idempotency, dry-run, errors, backups

- **Idempotency.** Run in a sandbox only for the primitives (tests below): identical input gives byte-identical output, same inode, same mtime. `cmd_install_sys_configs` as a whole could not be run in a fake root: it writes to absolute paths in 30 places and calls `systemctl`, `udevadm`, `apparmor_parser`. Static reading: the `sed -i` blocks delete-then-insert, so they converge; the drop-in is rewritten each run (now a no-op when unchanged).
- **Dry-run.** None for install or uninstall. See INS-05.
- **Error handling.** Documented `set -e` traps are mostly handled (the script's own comments name three incidents). Remaining: `|| true` after `cp` in restore paths hides failures; `update-grub` was piped (fixed); an EXIT trap restores runtime state (module, supervisor, services) on abort but not the purged configuration files, so a failure between purge and reinstall leaves a machine with the module loaded and no Ollama drop-in. That is the partial-failure state I could not close without the manifest.
- **Backups.** Per run, never first-only: each run's snapshot already contains the previous run's changes, so only the oldest one is pristine, and the restore uses the newest. `gb_backup_once` is first-only for the files it guards (`.gb-orig`). Boot images: one copy refreshed per regeneration.
- **Ordering.** Checked and correct: exclusion config is written before the boot image is regenerated; the module is installed before the exclusion; drop-ins and `daemon-reload` come before the Ollama restart. The restart itself interrupts a loaded model: an installer that restarts Ollama mid-run should say so first.
- **Downloads.** Fetched at install time: the NVIDIA `cuda-keyring` (now pinned per distro, mismatch refuses), `ollama.com/install.sh` (opt-in, optional pin), pip packages (INS-15), GitLab tags API for the update check (read-only). TLS is on everywhere (`curl -fsSL`, `wget` HTTPS). No unpinned `curl | sh` runs by default.

## Ollama configuration for this machine (with evidence)

What the installer writes, what is live, and what I recommend.

| setting | live | recommendation | evidence |
|---|---|---|---|
| `OLLAMA_KEEP_ALIVE` | `5m` | keep | already changed; base unit now agrees (INS-01) |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | keep `1` | measured: the one embedding model resident was 8.4 GB on a 12,227 MiB card with 2.8 GiB used by the desktop; two would spill. `OLLAMA_NUM_PARALLEL=1` (live) keeps KV from multiplying |
| `OLLAMA_CONTEXT_LENGTH` and `OLLAMA_NUM_CTX` | `32768` | keep as the global default; do not raise. Callers that embed short chunks should send `num_ctx` per request | measured: Ollama logs `vram-based default context total_vram="126.6 GiB" default_num_ctx=262144`: it sees the shim's virtual VRAM, so without this setting every model would default to 262,144 tokens. KV for `qwen3-embedding` (36 layers, 8 KV heads, 128 head dim) at 32,768 tokens is 2.25 GiB (q8) to 4.5 GiB (f16) on top of 4.4 GiB weights: this is the 8.4 GB seen. An 8,192-token request would need about 0.56 GiB (q8) instead |
| `OLLAMA_KV_CACHE_TYPE` | `q8_0` | keep | halves KV against f16; flash attention is on |
| source of the number | installer derives context from the T2 pool size (`kv_pool_gb >= 8` gives 32768) | fine for chat models; it ignores that embedding models gain nothing from a long context | read: `detect_hardware` |

I did not change the default: the evidence says 32,768 is a safe global ceiling, and the saving for embeddings is a per-request choice that belongs in the caller (`rag.py`), not the installer.

## Drift between the two installers

Counted by function and by mention. Main = `greenboost_setup.sh`, Arch = `greenboost_setup_arch.sh`.

| area | main | Arch |
|---|---|---|
| header claim | n/a | says it execs into the main script; it does not |
| `cmd_install` / `do_purge` / `cmd_install_sys_configs` / `cmd_tune_grub` / `cmd_tune_sysctl` | 264 / 393 / 503 / 205 / 184 lines | 40 / 213 / 72 / 39 / 14 lines (reimplemented, shorter) |
| initramfs exclusion and regeneration (`initramfs`, `mkinitcpio`) | 69 and 5 mentions | 0 and 0 |
| boot guard, `modules-load.d`, DKMS registration | boot guard 16 mentions, `modules-load.d` 16 | boot guard 0, `modules-load.d` 3 (in uninstall lists), `dkms` 4 |
| `lsmod \| grep -q` under pipefail | fixed long ago | 4 sites, fixed in this audit |
| Arch-only functions | none | `cmd_setup_swap`, `cmd_install_vulkan_layer`, `cmd_status`, `cmd_clean_memory`, `_detect_kernel_headers_pkg` |
| Ollama keep-alive default | `5m` | `5m` (same variable) |
| Python files, MCP, synapse, CLI | direct | delegated to the main script (the only real "exec" parts) |

Every fix in this audit that touches the main script's `cmd_install_sys_configs`, the initramfs path or the GRUB path has no Arch counterpart. That is INS-11.

## Plan-then-apply: the design (not implemented)

Rewriting 15,000 lines is not the goal. The goal is that every file the installer will touch is known before it touches anything, and that verify and uninstall use the same list.

1. **Manifest as the source of truth.** One file, `/var/lib/greenboost/manifest.tsv`, one line per thing installed: `path`, `kind` (file, dropin, unit, link, sed-edit, line-in-file, sysctl, module), `mode`, `owner`, `sha256` of the content written, `source` (repo path or generator name), `backup` (path of the first-only original, or `none`), `step` (which function wrote it), `time`. Line-edits record the exact line added so they can be removed by value.
2. **`plan`.** Each installer step becomes a function that prints "write X (mode, hash)", "edit Y: add line Z", "run: update-grub" into a plan file instead of doing it; the plan is diffed against the manifest and the disk and shown: new, changed, unchanged, **hand-edited since last install** (disk hash differs from the manifest hash). Today's `gb_managed_write` stamp is the single-file version of that check; the manifest makes it work for files that cannot hold a comment.
3. **`apply`.** Reads the plan, runs it through the five primitives that already exist or are small: `gb_atomic_install`, `gb_managed_write`, `gb_backup_once`, `gb_line_in_file`, `gb_run` (logs, honours dry-run). Writes the manifest line after each success. A journal lets a crash resume or roll back to the last complete step, which is what the EXIT trap cannot do today.
4. **`verify`.** Hashes everything in the manifest. Reports missing, changed, extra. The checks currently spread across `status`, `doctor` and `health-check` call it.
5. **`uninstall`.** Walks the manifest backwards: restore the `backup` if one exists, otherwise delete, remove added lines by value, then daemon-reload and regenerate the boot image. Anything not in the manifest is left alone, which also ends the `rm -rf` of broad paths. This is what closes INS-13 and INS-21.
6. **Migration order, lowest risk first:** (a) primitives and tests (done); (b) route every `cat >` and `install -m` through `gb_managed_write` / `gb_atomic_install`; (c) record manifest lines in those two functions, so the manifest fills with no behaviour change; (d) add `verify` and `plan`; (e) make `uninstall` manifest-driven with the old purge as fallback for one release; (f) port the same to the Arch script once the primitives live in `lib/` (the file `lib/` already holds shared shell code).

Dry-run then falls out of step 3: `plan` is the dry-run, and it is exact because `apply` consumes the same plan.

## What changed

Scripts (all `bash -n` clean; no shellcheck on this machine, see below):

- `greenboost_setup.sh`: new primitives `gb_atomic_install`, `gb_backup_once`, `gb_managed_write`, `gb_user_home`; keep-alive `5m` in the base-unit injection and in `gen-inference-config`; `.gb-orig` backups before every `sed -i` on files it does not own; `99-greenboost.conf` and the GRUB drop-in through `gb_managed_write`; audit library installed atomically; sudoers rules validated before rename (local and feeder); GRUB drop-in validated, atomic, rolled back on a failed `update-grub`; initramfs regeneration with backup, sanity check, restore and a kept log (`GB_BOOT_DIR`, `GB_MODULES_DIR`, `GB_INITRD_BACKUP_DIR` make it testable); cuda-keyring pinned per distro; Ollama installer in a private directory with an optional pin (local and feeders); `eval echo` replaced; reinstall purge keeps `/etc/greenboost/backup`.
- `greenboost_setup_arch.sh`: `lsmod | grep -q` replaced (4 sites).
- `configure_boot_machine.sh`: same `lsmod` fix, boot-guard timeout parity with the main installer, atomic `modules-load.d` write.

Tests (`tests/installer/`, run with `./tests/installer/run.sh`, no sudo, fake root, the real function text extracted from the script): 24 + 14 + 19 checks, all passing on the final run. They cover atomic replace (old reader keeps old bytes), first-only backup, hand-edit detection, boot-image rollback on a truncated or failed generator, backup-name hygiene, GRUB drop-in round trip and injection, the keyring pin against the `.deb` in the repo, and static regressions for each fixed defect. Sandboxes are left in `$GB_TEST_TMP` (nothing in the tests deletes anything).

Owner scripts (in `/home/ferran/Dev/investing/ops/owner/`, **not run**; each has `--dry-run`, `--rollback` and a check):

- `15-harden-greenboost-units.sh`: hardening drop-ins for `greenboost-a2a` and `greenboost-boot-guard`, base `ollama.service` keep-alive to `5m`.
- `16-initrd-safety-net.sh`: saves each existing boot image once off `/boot`, checks every image is readable and free of `greenboost.ko`, restores one on request.

## Requests for files I do not own

- **R1** `greenboost-boot-guard.service`: set `TimeoutStartSec=300` in the repo file so the installer's `sed` and `configure_boot_machine.sh` stop correcting it.
- **R2** `Makefile` (`install-libs`) and `install_module.sh`: apply the same atomic-install rule to the shim libraries (the main installer already does tmp+rename; I did not read `make install-libs`).
- **R3** `gb_diag_read.sh`: restrict `environ` to the invoking user's processes, or remove it (INS-07).
- **R4** `/home/ferran/Dev/greenboost_all/greenboost/docs/greenboost-audit/PROGRESS.md` and the CHANGELOG are the lead's: the installer changes above need a changelog entry.

## What was not checked

- **ShellCheck**: not installed, and the brief says not to install anything. Substitute: `bash -n` on all four scripts, grep-based pattern review (word splitting, `rm -rf` with variables, `eval`, predictable `/tmp` names, `lsmod | grep -q`), and a manual read of every privileged block named above. I did not read all 15,000 lines: roughly 2,500 were read in full (install, sys-configs, supervisor, initramfs, GRUB, purge, abort recovery, backup, feeders sudo, boot guard); the TUI, status, vitals, benchmark, cluster-diagnostic and log commands were only pattern-searched.
- **Whole-function sandbox runs** of `cmd_install_sys_configs`, `do_purge`, `cmd_tune_grub`: not possible without rewriting every absolute path; only the primitives and the boot-image function ran in a fake root.
- **No real `/boot`, no real dracut/update-initramfs, no kernel upgrade, no DKMS build** was run. Boot-image safety is shown against fakes.
- **Arch, Rocky/Fedora, SUSE paths** (not on this machine). `greenboost_setup_rocky.sh`, `install_module.sh`, `fix_build_ownership.sh` were not reviewed.
- **Feeder side effects**: no ssh to the feeder, so INS-04's host-key change was not made.
- **udev, modprobe, sysctl, profile.d, cpu-perf.service, hugepage files**: their content was read, not hardened; they use `cat >` and are not yet behind `gb_managed_write`. The NVMe rule hardcodes a Samsung 990 EVO limit (`nr_requests=1023`) in a comment and value.
- **systemd hardening was scored offline only.** Nothing was restarted, so the claim that the five added options change no behaviour rests on reading what each service does, not on a run.
- **AppArmor**: the full-injection path (`GB_APPARMOR_FULL_INSTALL=1`) was read, not exercised.
- **Python venv and pip pins** (INS-15): no install was run.

## Follow-up, 2026-10-28

After the owner's Full Install, a read-only audit of the installed state found it healthy (`greenboost doctor --json`:
supported, 0 findings, mutated false; the live shim is byte-identical to the repo build). Three things were wrong in
the scripts around it:

- **The reboot banner was unconditional.** Every Full Install ended with "REBOOT REQUIRED to activate GRUB params +
  hugepage pre-allocation", although the GRUB drop-in matched the running command line and the installer keeps
  `vm.nr_hugepages` at 0 on purpose. It's now a verdict (`gb_report_reboot_need`, tested by `test_reboot_banner.sh`).
  Not changed: `greenboost_setup_rocky.sh:2304` has the same unconditional text (untested on this Ubuntu machine, and
  its tuning may differ); the Arch installer has no such banner (INS-11).
- **Five installer-parity checks failed on a stale pattern, not on the installer.** The installer moved its sync logs
  from `/tmp/gb_*_sync.log` to `${GB_LOGDIR}` (INS-15), and `install_manifest.txt` still expected the old path.
- **INS-17 was listed open but had been fixed**; row updated above.

Still open from this audit: INS-05 (no preview mode), INS-11, INS-13, INS-15, INS-18, INS-19, INS-20, INS-21.
Shim backups (`libgreenboost_cuda.so.bak-*`) are never pruned: four exist, about 250 KB each, harmless today.
