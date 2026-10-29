# GreenBoost installer audit, round 5 (SP62-02b), 2026-10-11

Scope: the changes main applied to the source after round 4, their coverage in the manifest, new installer tests, and a final gate. Rules kept: no installer run on this machine, no sudo, no systemctl, no module load, no GPU, no `rm` outside the container harness. One container at a time, `nice -n 15`, started with 35 GiB RAM available and 44 GiB swap free.

## Summary in plain words

The source is ready to reinstall. Everything that was added since round 4 is in the manifest (147 covered, 0 not covered), the two new test scripts pass, the container gate passes (install then uninstall leaves an identical tree, 0 installed paths outside the manifest).

What it costs you in practice: nothing now, no installer ran here. What is not broken: boot, the loaded module, ollama, the replay (untouched).

Verdict: **safe to reinstall now: yes**, with the conditions and order in section 5.

## 1. What changed since round 4

| change | where | effect on an install |
|---|---|---|
| `swap-0001-single-swapfile` | `gb_swap_auto_ok`, `gb_swap_conf_get`, `cmd_feed`, uninstall | `GB_SWAP_AUTO=0` in `/etc/greenboost/gb-swap.conf` is honoured, the swapfile is capped by `GB_SWAP_MAX_GB`, its fstab line carries `pri=10`, uninstall removes the fstab line even if the file is gone, `GB_VM_SYSCTL=0` makes `99-zzz-greenboost.conf` hold no `vm.` key |
| `ollama-0001-context-by-model` | `gb_ollama_default_ctx`, `cmd_install_sys_configs` | server drop-in `99-greenboost.conf` carries `OLLAMA_CONTEXT_LENGTH` and `OLLAMA_NUM_CTX` = 8192 (the embedding cap); the ladder value goes to the new `/etc/greenboost/ollama-ctx.conf` (`embedding=`, `chat=`, `default=`); `zz-model-slots.conf` is skipped by the conflict sweep |
| `ollama-0002-unload-asks-lease` | `gb_lease_client.unload_blocked` used by `gb_supervisor`, `gb_reclaim` | no install-list change: `gb_lease_client.py` is already listed (round 4, R4-01) |
| shim `gbdbg_fp` | `greenboost_cuda_shim.c` | per-pid `/tmp/gbdbg_<pid>.log` only with `GREENBOOST_DBGFILE=1`, else `/dev/null`. Takes effect when the shim is rebuilt by the reinstall |

## 2. Manifest

`gbmanifest.py generate` rerun: 172 entries (round 4: 170). New entries: `/etc/greenboost/ollama-ctx.conf` (file) and the `99-zzz-greenboost.conf` opt-out write. `gb-swap.conf` is owner input (read, never written by the installer), so it is correctly not a file entry; the swapfile and its fstab line were already modelled. `coverage`: 147 covered, 0 not covered, 6 reviewed, 19 not applicable.

Manifest tests: 37 pass (33 in round 4 plus 3 new, 1 changed). The changed one, `test_one_writer_for_the_sysctl_file`, assumed a single write statement; `_tune_persist_sysctl` now has two (opt-out line, three keys) so the test now requires that every writer step belongs to that one function. New class `Round5Entries`: `ollama-ctx.conf` is one file entry, no `zz-model-slots.conf` entry, no `gb-swap.conf` write entry.

## 3. New installer tests (`tests/installer/`, both added to `run.sh`)

- `test_ollama_ctx.sh` (16 checks): the real `gb_ollama_default_ctx` (default 8192, ladder 32768 gives 8192, ladder 4096 gives 4096, `GB_OLLAMA_SERVER_CTX` wins); the real `ollama-ctx.conf` write statement is cut from the script and run into a fake root (chat=32768, embedding=8192, default=8192); the drop-in lines take the default function and never the raw ladder; the real conflict-sweep loop runs on a sandbox drop-in directory: `zz-model-slots.conf` stays byte-identical, another drop-in loses its conflicting variable and gets a `.gb-orig` backup.
- `test_shim_dbgfile.sh` (9 checks): the real `gbdbg_fp` text is cut from the shim, its `/tmp/gbdbg_` path redirected into the sandbox, compiled with `-Wall -Werror -fsanitize=address,undefined` and run: unset, `=0` and empty create no file; `=1` creates exactly one per-pid file holding both lines. Also checks the source has exactly one `snprintf` to `/tmp/gbdbg_`. Nothing is created in `/tmp`.

## 4. Results (ran)

| check | result |
|---|---|
| `bash -n` | clean: `greenboost_setup.sh` and `tests/installer/*.sh` |
| shellcheck | 0 findings at `-S error`; 86 at `-S warning` on the setup script and tests (round 4: 76 for the main script; the new tests add only SC2034 "unused variable" on names consumed by `eval`) |
| `tests/installer/run.sh` | 24, 14, 29, 7, 14, 16, 9: 0 failed |
| `python3 -m pytest tools/manifest/tests` | 37 passed |
| `gbmanifest.py coverage` | 147 covered, 0 not covered |
| `tests/installer/container_gate.sh ~/.cache/gb-round5-gate` | `GATE-EXIT=0`: 3,635 paths added by install, tree diff after install and uninstall EMPTY, second uninstall unchanged, `install_module.sh` install and uninstall EMPTY, 0 of 3,635 not in the manifest. Log: `~/.cache/gb-round5-gate.log` |

## 5. Still needs real hardware

Not provable in the fake root or the container: the module build and load (DKMS and `modprobe` are stubbed), the GPU and the rebuilt shim under a real Ollama runner (confirm no new `/tmp/gbdbg_*` appears), real systemd (`daemon-reload`, the ollama restart picking up `OLLAMA_CONTEXT_LENGTH=8192`, clients reading `ollama-ctx.conf`), real `swapon` with `pri=10` and an existing system swapfile, the lease check in `gb_supervisor` and `gb_reclaim` against a live arbiter, a reboot with the boot guard. Arch and Rocky flows are unchanged and were not run.

## 6. Verdict and exact owner order

**Safe to reinstall now: yes.** Conditions as in round 4: the replay and other jobs finished or paused (the `ops/owner/20` and `install.sh` guards refuse otherwise).

1. Stop the engine and any replay (`grep -l running /home/ferran/Dev/investing/engine/var/jobs/*/job.json` must list nothing).
2. `/home/ferran/Dev/investing/ops/owner/00-preflight.sh`.
3. `/home/ferran/Dev/investing/ops/owner/20-greenboost-apply-all.sh --dry-run`, then `--check`, then `20-greenboost-apply-all.sh`.
4. Full installer only if wanted: `sudo ./greenboost_setup.sh uninstall --dry-run`, then `sudo ./greenboost_setup.sh full-install` without `GB_ASSUME_YES`. Re-serve any gb-synapse model by hand.
5. **After the reinstall the shim is rebuilt**, and the old per-pid logs stop being written only from then on. Run `/home/ferran/Dev/investing/ops/owner/30-clean-gbdbg-logs.sh` once more (`--dry-run` first) to free what the old shim wrote meanwhile.
6. Verify: `/etc/greenboost/ollama-ctx.conf` exists with `chat=` and `default=8192`; `99-greenboost.conf` shows `OLLAMA_CONTEXT_LENGTH=8192`; `zz-model-slots.conf` still present; `/etc/greenboost/gb-swap.conf` unchanged; `ls /tmp/gbdbg_* | wc -l` stops growing.
7. Then `/home/ferran/Dev/investing/install.sh` (guarded).

Rollback is unchanged from round 4 section 8: `20-greenboost-apply-all.sh --rollback`, `99-rollback.sh`, `sudo greenboost restore`, `sudo ./greenboost_setup.sh uninstall`.

## 7. Files changed in this round

`tools/manifest/manifest.json` (regenerated), `tools/manifest/tests/test_manifest.py`, `tests/installer/test_ollama_ctx.sh` (new), `tests/installer/test_shim_dbgfile.sh` (new), `tests/installer/run.sh`, this file. `greenboost_setup.sh` needed no fix this round. Test sandboxes are left under `~/.cache/gb-round5-tmp/` and the gate output under `~/.cache/gb-round5-gate/` for the owner to remove.
