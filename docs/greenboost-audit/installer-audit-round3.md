# GreenBoost installer audit, round 3 (SP41-40 and the container gate), 2026-10-11

Scope: `greenboost_setup.sh`, `install_module.sh`, the uninstall path of the Arch and Rocky scripts, `tools/manifest/**`, `tests/installer/**`. Rules kept: no installer run on this machine, no sudo, no systemctl, no module load, no GPU, no `rm` on the real file system. Every install ran inside a throw-away `ubuntu:24.04` container (repo mounted read-only), with output in a scratch directory.

## Summary in plain words

An uninstall now removes what the install wrote, without asking anything, and `uninstall --dry-run` prints the plan and changes nothing. In a real container run of the installer, an install followed by an uninstall leaves a tree that is identical to the one before. The same holds for `install_module.sh`. Getting there exposed nine installer bugs that abort an install on a machine without a GPU, `dmidecode`, udev or a readable `dmesg`; all are fixed.

What this costs you in practice: nothing changes on a machine that already installs cleanly. A true uninstall now also deletes `/var/log/greenboost`, the `greenboost` group, `/etc/sysfs.d` (when empty) and the 24 GiB swap file.

What is not broken: the manifest tool, the 24, 14 and 28 installer tests and the 33 manifest tests all pass. The dataflux history in the user's home is deliberately not removed.

Run the gate yourself: `tests/installer/container_gate.sh <output-dir>` (needs docker and network for the image and apt).

## 1. Uninstall for every install step

`gbmanifest.py coverage` now reports 147 covered, 0 not covered, 6 reviewed (the sitecustomize list read at run time and the two kernel modules left loaded on purpose). It was 14 not covered. Patch 0006 (already applied) closed 12; round 3 closed the last two:

| install step | uninstall step |
|---|---|
| `cmd_install_build_deps` writes `/etc/modules-load.d/ai-workstation.conf` (`cpuid`) | removed on a true uninstall only if the content is still exactly `cpuid` |
| `gb_ensure_greenboost_group` creates group `greenboost` | `groupdel` on a true uninstall (the key it protected is removed with it); the manifest tool learned `groupdel` |

Also added to the true-uninstall block: `/var/log/greenboost` (installer logs moved there from fixed `/tmp` names), `/var/lib/greenboost` when empty, `/etc/sysfs.d` when empty and not owned by a package, and the python byte-code of `greenboost_sitecustomize`.

`uninstall --dry-run` (also through the Arch and Rocky scripts): prints every manifest entry that exists on this system and what is kept; needs no root; touches nothing (checked by a tree compare in the gate). No y/n prompt remains in `do_purge`: the "restore pre-GreenBoost settings?" question is replaced by a line naming the backup and `sudo greenboost restore`.

`install_module.sh --uninstall` was a stub that removed 4 things while the install writes about 20. It now removes exactly what the install wrote (boot guard and its unit, DKMS state and installed modules, modprobe and modules-load files, udev rule, build stamp, wrapper, copied setup script, shim, audit, vmm and netd libraries, the python stack, profile.d, `.pth` and sitecustomize), is idempotent, and has `--dry-run`. It keeps the `video` group membership (it may predate the install).

## 2. Round-1 findings that were open

| id | state now |
|---|---|
| INS-05 no preview | closed for uninstall (`--dry-run`, both main script and `install_module.sh`). Install preview stays out of scope. |
| INS-10 `lsmod \| grep -q` | closed in all three scripts (boot guard reads `/sys/module/greenboost`; `install_module.sh` and Rocky use a here-string). Same class removed for `dkms status \| grep -q` in the main script and `install_module.sh`, and `grep -c ... \|\| echo 0` in a status template. Test widened (covers `lsmod 2>/dev/null \|`). |
| INS-11 Arch and Rocky drift | uninstall now hands over to the main script (no second removal list to drift); Arch header corrected: its install flow still lags (no initramfs exclusion, boot guard, atomic installs). |
| INS-13 uninstall leaves things | closed (section 1). |
| INS-15 fixed `/tmp` names, unpinned pip | 15 fixed `/tmp/gb_*.log` names and the `insmod` stderr file moved to root-owned `/var/log/greenboost` (created by `need_root`); `GB_PIP_CONSTRAINTS=<file>` adds `-c` to the cli and synapse-engine pip installs. Remote scripts on feeders keep their `/tmp/gb_src` and `/tmp/gb_update` names (out of reach of this machine). Pinning is opt-in. |
| INS-20 Secure Boot | `gb_warn_secure_boot` in `cmd_load`: warns when `mokutil --sb-state` says enabled. No signing is done. |
| INS-21 empty sysctl backup | fixed by patch 0002; the gate shows the warning only because `sysctl` is stubbed. |
| INS-17 NVIDIA setting, INS-19 hardware preset | not changed: owner decisions. |
| R1 boot-guard timeout | closed by patch 0011 (applied). |
| R2 Makefile, R3 `gb_diag_read.sh` `environ` | not mine to edit (Makefile, `gb_diag_read.sh`); still open. |

Left alone as required: patch 0001 (sysctl) and `arbiter-0001` (shim). Still partly open and unchanged: INS-04 (`StrictHostKeyChecking=no`, `NOPASSWD: /bin/bash`), INS-18 (unsandboxed units). `configure_boot_machine.sh:37` still has `dkms status | grep -q .` (INS-10 class, not in my file list).

## 3. Bugs the container run found (all fixed in `greenboost_setup.sh`)

| bug | effect on a machine that has the trigger |
|---|---|
| `dmi_mem=$(dmidecode ...)` | install exits silently when `dmidecode` is absent |
| `_resolve_gb_phys` printed its warnings on stdout | the warning text became the VRAM value, then `syntax error` |
| `DET_GPU_COUNT`, `DET_RAM_CHANNELS`, two more `\|\| echo N` counters | under pipefail they hold two lines, then `[[` fails |
| `$USER` unbound (`cmd_register_mcp`, uninstall MCP step) | abort under `set -u` outside a login shell |
| `/etc/udev/rules.d` not created (two writers) | abort on images without udev |
| `dmesg \| grep greenboost` last in `cmd_load` | a load that worked reports failure and rolls the install back |
| `x=$(ls missing \| head -1)` at 7 sites incl. the backup lookup in `do_purge` | abort when the nvidia proc dir or a backup is absent |
| `mrrs_cur=$(setpci ...)` | abort when PCI config is unreadable |
| `_gb_install_cuda_toolkit` unguarded | an unreachable NVIDIA repo aborts a full install (now a warning, like step 4c) |

## 4. The gate: what ran

Container `ubuntu:24.04` (docker daemon reachable without sudo), repo read-only at `/repo`, base packages `python3 sudo kmod rsync curl udev systemd initramfs-tools` from apt. Real: `greenboost_setup.sh` and `install_module.sh`, the file system, `visudo`, `groupadd/groupdel`, the manifest reader. Stubbed (all log to `stubs-called.txt`): `systemctl depmod update-initramfs update-grub grub-mkconfig udevadm dkms ldconfig sysctl apt-get dpkg-reconfigure mokutil gcc cc clang sync setpci`, `lsmod/modprobe/insmod/rmmod` (a flag file stands for "loaded"), `make` (no compiler; `install-libs` copies the prebuilt libraries from the repo), fake kernel headers and a plain file as `/dev/greenboost`. `GREENBOOST_DATAFLUX_LOG` points to `/var/tmp`.

Sequence and result (all PASS, `GATE-EXIT=0`, 8,573 paths before, 3,634 added by the install, 0 of them missing from the manifest):

1. `uninstall --dry-run` on a clean tree: rc 0, tree unchanged.
2. `module-only` rc 0, then `full-install` rc 0. Optional steps that did not run: CUDA toolkit (download fails, now a warning), gb-synapse engine build, pip venvs, Claude CLI registration, NVIDIA GDS.
3. `uninstall --dry-run` on the installed tree: plan printed, tree unchanged.
4. `uninstall` with stdin from `/dev/null`: rc 0, **tree diff against the tree before is empty**.
5. Second `uninstall`: rc 0, tree unchanged.
6. `install_module.sh` install, `--uninstall --dry-run`, `--uninstall`, second `--uninstall`: all rc 0, tree diff empty.

Tree compare ignores `/proc /sys /dev /run /tmp /var/tmp`, `__pycache__`, and the shadow-utils backups `/etc/group- /etc/gshadow- /etc/passwd- /etc/shadow-` (rewritten by `groupadd/groupdel` themselves). The dataflux event history is user data and survives an uninstall by design.

Not done: a hand-edited managed file; `apply` twice (the fake-root harness in `tools/manifest/tests` covers it: 33 tests pass); R2-01 on a box without build dependencies (apt is stubbed); real DKMS, module load, GPU, systemd, initramfs rebuild; Arch and Rocky installs.

## 5. shellcheck

`shellcheck -x` finds 0 errors in every script. Warnings left: main 76, Arch 13, Rocky 22, `install_module.sh` 0, `configure_boot_machine.sh` 0, boot guard 0.

| code | count (main) | decision |
|---|---|---|
| SC2034 unused variable | 38 | keep: globals read by sourced files, other scripts or `eval` |
| SC2178, SC2128 | 13, 6 | false positives: `_ok` is a counter in some functions and an array in others, `local` scoped |
| SC2046 | 7 | keep: `printf '█%.0s' $(seq ...)` relies on word splitting |
| SC2221, SC2222 | 3, 3 | keep: redundant `case` patterns, harmless |
| SC2188, SC2155 | 2, 2 | keep: `>file` truncation idiom; two `local x=$(...)` where the return value is unused |
| SC2024 | 1 | keep: the root shell writes the log on purpose (`sudo -u` runs only `make`) |
| SC2120 | 1 | keep: optional arguments |
| info and style | 97 | no action |

Arch and Rocky carry the same SC2034, SC2046, SC2120 and SC2155 classes plus one SC2038 (`find | xargs`) in Arch; they inherit the INS-11 decision (shared `lib/` first).

## 6. Files changed

`greenboost_setup.sh`, `install_module.sh`, `greenboost_setup_arch.sh`, `greenboost_setup_rocky.sh`, `greenboost_boot_guard.sh` (already fixed in the tree), `tools/manifest/gbmanifest.py`, `tools/manifest/manifest.json` (regenerated), `tools/manifest/tests/test_manifest.py`, `tests/installer/test_static_and_grub.sh`, new `tests/installer/container_gate.sh` and `container_inner.sh`.
