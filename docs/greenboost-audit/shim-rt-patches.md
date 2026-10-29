# Shim runtime patches, round 2 (RT-07, RT-13 shim side, RT-10 remainder)

Date: 2026-10-11. Nothing here is applied to the repo sources. Patches are in `docs/greenboost-audit/patches-round2/`, built and tested in the scratch copy `~/.cache/gb-shim-rt/` (`orig` = current sources, `w07`, `w13`, `all`, `*asan` = sanitizer builds). No GPU, driver, sudo or module was used: the tests run against a stub `libcuda.so.1`.

## Summary

| Finding | Patch | Status |
|---|---|---|
| RT-07 dlsym/dlopen versioning (glibc 2.34+) | `shim-0004-rt07-dlsym-versioning.patch` | fixed in the shim, tested without a device |
| Shim T2 cap overshoot (the "pool cap" race; the audit file calls the kernel-side one RT-14) | `shim-0005-rt13-pool-cap.patch` | fixed in the shim, tested without a device |
| RT-10 free inside CUDA graph capture | none | no safe fix without the card; see below |

A naming note: `runtime-audit.md` numbers the kernel T3-eviction-vs-CPU-mapping problem RT-13 and the pool cap race RT-14. This round took the brief's "RT-13 pool cap overshoot" to mean the cap race. The shim has its own T2 cap (`gb_t2_overflow_bytes`), and three of its allocation paths still checked it and charged it after allocating. The kernel module (`greenboost.c`) is untouched, so the audit's RT-13 (kernel T3 eviction) and the kernel half of RT-14 stay open.

## RT-07: dlsym and dlopen hooks missed glibc 2.34 callers

**Finding.** The shim exported `dlsym` and `dlopen` only at `GLIBC_2.2.5`. A binary built on glibc 2.34 or newer references `dlsym@GLIBC_2.34`, which does not match, so its calls went straight to libc and skipped the hooks. Reproduced without a GPU: with the current shim preloaded, a probe bound at 2.34 resolves `dlsym` and `dlopen` to libc, and `dlsym(libcuda, "cuMemGetInfo_v2")` returns the driver's function instead of the shim's.

**Fix (shim-0004).** Three files.
- `greenboost_cuda.map`: a `GLIBC_2.34 { dlopen; dlsym; }` node after the 2.2.5 one.
- `greenboost_cuda_v12.c`: two trampolines renamed with `.symver` to `dlsym@GLIBC_2.34` and `dlopen@GLIBC_2.34`. They call the same hook bodies, so both versions behave identically. This is the same pattern already used for `libcudart.so.12`, in the file that is built without LTO so `.symver` survives.
- `greenboost_cuda_shim.c`: the real `dlsym`/`dlopen` lookup moves out of the priority-101 constructor into `gb_dlsym_resolve_real()`, and the hooks call it if the pointers are still NULL. Reason: once 2.34 callers reach the hooks, a caller that runs before the shim's constructors (a sanitizer runtime preloaded first showed it as a startup segfault) would get NULL from `dlsym`. Now it gets glibc's answer. `dlvsym` is not interposed, so the lazy call cannot recurse.

**Not fixed.** Whether the shim or `greenboost_vmm_override.c` owns `dlsym` when both are preloaded. The override defines an unversioned `dlsym`, which matches references of any version, so whichever library comes first in `LD_PRELOAD` wins and the other hook never runs. That is a policy decision (and the override file was out of scope). Until it is made, the shim must be listed before the override. The GPU run below covers it.

## Shim T2 cap overshoot

**Finding.** The cap check in Path A (pinned), Path B (HostReg) and the `cuMemCreate` host fallback read `gb_t2_overflow_bytes`, compared, allocated, and added afterwards. Two threads that each fit alone could both pass the check. The Blackwell path and `gb_frontload_split_alloc` already used the atomic reservation helper from an earlier fix; these three did not.

**Fix (shim-0005).**
- `gb_t2_try_reserve` becomes a compare-and-swap loop: the counter never exceeds the cap, a refused caller cannot make a concurrent caller that would fit look over the cap, and `bytes > cap - cur` avoids `size_t` wrap. When the cap is disabled it still accounts the bytes. Before, it skipped the add while every free subtracted, so the counter could wrap.
- `gb_t2_release_reserved` always subtracts (it was a no-op when the pool size was 0, the other half of the same mismatch).
- Path A, Path B and `cuMemCreate` reserve before allocating and release on every failure path. The late `atomic_fetch_add_explicit` on success is removed because the reservation already charged it. Path A releases before falling through to Path B, which reserves for itself. The early advisory cap checks stay as a cheap reject.

**Cost to be aware of.** Behaviour with one thread is unchanged. The cap now holds exactly, so a workload that used to overshoot silently will now get `CUDA_ERROR_OUT_OF_MEMORY` at the cap, which is what the cap is for.

## RT-10 remainder: free inside a CUDA graph capture

**What 0003 does.** For a T2 pointer it synchronises the stream (or the device) before the host-side unregister and unmap. Outside a capture that is right.

**The remaining risk.** A synchronous wait during stream capture is illegal. It either fails the call or invalidates the capture, which PyTorch reports as a capture error.

**Why there is no 0006.** A guard that skips the wait when `cudaStreamIsCapturing` is true is easy to write, but skipping the wait is not safe: the host memory would then be released while the work that uses it has not run yet (the original RT-10 bug), and for a graph the work runs later, on every replay. Deferring the release is also not provably safe: the pointer's lifetime is the graph's, which the shim cannot see. The remaining option is to never hand out T2 memory while a capture is active (return T1 or OOM instead), which changes placement and needs knowledge I do not have without the device: whether PyTorch's capture-time `cudaMallocAsync`/`cudaFreeAsync` ever reaches the T2 path on this machine, and whether the driver reports capture on the legacy stream. Writing code on a guess here could trade a clean error for silent wrong data, so no patch is offered.

**What a GPU test must show** (owner runs it, see below): (1) a CUDA-graph capture of a model step under the shim with T2 forced (small VRAM cap or an allocation past free VRAM) completes with no `cudaErrorStreamCaptureInvalidated`; (2) no T2 allocation or free occurs during capture (the shim's debug log has no `ALLOC_A`/`ALLOC_B`/free line between `cudaStreamBeginCapture` and `cudaStreamEndCapture`); (3) replaying the graph 1000 times gives results identical to a run without the shim, under `compute-sanitizer --tool memcheck` with no illegal address. If (2) fails, 0006 should be "refuse T2 while capturing", with that test as its acceptance.

## Tests run

All in the scratch copy; the four test files are mirrored as new files in `tests/` (named `shim_rt07_*` as the brief required, so the RT-13 pair carries that prefix too). They are not named `test_*`, so `pytest` does not collect them. Run them directly.

| Check | Command | Result |
|---|---|---|
| `git apply --check` of 0004 and 0005 against the repo | `git apply --check docs/greenboost-audit/patches-round2/shim-0004-rt07-dlsym-versioning.patch` (same for 0005) | both clean |
| Both on top of `patches/0003-shim-...patch`, in order 0003, 0004, 0005 | `patch -p1` in the scratch `all/` | clean (offsets only), builds, both tests pass |
| Build, real Makefile flags plus `CC="gcc -Wall -Wextra"` | `make shim CC="gcc -Wall -Wextra"` | 23 warnings before and after, same set (diffed with line numbers stripped) |
| Build with sanitizers | `make shim CC="gcc -fsanitize=address,undefined -fno-omit-frame-pointer -Wall -Wextra"` | builds, same 23 warnings |
| RT-07 probe, unpatched shim | `python3 tests/shim_rt07_dlsym_versioning.py <shim.so> <scratch>` | FAIL as expected: 2.34 probe resolves to libc, hook not reached |
| RT-07 probe, patched shim | same | OK: both 2.34 and 2.2.5 probes reach the shim; hook returns the shim's `cuMemGetInfo_v2`; passthrough and `RTLD_NEXT` fine |
| RT-07 probe, ASan+UBSan shim | `GB_PRELOAD_PREFIX=$(gcc -print-file-name=libasan.so) python3 tests/shim_rt07_dlsym_versioning.py ...` | OK, no sanitizer reports |
| RT-13 unit test, patched source | `python3 tests/shim_rt07_rt13_pool_cap.py <greenboost_cuda_shim.c> <scratch>` | OK in plain -O2 and ASan+UBSan: 50 rounds x 16 threads, fake allocator peak never above the cap, counter equals the really allocated bytes, no wrap at `SIZE_MAX`, cap-disabled accounting balanced |
| Same test, the pre-patch check-then-add shape | built into the test | overshoot reproduced every run (peak 383 and 386 against a cap of 220) |
| Static check | in the RT-13 driver | no charge-after-alloc left in the three sites |

Test caveats, stated plainly. The ASan copy of the shim carries `no_sanitize_address` on the five dlsym-path functions (scratch only, not in the patch), because `libasan` itself calls `dlsym` while initialising and instrumented code cannot run then. With `libasan` preloaded first it also owns `dlopen`, so the probe skips the `dlopen` resolution check in that mode. The RT-13 unit test runs the shipped helper code (extracted between the `GB_T2_CAP_BEGIN/END` markers) with a fake allocator; it does not drive `gb_overflow_alloc_ex` itself, which needs a driver. ThreadSanitizer was tried and dropped: the spin-start of the threads never finished under it. The stub driver never initialises the full shim, only enough for `dlsym` to take the hook path.

## What still needs the card

Run only when nothing else uses the GPU: `nvidia-smi --query-compute-apps=pid,used_memory --format=csv` must print no rows. Build the candidate in a scratch copy (do not overwrite the installed shim), then:

```
S=~/.cache/gb-shim-rt/all            # 0003 + 0004 + 0005 applied; rebuild if sources changed
# RT-07 on the real driver: system python3 (binds 2.34) must now get the hooks
GREENBOOST_ACTIVE=1 GREENBOOST_DEBUG=1 LD_PRELOAD=$S/libgreenboost_cuda.so /usr/bin/python3 -c \
  "import ctypes; l=ctypes.CDLL('libcuda.so.1'); print(l)"   # expect '[GreenBoost] dlsym hook' lines
# RT-07 ordering with the VMM override: both preloaded, shim first, then override first; record which one answers
GREENBOOST_ACTIVE=1 LD_PRELOAD="$S/libgreenboost_cuda.so $PWD/libgreenboost_vmm_override.so" /usr/bin/python3 -c "import torch; print(torch.cuda.mem_get_info())"
# RT-13 shim cap: parallel allocations past the cap must OOM cleanly, never exceed it
GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 t2_parallel_alloc.py   # 8 threads, each torch.empty past free VRAM; read t2 bytes from the stats file
# RT-10 / capture: the three checks listed under "What a GPU test must show"
compute-sanitizer --tool memcheck env GREENBOOST_ACTIVE=1 LD_PRELOAD=$S/libgreenboost_cuda.so python3 t2_graph_capture_test.py
```

`t2_parallel_alloc.py` and `t2_graph_capture_test.py` do not exist yet: small torch scripts. The first starts 8 threads that each allocate chunks of a quarter of the cap and asserts the sum of successful chunks never exceeds `GB_T2_INFERENCE_CAP_PCT` percent of the pool. The second captures a `torch.cuda.CUDAGraph` of a model step with T2 forced, replays it, and compares against a run without the shim.
