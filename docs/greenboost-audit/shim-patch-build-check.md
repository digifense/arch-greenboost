# Shim patch build check (no GPU)

Date: 2026-10-11. Scope: the two unapplied shim patches, built and tested on scratch copies only. The repository was not modified (this file is the only addition). Nothing was loaded on the GPU, no model, no module, no sudo. `/etc/greenboost/cluster.conf` was only read (it lists `192.168.50.246:9740`, the unreachable peer).

Patches checked:

- `docs/greenboost-audit/patches/0003-shim-free-ordering-passthrough-oom-evict-fork.patch` (RT-08, RT-09, RT-10, RT-11, RT-12).
- `docs/greenboost-audit/patches-round2/arbiter-0001-netc-nonblocking-connect.patch` (300 ms cluster connect, `GB_NET_CONNECT_TIMEOUT_MS`).

Scratch tree: `~/.cache/gb-shim-build/{orig,p0003,arb,p0003arb}` (copies of the shim sources, `features/`, Makefile). Both patches apply cleanly with `patch -p1`, alone and together.

## Toolchain

gcc 15.2, glibc 2.43, CUDA headers present (`/usr/local/cuda-13.4/include`, `/usr/include/cuda.h`), libzstd present, `nvcc` present but not needed (the shim is plain C, no `.cu`). NCCL and valgrind are not installed (valgrind not run, ASan/UBSan used instead).

## Builds

`make shim CC="gcc -Wall -Wextra"` (the real Makefile flags: `-O3 -flto -mavx2 -D_FORTIFY_SOURCE=2`, version script `greenboost_cuda.map`, zstd on).

| Variant | Result | Warnings | .so size |
|---|---|---|---|
| orig | ok | 23 | 285232 |
| 0003 | ok | 23 | 285368 |
| arbiter | ok | 23 | 285352 |
| 0003 + arbiter | ok | 23 | 285488 |

Neither patch adds a warning (the sorted warning lists, line numbers stripped, are identical to orig). The 23 existing warnings are unused functions and parameters (`read_sysfs_string`, `gb_gds_write`, `gb_idle_flush_weights`, `gb_get_nvml_hook`, `gb_vmm_t2_alloc_blackwell_hostnuma`, two unused `size` parameters and similar). No errors.

## Tests that need no device

- `tests/runtime/run.sh` (copied to scratch): 28 report-logic checks, 4 wiring checks, shim and override syntax, 0003 apply+compile check. All ok (the first scratch run failed only because the override source was not copied; fixed, then all ok).
- `tests/c/test_gb_expert_tier.c`: passes, also under `-fsanitize=address,undefined`.
- `tests/runtime/test_report_logic.c` under ASan/UBSan: not rerun (the extracted-region include was not set up in that step; the plain build passes 28/28).
- pytest `test_shim*.py`, `test_exported_symbols.py`, `test_gb_dataflux_shim_decisions.py` against both orig and 0003+arbiter copies: identical result, 81 passed, 5 failed in each. The 5 failures also occur on orig and come from the partial scratch layout (the dataflux tests need more of the repo tree). In the repository itself `test_shim_derivations_not_literals.py` and `test_shim_vmm_attribute_constant.py` pass (10 passed), so the h2d failure in scratch is layout, not the patch. The shim-source-grep tests (`test_shim_oom_truth`, `test_shim_env_contract`) pass on the patched source.
- The `conftest.py` was left out on purpose: it queries GPU free memory.

## Sanitizers

- Whole shim rebuilt with `-fsanitize=address,undefined -O1 -g` (0003 + arbiter), preloaded with `libasan.so` into `/bin/true` and `python3 -I -c pass`: no report, exit 0. Leak detection off (the preloaded runtime reports process-lifetime allocations).
- `greenboost_netc.c` (arbiter) as a standalone harness under ASan/UBSan: clean, 301.7 ms.
- valgrind: not installed.

Limit: these runs execute the constructors and the cluster connect only. The CUDA paths (alloc/free hooks) are not executed without a driver, so RT-08/09/10/12 behaviour is read, not run.

## Measured start latency (peer unreachable)

Every preloaded process reaches the cluster connect in the constructor, even `/bin/true` (the shim is not inert before `gb_netc_init`). Average of 10 runs:

| Command | No preload | orig / 0003 | arbiter / 0003+arbiter |
|---|---|---|---|
| `/bin/true` | under 1 ms | 3379 / 3391 ms | 339 / 338 ms |
| `python3 -c pass` | 13 ms | 3443 ms | 342 ms |

`gb_netc_init()` alone (harness): orig 3071 ms (3 runs, 3070.7 to 3071.7), arbiter 301.6 to 302.0 ms. With `GB_NET_CONNECT_TIMEOUT_MS=50`: 51.2 ms. With `=0` (old blocking path kept as an escape): 2160 ms (the time varies with the neighbour cache, 2.2 to 3.1 s). The `connect` fails with "Connection timed out" in the log, init still returns 0 with 0 remote GPUs, so the local path continues. The 300 ms is paid once per process start while the peer is down; the heartbeat thread retries later.

The `cluster.conf` path is hardcoded (`GB_CLUSTER_CONF`) and must be root-owned, so a scratch conf through an environment variable is not possible; `GREENBOOST_CLUSTER=0` disables the fabric per process (that is how a start without the cost is obtained today).

## Review of RT-07 / RT-08 / RT-10 / RT-13 semantics

What the patches cover: 0003 = RT-08, RT-09, RT-10, RT-11, RT-12. It does not touch RT-07 or RT-13 (RT-13 is the kernel module, RT-14 pool cap too).

- RT-07 (dlsym versioning, glibc 2.34+): not fixed by either patch. Confirmed on this build: `nm -D` shows only `dlopen@@GLIBC_2.2.5` and `dlsym@@GLIBC_2.2.5`; system python3 binds `dlsym@GLIBC_2.34`, so its calls bypass the shim hook. The fix (export both versions from `greenboost_cuda.map`, decide whether the shim or the VMM override owns `dlsym`) is still open. One consequence for 0003: the RT-09 pass-through uses `dlsym(RTLD_NEXT, ...)` from inside the shim, which is the shim's own hook when it resolves to the 2.2.5 definition; it works because `real_dlsym_fn` is set in the priority-101 constructor, but only if that constructor ran (it does, outside PID 1).
- RT-08 (eviction of live blocks): correct and minimal. The whole OOM callback is now behind `GREENBOOST_OOM_EVICT=1`, default off. Side effect to be aware of: the single retry of `gb_overflow_alloc` after eviction is also skipped by default, so with the flag off an exhausted allocation goes straight to the honest OOM (intended). Unchanged: with the flag on, `gb_htable_flush(1)` still frees non-KV blocks the application holds (the inverted `kv_only` meaning is not fixed, only gated).
- RT-10 (free without stream sync): synchronises only when the pointer is shim-owned (`mapped_ptr` or `ext_mem`), so T1 frees pay nothing. Points to check on the card: (a) `cuMemFree_v2` and `cudaFree` use whole-device sync, `cudaFreeAsync` and `cuMemFreeAsync` use the given stream; (b) if `real_cudaDeviceSynchronize` or `real_cudaStreamSynchronize` is NULL the wait is silently skipped and the old behaviour returns; (c) return values of the sync are ignored; (d) a synchronous wait inside a stream capture (CUDA graphs, PyTorch) is illegal and can invalidate the capture if a T2 pointer is freed during capture; the patch has no capture guard; (e) in `cuMemFree_v2` the accounting release (`gb_release_kv_t1_bytes`) runs before the sync, harmless but the order is not strictly "wait then release"; (f) the kernel-side `cuMemHostUnregister`/`munmap` still run after the sync, which is the intended ordering.
- RT-13 (kernel T3 eviction vs CPU mappings): not addressed, needs a kernel change and a test machine. Not in either patch.
- Pool cap overshoot (RT-14): kernel accounting, not in the shim patches.
- RT-11/RT-12 (in 0003): `gb_phase_file_pid` is compared to `getpid()` at unlink, so a forked child does not remove the parent's file; the destructor returns early in a forked child (skips stats, closes and unlink). Compiles clean.
- Arbiter patch: restores blocking mode only on success; on failure the caller closes the fd, so no leak. `EINTR` on `poll` is retried with the full timeout each time (worst case longer than 300 ms under a signal storm; not a practical issue). `strtol` of a bad value gives 0 and selects the old blocking path. IPv4 only, like the rest of the file.

## Still needs the card

Run only when no other job is using the GPU (check first: `nvidia-smi --query-compute-apps=pid,used_memory --format=csv`, expect no rows). Build the candidate in a scratch copy, do not overwrite the installed shim:

```
S=~/.cache/gb-shim-build/p0003arb
ls -l $S/libgreenboost_cuda.so
# 1. smoke: shim forced on, small CUDA job, report profile auto, T2 path exercised
GREENBOOST_ACTIVE=1 GREENBOOST_REPORT_PROFILE=auto LD_PRELOAD=$S/libgreenboost_cuda.so \
  python3 -c "import torch; x=torch.empty(1<<28, device='cuda'); del x; torch.cuda.synchronize(); print('ok')"
# 2. RT-10: free of a T2 pointer after queued work (needs a case that forces T2; lower the VRAM cap or allocate past free VRAM)
#    run the same job with and without the patch, compare for illegal-address errors:
cuda-memcheck --version >/dev/null 2>&1 || true   # compute-sanitizer if installed
compute-sanitizer --tool memcheck env GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 t2_free_test.py
# 3. RT-08: with all tiers full the caller must see a clean OOM (default) and eviction only with the flag
GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 oom_test.py
GREENBOOST_OOM_EVICT=1 GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 oom_test.py
# 4. RT-09: GREENBOOST_DISABLE=1 job must allocate and free through the real driver
GREENBOOST_DISABLE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 -c "import torch; x=torch.empty(1<<26, device='cuda'); del x; print('ok')"
# 5. RT-12: fork then exit() in the child, parent must keep working
GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 fork_test.py
# 6. CUDA graph capture with a T2 free inside capture (RT-10 point d)
# 7. connect patch with the real constructor path on the card, peer still down:
time (GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 -c "import torch; torch.zeros(1,device='cuda')")
# 8. one small model job under the runner, compare tok/s with the installed shim:
greenboost run --help   # then the usual small-model command with GREENBOOST_REPORT_PROFILE=auto
```

`t2_free_test.py`, `oom_test.py`, `fork_test.py` do not exist yet; they are small torch scripts the owner or the next agent has to write (allocate past physical VRAM so T2 is used, launch a long kernel on a stream, free, synchronise, check results; fill all tiers and expect `torch.cuda.OutOfMemoryError`; fork and `os._exit` vs `sys.exit` in the child). The RT-07 fix and RT-13 are not testable from this check and need their own change.
