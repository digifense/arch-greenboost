# GreenBoost installer audit, round 2 (GA5-R2), 2026-10-10

Scope: `greenboost_setup.sh` (15,154 lines now, 14,995 at round 1), `greenboost_setup_arch.sh`, `greenboost_setup_rocky.sh`, `configure_boot_machine.sh`, `greenboost_boot_guard.sh`, `install_module.sh`, `gb_diag_read.sh`, the units, udev, modprobe, initramfs and GRUB files they install, the Makefile install targets, `tools/manifest/`, and the design in `privsplit-design.md`. Inputs read first: `installer-audit.md` (round 1), `lead-fixes.md`, `final-fixes.md`, `privsplit-design.md`, and QC2 in `research-q-greenboost.md`.

Evidence labels: **measured** (a read-only command on this machine today), **read** (source), **reproduced** (a throw-away bash snippet, no installer run), **inferred**. Rules kept: no installer run, no sudo, no systemctl, no module load, no GPU, no git commit or push. Only `tools/manifest/**`, this file and `patches-round2/` were written. Two `rm` invocations ran on paths that did not exist yet (a patch name and a scratch directory); nothing was deleted.

## Summary in plain words

Round 1's fixes are in the source and hold: the atomic library install, the first-only backups, the managed drop-in with a hash stamp, the validated sudoers files, the boot-image backup and check, the GRUB drop-in guard, and the reinstall purge that now keeps its own backup. Of the 21 round-1 findings, 7 are fixed in source, 6 are partly fixed and 8 are still open. One of the "fixed" ones (INS-10, the `lsmod | grep -q` pipefail bug) is not really closed: the boot guard and two other scripts still have it, and the test that claims to guard it does not look at them.

The new findings are 30: 1 high, 13 medium, 13 low, 3 info. Four deserve attention before the next reinstall.

1. **A progress-bar line that aborts under `set -u`** (R2-01). `local _filled=$(( ... )) _empty=$(( ... _filled ))` appears at 14532 and 14619 (build dependencies and optional packages, full-install steps 1 and 4) and at 3622. I reproduced the same shape on this machine's bash 5.3.9: "unbound variable", exit 1. It only runs when apt reports a package being installed, so this box never hits it. A fresh machine or a feeder would stop at step 1, after the purge.
2. **The "definitive" sysctl file is overwritten by the thin one** (R2-02). Full install runs `tune-sysctl` and then `tune`, and `tune` rewrites the same file with 3 keys. Measured: `/etc/sysctl.d/99-zzz-greenboost.conf` is 172 bytes, `vm.overcommit_memory` is 0 and `vm.max_map_count` is 1048576, not what `cmd_tune_sysctl` says it writes.
3. **The sysctl backup is empty because of a wrong option** (R2-03). `sysctl -a --ignore-errors` is not an option; stderr and the exit status are discarded. Measured: the only backup has a 0-byte `sysctl_state.conf`. This is the root cause of round-1 INS-21.
4. **A reinstall wipes the A2A token and the HF token directory** (R2-04). Neither is in the list of names the purge keeps. Measured: no `a2a.token` exists and `/etc/greenboost/synapse` is empty.

What this costs in practice: nothing is failing today. The risk is the next reinstall on this machine (it loses the A2A token and falls back to a different sysctl floor than documented) and the first install on any other machine (R2-01).

What is not broken: boot (every boot-path script exits 0 and a failed step cannot block boot), the kernel module and shim installed here, the ollama keep-alive, the GRUB drop-in. `shellcheck` finds 1 error in the installer and it is a harmless style case.

The fixes are 14 patch files under `patches-round2/` (all pass `git apply --check` and apply together). Nothing in the installer was edited.

## 1. Round-1 findings, re-verified against the current source

Status: **fixed**, **partly**, **open**. Line numbers are in `greenboost_setup.sh` unless a file is named.

| id | round 1 | now | evidence |
|---|---|---|---|
| INS-01 | base unit kept `OLLAMA_KEEP_ALIVE=-1` | fixed in source; installed unit fixed | 3219, 3320, 13610 use `${GB_OLLAMA_KEEP_ALIVE:-5m}`. Measured: `/etc/systemd/system/ollama.service:11` is `5m`, live env is `5m`. |
| INS-02 | audit library copied in place | fixed | 3476 `gb_atomic_install`; 134-140 primitive; 6573-6578 tmp+rename; Makefile 434-444 tmp+mv for shim, audit and vmm. |
| INS-03 | `sed -i` on files it does not own, no backup | partly | `gb_backup_once` at 3207, 3246, 3358; `gb_managed_write` for the drop-in (3343) and GRUB (7630). Of the 38 `sed -i` lines, 34 have no backup within 8 lines (15 are in removal code, the rest include `/etc/ld.so.preload` 4039, 6465, 14663, the AppArmor opt-in edits 3551, 3629, `cmd_t3_memory` 3864, the GRUB edits 7507-7657 and `cmd_turboquant` 13696-13732). Round 1 covered the ones that matter; the rest are listed by the manifest as line edits. |
| INS-04 | feeder sudoers rule, host keys off | partly | 11550 validates with `visudo -c -f` before `mv`. Still `NOPASSWD: /bin/bash` and `/usr/bin/python3`, and `StrictHostKeyChecking=no` at 35 sites (`_gb_ssh_opts` is referenced 7 times). |
| INS-05 | no preview | open | `--dry-run` only in `gen-inference-config` (13542); `GB_DRY_RUN` only in the 3 primitives (136, 148, 161). New: `tools/manifest` `plan` shows 171 entries on a fake root (section 4), not wired into the installer. |
| INS-06 | boot image: no backup, no check | fixed | 327-361 (copy off `/boot`, sanity check, restore). Residual: R2-15. |
| INS-07 | sudoers validation, `environ` exposure | fixed (validation); request R3 open | 3683-3691 temp file, `visudo`, rename. `gb_diag_read.sh:16-17` still allows `environ` of any pid as root without a password. |
| INS-08 | `eval echo ~user` | fixed | none left (179 is a comment); `gb_user_home` 180, used at 191 and 6679. |
| INS-09 | ollama installer in fixed `/tmp` name | partly | 6285-6297 private `mktemp -d`, optional pin. Feeders (11958) use a private `mktemp -d` but no pin and no variable to pass one. |
| INS-10 | `lsmod \| grep -q` under pipefail | **partly (re-opened)** | Main script 42, Arch 51, `configure_boot_machine.sh:86` fixed. Still there: `greenboost_boot_guard.sh:105` (boot path, `set -uo pipefail`), `install_module.sh:111,125,165` (`set -euo pipefail`), `greenboost_setup_rocky.sh` 796, 802, 947, 1152, 1195, 1388, 1856, 1918. The test at `tests/installer/test_static_and_grub.sh:21-22` names 3 files and its pattern misses `lsmod 2>/dev/null \| grep -q`. See R2-05. |
| INS-11 | Arch script drifted | open, wider than round 1 | Arch: 0 mentions of initramfs, boot guard, `gb_atomic`, `visudo`; header 4-8 still says it "execs into greenboost_setup.sh". Rocky (not reviewed in round 1): 2,740 lines, the same four zeros, plus 8 pipefail sites and 22 shellcheck warnings. `cmd_full_install` hands over to both (14685-14697), so a Fedora or Arch full install gets none of the round-1 or round-2 fixes. |
| INS-12 | three boot-guard unit versions | partly | `greenboost-boot-guard.service:15` still says 60 (request R1). `configure_boot_machine.sh:74` now applies the same `sed`. It still adds no dataflux `Environment=`. Patch 0011. |
| INS-13 | uninstall leaves things | open, now measured | 14 install steps with no removal step, computed from the code by `gbmanifest.py coverage` (R2-10). |
| INS-14 | purge deleted its own backup | fixed | 5000 keeps `backup`. Measured: `/etc/greenboost/backup/20261002_114312` exists. The content gap (INS-21) is R2-03. |
| INS-15 | unpinned pip, predictable `/tmp` names | open | pip at 5841 and 6012; `/tmp/gb_` appears 65 times (R2-21). `fs.protected_symlinks=1` and `protected_regular=2` measured, so not exploitable here. |
| INS-16 | GRUB drop-in not validated | fixed | 7622-7671: `bash -n` on the render, `gb_managed_write`, `update-grub` to a log, rollback. |
| INS-17 | contradictory NVIDIA setting | open (owner decision) | 3416-3418 still writes `...=0`. Measured: command line `nvidia.NVreg_PreserveVideoMemoryAllocations=1` and the loaded module reports 1. |
| INS-18 | root services unsandboxed | partly | Installer units unchanged (3092-3129, 3143-3178). Measured today: a2a 6.9 (was 9.6) and boot guard 8.4 (was 9.5) from the owner drop-ins `10-hardening.conf`; supervisor 9.6 and ollama 9.2 unchanged. |
| INS-19 | hardware-shaped preset | open (low) | 2938-2953 `set_owner_workstation_params` unchanged. |
| INS-20 | no Secure Boot handling | open (note) | `mokutil` appears 0 times. |
| INS-21 | empty sysctl backup | open, root cause found | 4597 `--ignore-errors` (R2-03). |
| R1 | boot-guard unit timeout | open | see INS-12 |
| R2 | Makefile atomic libs | partly | shim, audit, vmm are tmp+mv (Makefile 436-444); `cp $(NETD)` and the 32-bit audit copy are not. |
| R3 | `gb_diag_read.sh` `environ` | open | see INS-07 |
| R4 | changelog entry | not checked | belongs to the lead |

Items from `lead-fixes.md` and `final-fixes.md` that touch the installer: the A2A token file is not preserved on reinstall (R2-04), and the A2A unit the installer writes still defaults to `GB_ORCH_ACTUATE=1` (R2-26).

## 2. New findings

Severity is the damage if it goes wrong at the next install, not how likely it is. Status: **patch** (a file under `patches-round2/`, not applied), **idea** (needs a decision or a test bed), **open**.

| id | sev | what | evidence | fix | status |
|---|---|---|---|---|---|
| R2-01 | high (latent) | `local _filled=$(( ... )) _empty=$(( _bar_width - _filled ))` aborts under `set -u`: all words expand before `local` runs. Fresh box or feeder: install stops at full-install step 1, after the purge. | 14532 (`cmd_install_build_deps`), 14619 (`cmd_install_optional_pkgs`), 3622 (opt-in AppArmor). reproduced on bash 5.3.9, `shellcheck` SC2318 x3. Not reproduced inside the installer (it would install packages). | split into two `local` lines, keeping indentation | patch 0014 |
| R2-02 | medium | `_tune_persist_sysctl` (run by `tune`) rewrites the file `cmd_tune_sysctl` (run by `tune-sysctl`) just wrote. Full install runs them in that order. | 7272, 7278-7289 vs 7713-7850; 14855-14856. measured: 172 bytes, `vm.overcommit_memory=0`, `vm.max_map_count=1048576`, `vm.min_free_kbytes=1048576` (from `95-greenboost-t2.conf`). The manifest flags the file as written by two functions. | second writer keeps a file that already has the definitive header. **Behaviour change at the next reboot** (overcommit 1, huge `max_map_count`, compaction, network buffers): owner decision. The other choice is to delete the long block. | patch 0001 |
| R2-03 | medium | `sysctl -a --ignore-errors`: not a procps option, stderr hidden, `\|\| true`. Every backup has an empty sysctl snapshot, so "restore pre-GreenBoost settings" restores nothing. | 4597. measured `sysctl: unrecognized option '--ignore-errors'`; `sysctl -a -e` returns 1,886 matching keys; backup file 0 bytes. | `-e`, plus a warning when the snapshot is empty | patch 0002 |
| R2-04 | medium | The reinstall purge copies a fixed list of names, then `rm -rf /etc/greenboost`. Not in the list: `a2a.token` (actuation silently returns to dry run), `synapse/` (HF token directory, recreated empty by 6859-6860), `debug_vitals.enabled`. | 5000-5003. measured: no `a2a.token`, `synapse/` empty. | add the three names; the static test is widened to match | patch 0003 |
| R2-05 | medium | INS-10 re-opened (see section 1). On the boot guard the effect (inferred, same mechanism the main script documents at 39-42) is that a loaded module can read as absent, so the identity check it exists for is skipped. | `greenboost_boot_guard.sh:105`, `install_module.sh:111,125,165`, `greenboost_setup_rocky.sh` x8; test blind spot `tests/installer/test_static_and_grub.sh:21-22`. | `[[ -d /sys/module/greenboost ]]` in the guard, `grep -q ... <<< "$(lsmod)"` elsewhere, test covers every script and ignores comments | patch 0004 |
| R2-06 | medium | The purge removes `greenboost.ko` from every kernel tree and the DKMS state before the new module is compiled. A compile error leaves no module and no DKMS entry. The Makefile's `dkms-install` does the same. | 4896-4906 then 6496 (`cmd_install`), 14723 then 14763 (`cmd_full_install`); Makefile `dkms-install` (`rmmod`, `find -delete`, `rm -rf /var/lib/dkms/greenboost`, then `dkms add/build`). | a pre-flight `make module` before the purge, only when gcc and headers exist | patch 0005 |
| R2-07 | medium | Unattended run with live GPU jobs: 5 seconds of warning, then the purge kills them. No way to refuse. | 6407-6410; kills at 4855 (`cmd_clear_memory_pool`) and 4884 (`_kill_dev_users`). Another client (the trading engine behind gb-synapse, a RAG indexer) gets no say. | non-interactive default is to refuse; `GB_ASSUME_YES=1` keeps the old behaviour | patch 0009 |
| R2-08 | medium | The purge stops gb-synapse servers and nothing restarts them. Only `ollama` and `llama-server` are remembered in `GB_STOPPED_SERVICES`. | 4857 (`_gb_stop_synapse`, 4774-4820), 5123 (`rm -rf /run/greenboost/synapse`), 4873-4879, 14871-14876. read | record the running models before the stop and `serve` them again at the end, or ask first | idea |
| R2-09 | medium | 19 `systemctl restart` lines, 7 of them restarting ollama (3697, 3868, 10789, 13702, 13735, 13822, 13846); none checks whether a client is mid-request. | `grep -c 'systemctl restart'` = 19. read | check `/api/ps` or the lease before a restart, `GB_NO_RESTART=1` to skip | idea |
| R2-10 | medium | Uninstall does not undo install. Mechanical list from `gbmanifest.py coverage` (14 of 153 coverable entries; 6 more are reviewed exceptions in `coverage_notes.json`): vllm and TGI units keep `LD_PRELOAD` (3359-3361), unix-chkpwd AppArmor override (3519-3527, always applied), `tmpfiles.d/greenboost.conf` (3668), `gb-diag-read` and its NOPASSWD rule (3679-3686), group `greenboost` (3886), eBPF tracer (6320), boot-guard script (6646), `profile.d` vitals (8576) and turboquant (13713), feeder drop-in `99-greenboost-feed.conf` (10784), netd (11708), the `cpuid` autoload (14549). Also measured: `/var/lib/greenboost/swapfile` (24 GiB) and its `/etc/fstab` line (10750-10769; the purge removes only `greenboost_swap.img` and `/swap_nvme.img`), `/var/lib/greenboost/initrd-prev` (so the final `rmdir /var/lib/greenboost` at 5116 and 5192 fails), `/etc/profile.d/greenboost-vitals.sh` and `greenboost-turboquant.sh`, and the owner drop-ins `greenboost-*.service.d` (owned by owner scripts 09, 15, 18, 19, each with `--rollback`). The sudoers rule outliving its script is still the one that matters. | removals added; sudoers, helper, tmpfiles and boot-image copies only on a true uninstall, because a module-only reinstall does not recreate them; the group stays because `cluster.key` belongs to it | patch 0006 |
| R2-11 | medium | A failure after the purge puts back the module, the supervisor and stopped services (6421-6453) but not the purged configuration (units, drop-ins, `/etc/greenboost`, udev, modprobe). The pre-install backup (4587-4613) has no units or drop-ins. | read; `_gb_backup_create` copies 6 things | copy the manifest's file list (it exists now) into the backup before the purge; restore from it in the abort handler | idea |
| R2-12 | medium | The conflict removal edits other people's drop-ins line by line. A line like `Environment="A=1" "LD_PRELOAD=x"` is deleted whole, taking `A=1` with it; `OMP_NUM_THREADS` and `GOMP_CPU_AFFINITY` are on the list too. | 3234-3252, `sed -i "/[[:space:]]*Environment.*${_var}=/d"` | only delete when the line holds a single assignment, otherwise rewrite the one token; keep the `.gb-orig` copy | idea |
| R2-13 | medium | Coexistence: every login shell gets `PYTHONPATH=/usr/local/lib/greenboost`, `GREENBOOST_ACTIVE=1` and an exported bash function; `.pth` plus `sitecustomize.py` are written into every conda env of the invoking user, which then imports `gb_init` at Python start when the flag is set. A trading-engine or hook process in one of those envs is affected. | 5625-5706, 6694-6719. measured: `pth_manifest.txt` lists `comfyui`, `longlive2_nvfp4` and a `python3.1` path | opt-in list (`GB_PTH_ROOTS`) as the default; do not export `GREENBOOST_ACTIVE` globally | idea |
| R2-14 | medium | `check_update` offers `git pull origin main` as the invoking user and then `exec "$0"` as root, while the version test used the tag list. No signature or tag pin. | 1738-1797 (1780, 1788) | pull the tag that was announced, verify it, show the diff before the exec | idea |
| R2-15 | low | A reinstall regenerates every boot image twice (purge: 4974, 508; install: 6673), and the one-copy backup is overwritten on the second pass, so the image as it was before GreenBoost is gone. | 327-361, 4974, 6673 | first-only `.orig` copy beside the rolling one | patch 0007 |
| R2-16 | low | `turboquant on` and `t3-memory` edit the hash-stamped `99-greenboost.conf` with `sed -i`; the next `install-sys-configs` sees a hand edit and writes a `.gb-prev-<time>` copy, and the TurboQuant setting is lost (flag kept, drop-in back to `q8_0`). | 13696-13703, 3864; 159-177 | write a separate drop-in for these two settings | idea |
| R2-17 | low | `install-sys-configs` and `install-llama-configs` call `gb_ensure_shim_libs`, which may build in the user's tree as root and run `make install-libs`, whose first line is `pkill -9 -x greenboost-netd`. A "configuration" command can kill the feeder daemon. | 3923-3965, 3972; Makefile 435, 487 | build only on request; use the ownership-checked kill the script already has (10885) | idea |
| R2-18 | low | `dkms autoinstall ... &>/dev/null \|\| true` hides a failed build for other kernels; the guard's retry is the only second chance. The installer's `GB_VERSION=3.4` must equal `dkms.conf` `PACKAGE_VERSION` with no check. | 6640, 109, `dkms.conf:2` | log to a file, warn on failure, compare the two versions | idea |
| R2-19 | low | `apt-get -y install cuda-toolkit` runs unprompted in every full install and adds NVIDIA's repo; the key package is pinned for 4 distro directories, Debian 13 and every dnf and zypper path install unverified. | 668-707, 14843 | pin more directories, ask before adding a repo | idea |
| R2-20 | low | The 28 `cat >` and `cat >>` heredoc writes go straight onto the live path; only the ollama drop-in (3343) and the GRUB drop-in (7630) use `gb_managed_write`, and the libraries use tmp+rename. A crash mid-write leaves a short file (modprobe, udev, sysctl, profile.d). | `cat >` at 3368, 3403, 3416, 6587, 6694, 7280-7312 ...; `gbmanifest.py summary` | route them through `gb_managed_write` (the manifest already knows each path and mode) | idea |
| R2-21 | low | 65 predictable `/tmp/gb_*` names written as root (`/tmp/gb_build.log`, `gb_*_sync.log`, `gb_cli_pip.log` ...). | `grep -c '/tmp/gb_'` = 65, e.g. 5247, 5454-5612, 5841 | `mktemp` or a root-only log directory | idea |
| R2-22 | low | The eBPF restart reads a pid from `/run/greenboost/ebpf_trace.pid`, a directory mode 0775 root:ollama, and runs `kill` on it as root unchecked. | 6314-6316; 3668 | check `/proc/<pid>/exe` first (the script already does this for netd, 10885) | idea |
| R2-23 | low (latent) | `rsync -a` as root keeps the source owner; the tree was chowned to the invoking user at 6507, so a reinstall can leave user-owned files under `/usr/local/lib/greenboost`, which root services import. measured: 0 non-root files today. | 5454-5613 | `--no-owner --no-group` | patch 0012 |
| R2-24 | low | No `umask`. sudo ORs the caller's umask with 0022, so a caller with 077 gets 0600 `profile.d` and `/usr/local/bin` files. This machine is 0002, so fine. | none set (only a comment at 11182) | `umask 022` after `set -euo pipefail` | patch 0008 |
| R2-25 | low | A block at the top of the script rewrites `/etc/ld.so.preload` for any root invocation (even `status`), non-atomically; the preload is no longer used (4027) but two comments still say it is (3468, 3515). | 57-74 | delete the block and fix the comments | idea |
| R2-26 | low | The A2A unit still ships `GB_ORCH_ACTUATE=1`; owner script 18 turns it off by drop-in (measured `zz-20-actuation.conf`), and `final-fixes.md` makes actuation need a token. | 3175 | ship 0 | patch 0010 |
| R2-27 | low | Feeder mode opens a firewall port (ufw, firewalld, iptables) and provisions the swap file; no path closes either. | 10750-10823; no `ufw delete`, `--remove-port` or `iptables -D` anywhere | undo in `feed stop` and on uninstall | idea |
| R2-28 | info | `shellcheck` 0.11.0 appeared on this machine during the audit (`/usr/bin/shellcheck`, it was absent at the start). One error in `greenboost_setup.sh`: SC1087 at 5841 (`"$_src[mcp,rag]"`), harmless, but `tests/installer/test_static_and_grub.sh` runs `shellcheck -S error` whenever the tool exists, so that test now fails at baseline. | 5841 | braces | patch 0013 |
| R2-29 | info | `privsplit-design.md` needs a system user `greenboost`, a socket unit, a helper and drop-ins. The installer creates only the group (3886-3900), never the user, and has no step for any of the new units. | read | add `user` and `unit` entries to the manifest and install them through it (the tool already models both) | open |
| R2-30 | info | Files on this machine named like the installer's but not written by it: `/etc/sudoers.d/60-greenboost-fan`, `/usr/local/bin/greenboost-gaming`, the gaming dracut and initramfs exclusions, `/var/lib/greenboost/apply-backups`, `pub`. Any manifest-driven uninstall must say that it does not own them. | measured | state the ownership boundary in the manifest header | open |

Counts: 1 high, 13 medium, 13 low, 3 info.

### Notes on the sections you asked about

- **Idempotency and re-run safety.** The edits that delete then insert (ollama.service, drop-ins) converge. Two things do not: the `>>` appends are guarded only by `grep -q` (the manifest models the guard), and `cmd_install_python_files` truncates `pth_manifest.txt` at 5652 before rewriting it, so a changed `GB_PTH_ROOTS` orphans `.pth` files from the previous run.
- **`--dry-run`.** Still absent (INS-05). The plan-then-apply design now has a working prototype for 171 entries (section 4).
- **Every sudo and root-owned write.** 211 `sudo` mentions, 23 of them `sudo -n`, `-S` or `-u`. The root-owned writes are now listed by path and mode in `tools/manifest/manifest.json` (135 files, 16 directories, 13 line edits, 3 units, 1 group, 3 modules).
- **Races.** `/tmp/gb_*` (R2-21), the pid file (R2-22), the unit and sudoers temp files are fine (random names, dot-prefixed), the `.gbnew` temp files left after an interrupt are ignored by systemd, udev, sudo and modprobe because of their suffix.
- **Secrets.** `cluster.key` is 0640 root:greenboost; the `ollama` service runs with `SupplementaryGroups=greenboost` (3337), so the network-facing service and every process of the owner (who is in the group, 3897) can read it. By design, but worth knowing. The feeder password is read from `/dev/tty` into a shell variable and sent over stdin to `sudo -S` (11527-11551), never on a command line. The A2A token is never created by the installer (final-fixes.md gives the command) and is not preserved (R2-04).
- **Kernel module build and DKMS.** R2-06, R2-18. `dkms.conf` carries the clang probe and the `M=` fix and reads correctly; I did not build.
- **Initrd and boot safety.** Same table as round 1, re-read: the exclusion is written before regeneration, a bad image is restored, GRUB's drop-in is validated. R2-15 is the only new risk, and the boot guard (R2-05) is the only script on the boot path with a real bug.
- **Unit hardening.** Installer units unchanged. Owner drop-ins move a2a to 6.9 and the boot guard to 8.4 (measured). The supervisor is 9.6 and is the subject of the privilege split.
- **Rollback.** `--restore` covers governor, scheduler and an empty sysctl file (R2-03); the abort handler covers runtime state but not purged files (R2-11).
- **Coexistence.** ollama (R2-09, R2-12, R2-16), gb-synapse (R2-07, R2-08), the owner's session hook and the trading engine (R2-13: their Python gets `PYTHONPATH`, a `.pth` and, with the flag, `gb_init`; R2-07: they are not detected as GPU users unless they hold the shim or run llama-server or `ollama runner`).

## 3. `bash -n` and shellcheck

`bash -n`: clean on all 16 scripts (the four installers, `install_module.sh`, `fix_build_ownership.sh`, `gb_diag_read.sh`, `lib/*.sh`, the dracut module, `greenboost-cli/*.sh`, `run_test.sh`, `watch_nvtx.sh`).

shellcheck 0.11.0 (`-x -S style`), counts by severity:

| script | error | warning | info | style |
|---|---|---|---|---|
| greenboost_setup.sh | 1 | 80 | 93 | 4 |
| greenboost_setup_arch.sh | 0 | 13 | 12 | 1 |
| greenboost_setup_rocky.sh | 0 | 22 | 19 | 1 |
| configure_boot_machine.sh | 0 | 0 | 1 | 0 |
| greenboost_boot_guard.sh | 0 | 0 | 0 | 0 |
| install_module.sh | 0 | 0 | 6 | 0 |
| gb_diag_read.sh, fix_build_ownership.sh | 0 | 0 | 1 | 0 |
| lib/gb_colors.sh, gb_ssh.sh, gb_tui.sh | 3 (SC2148, no shebang) | 11 | 1 | 0 |
| initramfs/dracut/99greenboost-exclude/module-setup.sh | 0 | 1 | 0 | 0 |
| greenboost-cli/install.sh, set_environment.sh | 0 | 2 | 3 | 0 |
| watch_nvtx.sh | 1 (SC2259) | 0 | 15 | 0 |

What matters in the main script: SC2318 x3 (R2-01), SC1087 (R2-28), SC2034 x39 (unused variables, mostly colour names), SC2178 and SC2128 around 11793-12293 (an array name reused as a string, cosmetic), SC2221 and SC2222 at 653, 760, 8803 (unreachable `case` patterns such as `opensuse-leap` after `opensuse*`), SC2046 at 3626, 3627, 11394 and in the Arch script, SC2188 at 70 and 8180 (bare redirection, intended truncation). shellcheck has no rule for the SIGPIPE pattern behind R2-05, which is why `greenboost_boot_guard.sh` shows zero findings. The 14 patches add no shellcheck finding (before and after counts equal on the four scripts they touch) and reduce the error count of `greenboost_setup.sh` from 1 to 0.

## 4. The manifest tool: gaps closed

`tools/manifest/gbmanifest.py` (version 2), `manifest.json` (regenerated), `coverage_notes.json` (new), `tests/test_manifest.py` (33 tests, 9 before). The generator is a small shell reader: a quote-aware tokenizer, function-scoped variables, arrays and `for` loops over arrays and literal lists, heredoc rendering (quoted, or unquoted with the constants it can resolve), `cp` then `mv`, `printf`/`echo` writes, `{ ...; } >> file` and `{ ...; } | gb_managed_write file` groups, `mktemp` then `mv` (the sudoers file), and a model of the `sed` subset the installer uses (`/re/d`, `\|re|d`, `s/a/b/`, `a` and `i` with `\n`, POSIX classes). It reads only; nothing runs.

| | round 1 | round 2 |
|---|---|---|
| entries | 26 (opaque 7) | 171: 135 files (11 opaque), 16 dirs, 13 line edits, 3 units, 1 group, 3 modules |
| unresolved actions | 31 | 27 of those 31 resolved or dispositioned, 3 unchanged, 1 split (the boot-guard `sed` is folded, its second `sed` stays unresolved). 30 unresolved now, because the reader sees statements round 1 missed |
| `sed -i` (38 in the installer) | all "unresolved" | every line accounted for: 14 line edits, 1 folded into a file entry, 15 in removal code (recorded for coverage), 8 unresolved with a reason |
| heredoc writes to files (28) | partly | 14 static files, 7 opaque (runtime value or two writers), 3 appends as line edits, 3 unresolved (profile paths chosen at run time), 1 scratch |
| install calls | 5 unresolved | the 86 Python modules, the CLI wrappers, ebpf, netd, libs: resolved by loop and array expansion |
| units | `WantedBy` fixed to `multi-user.target` | taken from the unit text: the boot guard is `sysinit.target` (the round-1 manifest would have linked it in the wrong place) |
| removal knowledge | none | 162 `rm`/`sed` removals recorded; `coverage` compares them with the entries |
| double writers | invisible | detected, the entry becomes opaque with both steps named (sysctl file, NVMe udev rule, THP file) |

New commands: `coverage` (INS-13 computed from the code, with a reviewed-exceptions file), `summary` (unresolved by category), `--module-dir` (the wrapper embeds the checkout path as a parameter), `--strict-opaque` for `verify`. A line edit has first-only backup, atomic write, mode kept, hand-edit detection, restore on uninstall, and no restore for pure deletions (a scrub is not undone). Plan, apply and uninstall still refuse `/`.

### What stays unresolved, and why

| category | count | what | why it cannot be static |
|---|---|---|---|
| runtime-value | 13 | the `sed` that inserts values into `ollama.service` (3219), the boot-guard dataflux line (6683), three GRUB edits (7507, 7604, 7657), five appends to the sysctl file (hardware names, memory size, hugepage count), the cluster entry (11178), the `ld.so.preload` rewrite (68) | the text comes from `detect_hardware`, the machine's RAM or the user's home. The `ollama.service` entry is marked incomplete and never applied half way. |
| runtime-path | 7 | `$out`, `$resolved_file` (profile files named at run time), `$_f` (a glob over other people's drop-ins), `$profile` (every AppArmor profile), `$tmp`, `$_outfile` | the target is a user or run-time choice |
| runtime-user | 4 | `usermod -aG` and `gpasswd` for the invoking user | the user is known only at run time |
| dynamic-set | 4 | loops over arrays extended with `+=` (`_pth_targets`, package lists) | the static defaults are modelled, the rest is the user's conda envs and the distro |
| unsupported | 2 | a multi-line `python3 -c` with nested quotes in `_gb_net_handshake` | the tokenizer gives up on it |
| outside the model | | 2 remote heredocs (feeder scripts run over ssh), 28 scratch writes, 20 `echo > $sysfs_path` style writes, 77 `systemctl` and 15 `udevadm` calls and other side effects (counted in `side_effect_commands`) | not file content; they are the post-install hooks the apply step must run |
| not modelled | | conditional branches (both sides of an `if` are read in order, the last assignment wins), unquoted-glob expansion of source files, `ln -s`, `chown` (11 recorded in `permission_changes`) | documented limits |

### Gate G-QC2 (research-q-greenboost.md) against the tool, on a fake root

| gate | result |
|---|---|
| install, `uninstall`, compare the tree: zero differences outside an allow-list | passes on the real installer, with one documented allow-list entry: `/etc/ld.so.preload`, where the stale line the installer scrubs is not put back |
| `apply` twice: second plan empty | passes (158 unchanged, 13 opaque) |
| edit one managed file: `plan` says hand-edited, `apply` refuses without `--force` | passes for files and for line edits |
| `plan` lists at least the audit's 38 `sed -i`, 115 `rm`, 48 `systemctl` for migrated steps; no raw commands in migrated steps | not applicable yet: no installer step is migrated. The static reader sees 38 `sed -i`, 162 removals and 77 `systemctl` calls and accounts for all of them |

This proves the tool, not the installer. The same gate against the real installer in a container is the first item below.

### Tests

`python3 -m unittest discover -s tools/manifest/tests`: 33 tests, OK (fake root under `~/.cache/gbm-tests`, no sudo, no systemctl, no module loads). They cover scoped variables and heredoc rendering, array and loop expansion, `cp` plus `mv`, folded and standalone `sed`, guarded appends on a file with no trailing newline, group writes, `mktemp` plus `mv`, double writers, remote heredocs behind a continued `ssh` line, line-edit apply and uninstall byte for byte, hand-edit refusal, absent files, opaque files with static-line drift, the `MODULE_DIR` parameter, coverage with a reviewed-exceptions file, the sed engine and its refusals, and the real installer (richer than round 1, populated fake root, second plan empty, the boot-guard leftovers named). One test is gated on the installer sha (`manifest.json` must match the installer) so it skips instead of failing when the installer moves on.

## 5. Patches (`patches-round2/`, none applied)

All pass `git apply --check -p1` and apply together on a scratch copy; `bash -n` is clean; `tests/installer/run.sh` gives 24, 14 and 23 passed, 0 failed with them applied (at baseline: 24, 14 and 22 passed, 1 failed, the shellcheck error). Patch 0001 was also run on a copy of the function in a sandbox (keeps a definitive file, rewrites anything else).

| file | finding | behaviour change |
|---|---|---|
| 0001-sysctl-persist-keeps-definitive-file.patch | R2-02 | yes: owner decision (overcommit and friends apply at next boot) |
| 0002-backup-sysctl-snapshot-option.patch | R2-03 | none, backup gets content |
| 0003-reinstall-keeps-a2a-token-and-synapse-dir.patch | R2-04 | reinstall keeps three more names |
| 0004-lsmod-grep-q-under-pipefail.patch | R2-05 | none; also the test |
| 0005-build-before-purge.patch | R2-06 | adds one compile before the purge |
| 0006-uninstall-removes-what-install-wrote.patch | R2-10 | uninstall removes more; the 24 GiB swap file only on a true uninstall |
| 0007-initrd-backup-keeps-the-first-copy.patch | R2-15 | one more file in `initrd-prev` |
| 0008-installer-umask.patch | R2-24 | none on this machine |
| 0009-refuse-live-gpu-jobs-when-unattended.patch | R2-07 | yes: unattended runs refuse unless `GB_ASSUME_YES=1` |
| 0010-a2a-unit-actuation-default-off.patch | R2-26 | yes: owner decision |
| 0011-boot-guard-unit-timeout-300.patch | INS-12 / R1 | none (the sed already did it) |
| 0012-rsync-as-root-writes-root-owned-files.patch | R2-23 | none visible |
| 0013-pip-extras-with-braces.patch | R2-28 | none |
| 0014-progress-bar-local-set-u.patch | R2-01 | fixes a latent abort |

`arbiter-0001-netc-nonblocking-connect.patch` in the same directory is another audit's and was not touched.

## 6. What the final round must re-check

1. **G-QC2 for real.** In a throw-away container or chroot (never this machine): run the installer, `uninstall`, compare the tree; run `apply` twice; hand-edit one managed file. Compare the container's tree with `gbmanifest.py plan` and `verify` against the same root.
2. **R2-01 on a fresh box.** In a container with the build dependencies missing, run full install step 1 and watch the apt progress loop. Confirm the abort before patch 0014 and the pass after it.
3. **Which patches landed.** `git apply --check` the ones not applied; rerun `tests/installer/run.sh` (expect 24, 14, 23 with all of them) and `shellcheck -x -S error` on every script (expect 0 errors); the main script's baseline is 178 findings (1 error, 80 warnings, 93 info, 4 style).
4. **Regenerate the manifest.** If `greenboost_setup.sh` changed after 2026-10-10 19:54 (sha in `manifest.json`), run `gbmanifest.py generate`, then `coverage` and `summary`; the sha-gated test will say so. Review every new unresolved item and every new uncovered entry.
5. **R2-02 and R2-03 after a real run, measured.** `/etc/sysctl.d/99-zzz-greenboost.conf` size and the live `vm.overcommit_memory`, `vm.max_map_count`; the new backup's `sysctl_state.conf` must not be empty.
6. **R2-04.** After the next reinstall `/etc/greenboost/a2a.token` and `/etc/greenboost/synapse/` must still be there.
7. **Reboot test.** Boot guard identity check (R2-05 patched), the sysctl file after the reboot, the initrd exclusion on a real `/boot` copy, `systemd-analyze security` for the three units.
8. **R2-07 and R2-08.** Run an unattended install with a GPU job running; confirm it refuses; after an install with a gb-synapse model running, confirm what comes back.
9. **R2-10.** After a true uninstall in the container: `coverage` must list only the reviewed exceptions, and `/var/lib/greenboost` must be gone.
10. **Arch and Rocky.** Decide the drift question (INS-11) once the shared code lives in `lib/`; then rerun the shellcheck and pipefail checks on both. Neither was run on a machine of that family.
11. **Not covered in round 2.** Functional runs of `cmd_install_cli` (pip, venv), the gb-synapse engine build, `cmd_feeders_*` remote scripts (no feeder reachable), the TUI, status and benchmark commands (pattern-searched only), the AppArmor opt-in paths, the Makefile outside the install targets, and `install_module.sh` beyond reading it. About 4,500 of the 15,154 installer lines were read in full; the rest were pattern-searched, shellchecked and parsed by the manifest reader.
12. **Owner decisions still open:** INS-17 (the NVIDIA setting), INS-19 (hardware preset), R2-02 (sysctl behaviour), R2-26 (A2A default), R3 (`environ`).
