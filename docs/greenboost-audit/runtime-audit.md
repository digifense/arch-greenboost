# GreenBoost runtime audit (GA2): kernel module, CUDA shim, vmm override

Written 2026-10-10 for the trading project's GreenBoost audit (plan: `docs/greenboost-audit/PLAN.md`). Scope: `greenboost.c`, `greenboost_cuda_shim.c`, `greenboost_vmm_override.c`, `Kbuild`, `Makefile`. Read-only audit of the running system: nothing was loaded, no GPU job was run, no sudo, no module touched. The installed shim (`/usr/local/lib/libgreenboost_cuda.so`, 281032 bytes, dated 2026-10-10 02:28) is byte-identical to the one built in this repository before this audit (checked with `cmp`), and already contains patch 0001 (the honest OOM line).

Evidence labels: **measured** (a command or a file on this machine), **read** (the code says so, not run), **inferred** (reasoned from read code or from a source, not reproduced). A finding without a reproduction is a suspicion and says so.

## What this means in one page

The capacity the shim reports is a policy, not a bug: the pooled 126.57 GiB is 11.57 GiB of card plus the T2 pool (42 GiB) plus the T3 file (73 GiB), and the sysfs parameters on this machine add up to it (measured). It becomes a bug when a program that sizes itself from free memory is told the pooled figure. Two things were wrong around that policy and are fixed in the source tree (patch 0002, covered by a userspace test): the NVML memory calls ignored `GREENBOOST_REPORT_PHYSICAL_VRAM=1`, so any tool asking NVML (for example torch's used-memory call) still saw the pool, and the shim's `physical_vram_free_mb` printed 0 until the first allocation.

The more serious problems are about lifetime, not capacity. When every tier is full the shim evicts allocations the application still holds pointers to (RT-08). A T2 buffer is released on the host without waiting for the stream that uses it (RT-10). In the kernel module, T3 eviction ignores CPU mappings and registered host pages (RT-13) and the pool accounting can be overshot by parallel allocations (RT-14). None of these has been reproduced; each has a proposed fix and none is installed. T3 is enabled on this machine (`nvme_pool_gb=73`, measured), so RT-13 is not dormant, although the default hugepage T2 buffers are excluded from eviction by code (read) which narrows it.

What is not broken: the kernel module frees T2 buffers when the owning process dies, because closing the dma-buf fd drops the last reference (read, and what the kernel documentation says). The Blackwell VMM guard and the dlsym recursion guard in the override are sound. The OOM line from patch 0001 is correct and is already installed.

## Step 0: research (11 sources kept in `research/notes/`, tag greenboost-audit)

Fetched with `hyperresearch fetch`, copied to `/home/ferran/Dev/investing/research/notes/`. Two more notes already existed (CUDA runtime memory reference, `625-...`). Not obtained: NVML `nvmlDeviceGetMemoryInfo` reference (404), man7 `dlsym` and `pthread_atfork` (timeouts), a primary source on DMA-BUF import into CUDA on Blackwell, and any source showing a shim spoofing `cudaMemGetInfo` and breaking PyTorch.

| Topic | Note | What it gave the audit |
|---|---|---|
| `cuMemGetInfo` | `626-memory-management-cuda-driver-api-...` | Documented only as "free and total memory". A shim has to hook the runtime and the driver variant, and the `_v2` alias. |
| VMM | `647-virtual-memory-management-...` | `cuMemCreate` needs `cuMemAddressReserve`, `cuMemMap`, `cuMemSetAccess`; host-located allocations are not IPC capable. |
| Entry points | `611-driver-entry-point-access-...`, forum note on `cuGetProcAddress` | Function pointers come from `cuGetProcAddress`; a preload that only wraps exported names is bypassed. Basis of RT-06. |
| dma-buf | `buffer-sharing-and-synchronization-dma-buf-...` | Released on last reference (fd close); a forked child inherits the fd. Basis of RT-12 and RT-15. |
| Blackwell | `chapter-44-open-linux-kernel-modules` | Blackwell runs only on the open kernel modules; HMM and dma-buf for CUDA are open-flavour features. |
| Driver CVE | `cve-2026-47601-...` (published 2026-09-30, unanalysed) | Permission flaw in the open driver's dma-buf import. Not a GreenBoost bug; checking the installed driver version is for the security audit. |
| Fork | `cuda80-bug-child-process-forked-after-cuinit-...` | A child forked after `cuInit` cannot use CUDA; fork first, then create the context. Atfork handlers can only reset the shim's own state. |
| Oversubscription | two NVIDIA technical blog notes | Capacity is virtual; slowdowns range up to 100 times with access pattern; zero-copy pinned host memory beats page migration for single-use data but is capped by the link. Adversarial answer to "why tiering shims hurt". |
| Allocator | `reading-nvidia-gpu-memory-correctly-...` (secondary) | The caching allocator reserves large blocks; it frees its cache and retries only after a failed `cudaMalloc`. It does not show the allocator sizing from `cudaMemGetInfo`, so that claim stays inferred. |

## The capacity-reporting contract (what each interface says today)

| Interface | Virtual profile (default) | Physical profile | Where |
|---|---|---|---|
| `cuMemGetInfo_v2`, `cudaMemGetInfo` | total = card + T2 + T3 (+ feeders); free = card free minus workstation reserve, plus T2 free, plus T3 only before the inference phase | real free and total, no reserve | shim `cuMemGetInfo_v2` (~9050), read |
| `cuDeviceTotalMem_v2`, `cudaGetDeviceProperties` | card + T2 + T3 + feeders + NVLink | real | shim ~9249, read |
| `nvmlDeviceGetMemoryInfo` v1, v2, v3 | total = card + T2 only (no T3); free + T2 free; `used` untouched | before 0002: same as virtual (ignored the flag); after 0002: real | shim ~10207 to 10270, read |
| `sysinfo()` | totalram and freeram inflated by the pool | not governed by the flag | shim ~10671, read |
| `nvidia-smi` | real | real | not hooked |

RT-04 below is the inconsistency between those rows. The decision the audit proposes: a **workload profile**, chosen at init. `GREENBOOST_REPORT_PROFILE=physical|virtual|auto`; `auto` reports the physical card to every process except the tier-aware servers on a list (`ollama`, `llama-server`, `llama-cli`, `llama-bench`, replaceable with `GREENBOOST_VIRTUAL_COMMS`). An explicit profile beats the old `GREENBOOST_REPORT_PHYSICAL_VRAM=1`. The default stays virtual, because flipping it changes what Ollama sees; flipping it to `auto` is a one-line owner decision once `auto` has run for a while. The per-process index the brief asks for already exists: `shim_stats.<pid>` carries `report_physical_vram` (and now `physical_vram_source`), so no new file was added.

## Findings

Severity: high (wrong data, crash or leak under ordinary use), medium (wrong under a plausible condition), low (hygiene or narrow). Status: **fixed** (applied to the source tree, tested in userspace, not installed), **proposed** (patch file only), **open**.

### Capacity reporting and telemetry

**RT-01, medium, design.** The pooled capacity reaches programs that size from free memory. Evidence: measured, 126.57 GiB from `greenboost.md` and `/sys/module/greenboost/parameters` (`virtual_vram_gb=42`, `nvme_pool_gb=73`, card 11.57 GiB); read, `cuMemGetInfo_v2` returns `real_total + gb_virtual_vram_bytes`. Effect: a framework sizes a pool or batch against memory that is DDR or NVMe behind PCIe, then fails with a message naming the pooled total (the 2026-10-09 tsfm-train OOM). Fix: RT-03.

**RT-02, high, fixed.** The three NVML hooks ignored `g_report_physical_vram`. Evidence: read, the old hooks always added `gb_t2_pool_bytes`; the flag was only read in the CUDA hooks. Effect: a job started with the physical flag still saw the pool through NVML. Torch reads used memory through NVML in `device_memory_used` (inferred, not fetched). Fix: one shared `gb_nvml_inflate()` that does nothing in the physical profile and adds with saturation otherwise. Test: `tests/runtime/run.sh` (unit test of the function, and a check that all three hooks call it).

**RT-03, medium, fixed.** No way to say "physical for scripts, pooled for model servers" without setting an environment variable per caller. Fix: `gb_report_profile_resolve()` and the `GREENBOOST_REPORT_PROFILE` variable described above; an unknown value prints a warning and falls back to the legacy flag. Test: 13 cases of the profile matrix, including exact-name matching (`olla` and `ollama2` are not `ollama`). Not changed: the default.

**RT-04, medium, open.** The interfaces disagree. Reads: `cuMemGetInfo` total includes T3 but its free excludes T3 once the phase is INFERENCE, so `used = total - free` shows about 73 GiB that nothing allocated; NVML total excludes T3; `cuDeviceTotalMem` adds the NVLink pool and `cuMemGetInfo` does not. NVML `used` is never adjusted, so `free + used != total`. Effect: monitoring and OOM messages show different totals for the same card. Fix (not applied, needs a decision on which total is the contract): one function returning the virtual report, used by all of them.

**RT-05, medium, fixed.** `physical_vram_free_mb` prints 0 until the first allocation. Evidence: measured, `tests/test_gb_telemetry.py:824` exists to treat the 0 as "unread"; read, the value comes from `g_cached_free_vram`, which only `gb_refresh_meminfo_cache()` writes, and that runs from `gb_needs_overflow()` on the first allocation (`greenboost_cuda_shim.c:6162`, `:6187`). Effect: the first telemetry of a new process says the card is full. Fix: the init probe keeps the NVML handle; telemetry takes a CUDA cache younger than 2 s, else NVML (no CUDA context needed), else a stale cache, else it says `physical_vram_source=none`. The `0` stays for old readers; the new key tells them it means unknown. I did not seed the allocation cache itself: its first refresh must still come from the allocation path, so allocation decisions are unchanged. Test: the exact bug case (cache never filled, NVML available) returns NVML numbers; with no NVML it returns "unknown" and 0.

### Interposer mechanics

**RT-06, medium, read plus source.** `cuGetProcAddress_v2` is not exported (measured: `nm -D` on the installed shim lists `cuGetProcAddress` only), and the hook behind `cuGetProcAddress` takes a 5-argument form under the old name. `cudaGetDriverEntryPointByVersion` (shim ~11474) forwards to the real function without passing the result through `gb_get_hook()`. NVIDIA documents that function pointers obtained this way bypass preloaded symbols. Effect: a framework that resolves `cuMemCreate`, `cuMemGetInfo_v2` or the free calls through the entry-point functions gets the real driver, so the T2 fallback and the physical or pooled report do not apply to it (inferred; this is also how PyTorch's expandable segments reach `cuMemCreate`, the case patch 0001 documents). Fix (proposed, not written because it needs a PyTorch-level test): export `cuGetProcAddress_v2` with the right signature and run `gb_get_hook()` over the result of both entry-point calls.

**RT-07, medium, measured plus inferred.** The shim exports `dlsym@@GLIBC_2.2.5` and `dlopen@@GLIBC_2.2.5` only (measured, `nm -D`). System Python on this machine binds `dlsym@GLIBC_2.34` (measured); the engine's venv Python and the `ollama` binary bind 2.2.5 (measured). glibc here is 2.43. A reference that names version 2.34 does not match a definition versioned 2.2.5, so for binaries built against glibc 2.34 or newer the shim's `dlsym`/`dlopen` hooks do not run (inferred from the symbol-versioning rules; not reproduced, because reproducing needs the shim loaded). Effect: the same shim behaves differently under two interpreters on one machine, and `RTLD_DEEPBIND` is not stripped for the newer ones. Second part: `greenboost_vmm_override.c` also defines an unversioned `dlsym`; if it is preloaded first, the shim's `dlvsym(RTLD_NEXT,"dlsym","GLIBC_2.34")` bootstrap reaches libc and the shim's own `dlsym` hook is never used in that process (read). Fix (open): export both versions from the shim's map file; decide which of the two libraries owns `dlsym`.

**RT-12, medium, proposed.** `fork()` without `exec`. The atfork child handler resets locks and clears the Blackwell table (read) but not the main hash table, and the destructor then runs `gb_htable_flush(0)`, destroys external-memory handles and closes fds that belong to the parent's CUDA state if the child leaves through `exit()` (shim `gb_shim_fini`, ~6093). `gb_in_child_after_fork` is set and never read (measured by grep). Effect: a forked worker that exits normally can hang or crash in the CUDA runtime, and NVIDIA documents that a forked child cannot use CUDA. Fix: patch 0003 returns early from the destructor in a forked child.

**RT-11, low, proposed.** `/run/greenboost/phase` is removed by every shimmed process at exit (shim ~6149), including processes that never wrote it, so a short-lived tool tells the daemon "the CUDA process has exited" while the real one still runs. Fix: patch 0003 removes it only from the pid that wrote it.

**RT-20, medium, inferred.** CUDA graphs. `cudaStreamBeginCapture` is a pass-through; `real_cudaStreamIsCapturing` is resolved at init and never used (measured by grep). The allocation hooks route a large request to T2, which calls `cuMemHostRegister` and maps memory, and the free hooks unmap at call time. Under capture, host registration is not legal and a free recorded in the graph must not release memory a replay will use. Effect: capture fails with an unsupported-operation error, or a replay touches freed memory. Not reproduced. Fix (proposed in this text, not coded): when the stream is capturing, skip the overflow route and call the real allocator, and defer T2 frees until capture ends.

**RT-19, low, read (cluster only).** `cudaMemcpyAsync` with a feeder pointer performs the network copy synchronously at call time (shim ~10950), so it is not ordered after earlier work on the stream. Not active here (no feeder, `gb_netc_is_active()` false: inferred from `greenboost.md`, not checked).

**RT-23, low, read.** `sysinfo()` inflates total and free RAM by the pool in every shimmed process, including non-CUDA tools started under `greenboost run`. Programs that size caches from it see 42 GiB more RAM than exists. Fix: apply it only when the process loaded libcudart (open).

**RT-18, low, read.** The override caches the compute capability of the first device queried and `cuMemAddressReserve` always probes device 0. Harmless on this one-card machine; wrong on a mixed box. If the probe runs before `cuInit` it fails, nothing is cached, and the VMM attribute is reported as supported, which is the race `GREENBOOST_FORCE_CC_MAJOR` exists to avoid.

### Allocation, tiers, OOM

**RT-08, high, proposed.** When all tiers are full, `gb_smart_overflow_alloc` runs an "OOM callback": `gb_htable_evict_kv_arc()` unmaps live KV allocations and, if that is not enough, `gb_htable_flush(1)` frees every non-KV entry (shim ~7926, ~7929). The flush parameter is named `kv_only` and does the opposite: it skips KV and frees weights and activations. The application still holds device pointers to all of them. Effect: after an exhausted allocation, the next kernel that touches an evicted block gets an illegal address or reads unmapped memory; the caller was never told. The idle variant of the same flush has a comment saying exactly this would happen, which is why it is never called (`gb_idle_flush_weights`, no callers, measured by grep). Reachability: needs T2 and T3 both full (42 + 73 GiB here), which is unlikely on this box; the effect if reached is corruption instead of the clean OOM the caller could handle. Fix: patch 0003 makes the eviction opt-in (`GREENBOOST_OOM_EVICT=1`), default off, so the caller gets the honest OOM line.

**RT-09, medium, proposed.** While the shim is inert (`GREENBOOST_DISABLE=1`, or deferred init before the first call), `cuMemAlloc_v2` and `cudaMallocAsync` return an out-of-memory error instead of passing through, and `cuMemFree_v2`, `cudaFree` and `cudaFreeAsync` return success without freeing (shim ~7966, ~8747, ~8422, ~8865, ~8807). `cudaMalloc` and `cuMemCreate` pass through correctly. Effect: a false OOM on a healthy card for any driver-API client, and a leak for pointers allocated by the pass-through. Fix: patch 0003 passes all five through.

**RT-10, high, proposed.** Frees of T2-backed pointers do not wait for the work using them. `cudaFree` and `cuMemFree` synchronise with the device and the stream-ordered frees promise to run after earlier work on the stream; for a T2 pointer the shim never calls the real free, it calls `cuMemHostUnregister`, `munmap` and `cudaDestroyExternalMemory` immediately on the calling thread (shim ~8461 to 8490, ~8830, ~8900, ~10345). Effect: a kernel or copy queued before the free reads host memory that has been unmapped: an illegal-address error, or silent wrong data. This is the "async copies" part of the brief. Not reproduced. Fix: patch 0003 synchronises the stream (or the device for the synchronous frees) before the host-side release, and only for pointers the shim owns, so ordinary T1 frees pay nothing.

**RT-24, low, read.** `cudaFree` turns `cudaErrorInvalidValue` into success (shim ~8905). That hides double frees and frees of wrong pointers. It was added for a context-teardown race; narrowing it to "after the context is gone" is open.

**OOM paths and text (read, partly measured).** False OOM: RT-09 (inert shim) and the stale 50 ms cache of free VRAM in `gb_needs_overflow` (a burst of allocations is decided against old numbers; the code retries through the smart path on a real driver OOM, which is correct). Real OOM: all tiers return one CUDA out-of-memory error whatever the cause (kernel `-ENOMEM`, `-ENOSPC`, cap reached); the log line says which tier refused, the framework message does not. The honest line from patch 0001 is in the installed shim (measured: the string is present). The kernel's guard text names available memory, reserve and request in MiB, which is accurate.

### Kernel module

**RT-13, high, read (T3 is enabled here).** `gb_t3_evict_buf` writes a buffer to the T3 file, then frees its pages after checking only `active_mappings` (importer attachments) and `dma_resv` fences (`greenboost.c:448` to `~580`). A CPU mapping created by `gb_mmap` with `vm_insert_page`, and the host pages a `cuMemHostRegister` registered on that mapping, are neither. After eviction the driver has dropped its reference but the mappings keep the pages alive: memory is not reclaimed, the accounting says it moved to T3, and a later promotion creates new pages from a snapshot that no longer matches what the process writes through the old mapping. Reachability: only 4K-page buffers are candidates (`buf->hugepages` is skipped), and `use_hugepages=1` is set (measured), so T2 buffers from the default path are not candidates; the T3 safety-net and `GB_ALLOC_NO_HUGEPAGE` buffers are. Not reproduced. Fix (open, kernel change, needs a test machine): refuse eviction while `file_mapcount` or an mmap count on the buffer is non-zero, or evict by unmapping the VMAs first.

**RT-14, medium, read.** The pool cap is checked against `pool_allocated` at the start of `gb_alloc_buf` and the counter is incremented only after the pages exist (`greenboost.c:1436`, `:1559`), with no lock between. Two or more parallel allocations that each fit alone can overshoot the cap together, and the free-RAM guard has the same shape (`si_mem_available` read once). `gb_pin_user_buf` has the same pattern. Effect: the pool exceeds `virtual_vram_gb` and the safety reserve under parallel loads. Fix: reserve the bytes with an atomic add before allocating and undo on failure.

**RT-15, medium, read.** Dead-process cleanup is weaker than its comments. `gb_release_pid_buffers` takes and drops one reference per buffer, so it frees nothing (the function says so in its own comment); the only real cleanup is the fd close at process exit, which is correct and is what the kernel documentation promises. The owner is recorded with `task_pid_vnr(current)`, which is the thread id, and `gb_close` uses it too (`greenboost.c:1191`, `:1565`, `:3451`). `gb_reap_dead_pids` asks whether that thread still exists. Today this is harmless because the function is a no-op. It becomes a bug the day someone makes it free: the thread that allocated may have exited while the process lives, and live buffers would be released. A forked child that closes an inherited `/dev/greenboost` fd also runs the release under its own id. Fix: record `task_tgid_vnr` and keep the release a no-op until it can be made safe.

**RT-16, medium, read.** The allocation loops (`greenboost.c:~1493` to `~1560`) allocate and zero tens of GiB page by page with no `cond_resched()` (the file has none, measured: count 0) and no check for a fatal signal. The 2 MiB path uses `GFP_KERNEL | __GFP_ZERO | __GFP_COMP` without `__GFP_NORETRY`, so a fragmented machine can stall in compaction before falling back to 4K. Effect: a 40 GiB request holds the calling task in the ioctl for seconds, killing it does not interrupt it, and on a non-preemptible kernel the scheduler complains. Fix: `cond_resched()` and `fatal_signal_pending()` every few hundred pages.

**RT-17, medium, measured.** `safety_reserve_gb=4` is set explicitly on this machine, although the module's own derivation is 8% of RAM with a 6 GiB floor (`greenboost.c:3590`, which exists because 4 GiB was found too small). RAM is 62 GiB, `virtual_vram_gb=42`, and the box runs a replay of about 40 GB and a soak (the agent rules say so). The default hugepage T2 buffers cannot be evicted, so when the watchdog trips the guard (`greenboost.c:~3300`) its "evict 25%" does nothing for them and the only effect is that new GreenBoost allocations fail. Effect: pinned T2 can take memory the other jobs need; the guard protects 4 GiB. Fix (owner decision, a modprobe option): clear `safety_reserve_gb` so the derivation applies, or set it to at least 8 GiB.

**RT-22, low, read.** A hung but alive process (stopped, or stuck in the driver) keeps its pinned T2 until it dies; nothing in the module ages a holder, and the debugfs residency file shows the pid but not the age of a buffer. Reclaiming means ending the process, which only the owner may decide. Fix (open): add an age column to `residency`.

**RT-21, low, read.** GPU reset or an Xid error. The shim has no detection (no reference to such errors, measured by grep); after a reset the cached external-memory handles are stale, every later CUDA call fails, and the process has to be restarted. The kernel side is unaffected: dma-buf pages are host memory and are freed when the fds close. Fix: set a `degraded` flag in `shim_stats` on the first sticky error so telemetry can say so.

**RT-25, low, read.** `dra_result_fd` is a module-wide value set to the fd number of the last `GB_IOCTL_ALLOC` in whatever process made it (`greenboost.c:1787`) and published through sysfs: it is a meaningless number in any other process. **RT-26, low, read.** If `copy_to_user` fails after the fd is installed, the ioctl returns `-EFAULT` and the caller never learns the fd, which stays open until exit (`greenboost.c:~1790`).

## What changed (source tree) and what is proposed

| File | Change | Status |
|---|---|---|
| `greenboost_cuda_shim.c` | patch 0002: `gb_report_logic` region (saturating add, NVML inflation, profile resolver, physical-free picker), NVML hooks use it, NVML handle kept at init, telemetry uses it, `GREENBOOST_REPORT_PROFILE` at init | applied to source, not built into the installed library |
| `docs/greenboost-audit/patches/0002-...patch` | the diff of the above against the tree with patch 0001 | record |
| `docs/greenboost-audit/patches/0003-...patch` | RT-08, RT-09, RT-10, RT-11, RT-12 | proposal, applies cleanly to the current source and compiles (tested on a scratch copy) |
| `tests/runtime/run.sh`, `test_report_logic.c` | 28 unit checks plus wiring checks plus syntax checks plus the 0003 apply check | new |
| `Kbuild`, `Makefile`, `greenboost.c`, `greenboost_vmm_override.c` | unchanged | kernel and override findings are open |

0003 is not applied because RT-10 and RT-08 change when memory is released and can only be proven on the card, which this audit may not use. A second pass should apply it, run one small job under `greenboost run` with `GREENBOOST_REPORT_PROFILE=auto`, and compare.

## Tests

`tests/runtime/run.sh` (gcc only, loads nothing, no GPU, no root): 28 unit checks of the extracted report logic, 4 wiring checks (three NVML hooks, telemetry, profile at init, no raw inflation left), syntax checks of the shim and the override, a check that patch 0003 still applies and compiles, and an informational listing of the `dlsym` versions each interpreter binds to. Result on 2026-10-10: all passed. The syntax check of the shim shows the same two compiler warnings before and after the change (it was 2 and 2).

Not tested and why: anything that needs the shim loaded (RT-06, RT-07 effect, RT-10, RT-20), anything in the kernel module (RT-13 to RT-16), and the override's behaviour with a real driver. These need a controlled run on the card or a test kernel.

## Owner script 17

`/home/ferran/Dev/investing/ops/owner/17-greenboost-runtime-report.sh`: runs the userspace tests, builds the shim as the owner, backs up the installed library as `libgreenboost_cuda.so.bak-17-<stamp>`, installs it (sudo only for the copy and the install). Options: `--dry-run`, `--check` (read-only, no sudo: is the installed shim the new one), `--rollback` (restores the newest `bak-17-*`). Running processes keep their old copy. It installs patches 0001 and 0002 only. Run the dry run first.

```bash
cd ~/Dev/investing/ops/owner
./17-greenboost-runtime-report.sh --dry-run
./17-greenboost-runtime-report.sh
./17-greenboost-runtime-report.sh --check
```

`--check` on the current installed shim says it lacks `physical_vram_source` and `GREENBOOST_REPORT_PROFILE` (measured, as expected before the install).

## Requests for other owners

1. For the services agent: `gb_telemetry.py` reads `physical_vram_free_mb`; once the new shim is installed it can read `physical_vram_source` and treat `none` as unknown instead of treating every 0 as unknown.
2. For the lead (`gpu.run_job`): keep `GREENBOOST_REPORT_PHYSICAL_VRAM=1`; it now also governs NVML. `GREENBOOST_REPORT_PROFILE=auto` can replace it for generic jobs after the install.
3. For the security audit: driver version against CVE-2026-47601 (note in the vault), and the `GB_IOCTL_*` permission model on `/dev/greenboost` (not read in this audit).
