# Privilege split for the supervisor: design (SP41-12 doc half, QC1), 2026-10-10

Status: design only. No root helper is implemented. Nothing here was run on the card; every number marked "target" is a gate to be measured, not a result. Evidence labels: **measured** (audit, this machine), **read** (code or man page), **inferred** (my reasoning).

## Why split

The audits measured `systemd-analyze security` at 9.6 for `greenboost-supervisor` and `greenboost-a2a`, 9.2 for `ollama` (SEC-12). The supervisor is one 1,420-line Python process (`gb_supervisor.py`) that runs as root for everything: telemetry, idle reclaim, journal parsing, an HTTP client to Ollama, AppArmor repair, module recovery. **Read**: only a few calls need root: `rmmod` and `modprobe` of the nvidia modules and `greenboost.ko` (`gb_supervisor.py` around 380 to 480), `setpci` for MaxReadReq (`gb_pcie_tune.py:127-154`), `apparmor_parser -r` plus `systemctl restart apparmor` (about 645 to 680), and the OS tuner writes (CPU governor and EPP, GPU clocks and power, `vm.*`; `GB_OS_TUNE=1`). Everything else reads world-readable data (NVML, `/proc`, PSI, `/sys/class/greenboost/.../status`) or talks to localhost HTTP. A sandbox strict enough to score well cannot be put on a process that legitimately unloads kernel modules, so the process is cut in two: the large part loses root, the small part keeps it and is locked down.

## Components

| unit | user | what it is | size goal |
|---|---|---|---|
| `greenboost-brain.service` | `greenboost` (system user, no shell) | today's supervisor logic, lease, reactive orchestrator, tuner decisions, A2A/MCP-facing state | unchanged code minus every `subprocess` that needs root |
| `greenboost-root-helper.socket` + `.service` | root | socket-activated, executes a closed list of verbs, nothing else | under 400 lines, no third-party imports, stdlib only |
| `greenboost-boot-guard.service` | root (oneshot) | unchanged role; before the GPU stack; gets the full option set except module and device ones | tested by reboot, not restart |

The brain asks, the helper acts. The helper never decides policy: whether to unload is the brain's call, but the helper refuses a verb whose preconditions (below) are false, so a compromised brain cannot ask for something the state forbids.

## Socket and caller check

- Path `/run/greenboost/root-helper.sock`, `SOCK_STREAM`, created by systemd (`ListenStream=`), `SocketUser=greenboost`, `SocketGroup=greenboost`, `SocketMode=0660`, `DirectoryMode=0750` on `/run/greenboost-helper/`. Separate from the existing `/run/greenboost` (mode 0755, world-readable shim state), so a local user can never even `connect()`.
- On every accepted connection the helper calls `getsockopt(SOL_SOCKET, SO_PEERCRED)` (**read**, unix(7)) and accepts only `uid == getpwnam("greenboost").pw_uid`. The check uses the credentials recorded by the kernel at `connect()`, so the peer cannot forge them. A second check ties the caller to the brain unit: the pid from the same structure is mapped through `/proc/<pid>/cgroup` to the expected `greenboost-brain.service`. The pid can be reused after the peer exits, so the cgroup check is advisory and the uid check is the gate; the helper never acts on a pid from the request body.
- Each connection carries one request and one reply, then closes. Frame: 4-byte length (max 4096) plus one JSON object `{"verb": str, "args": {...}, "id": str}`. Any other framing closes the socket.
- A rate limit (verbs per minute per verb) and a `Watchdog` (`WatchdogSec=`) keep a looping brain from hammering `rmmod`.

## Verbs

All arguments are validated against a fixed schema. No argument is ever a path, a shell string or an executable name. The helper runs `argv` lists it builds itself, with `shell=False`, an absolute path to each binary and a minimal environment.

| verb | args | action | refuses when | capability needed (inferred, to confirm with `capsh` on the owner machine) |
|---|---|---|---|---|
| `module-load` | `name` in {`greenboost`, `nvidia`, `nvidia_uvm`, `nvidia_modeset`, `nvidia_drm`} | `modprobe -- name` | name not in the enum | `CAP_SYS_MODULE` |
| `module-unload` | `names`: ordered subset of the nvidia list | `rmmod` without `-f` | any process has `/dev/nvidia*` open (helper checks itself), or unload order wrong | `CAP_SYS_MODULE` |
| `pcie-maxreadreq` | `bdf` matching `^[0-9a-f]{4}:[0-9a-f]{2}:[0-9a-f]{2}\.[0-7]$` and equal to the NVIDIA device found in sysfs, `value` in {128,256,512,1024,2048,4096} | read, write, read back `CAP_EXP+8.w` through `setpci` | bdf is not a GPU, value not in enum | `CAP_SYS_RAWIO`; maybe `CAP_SYS_ADMIN` on this kernel (unconfirmed) |
| `gpu-clocks` | `min_mhz`, `max_mhz` ints inside the card's NVML-reported range | NVML or `nvidia-smi -lgc` | outside range | none by capability (device node permission), needs the nvidia device nodes |
| `gpu-power` | `watts` int within NVML min and max constraint | NVML | outside constraint | same as above |
| `cpu-governor` | `governor` in {`powersave`,`performance`,`schedutil`}, `epp` in the kernel's offered list | write sysfs `cpufreq` files | not offered by the kernel | none (DAC: root), needs `ReadWritePaths=/sys/devices/system/cpu` |
| `vm-sysctl` | `key` in a short allow-list (`vm.swappiness`, `vm.dirty_ratio`, `vm.dirty_background_ratio`, `vm.vfs_cache_pressure`, `vm.min_free_kbytes`), `value` int in a per-key range | write `/proc/sys/vm/<key>` | key or range wrong | none (DAC), `ReadWritePaths=/proc/sys/vm` |
| `drop-caches` | `level` in {1,2,3} | write `/proc/sys/vm/drop_caches` | called more than once in 60 s | none (DAC) |
| `apparmor-reload` | none | `apparmor_parser -r` of the one fixed profile, then restart of `apparmor.service` through a D-Bus call limited to that unit | profile file not root-owned | `CAP_MAC_ADMIN` (parser), `CAP_SYS_ADMIN` possibly (to be confirmed) |
| `read-gpu-config` | none | read-only dump the brain cannot read itself (for example `setpci` read of MaxReadReq) | none | `CAP_SYS_RAWIO` |

Not a verb, on purpose: anything that runs a command, anything with a file path, `fuser` plus `SIGTERM` (the aggressive-reclaim path stays in the brain and signals only processes owned by `greenboost` or asks the owner), journal access (the brain gets the `systemd-journal` supplementary group instead), and Ollama control (plain HTTP on localhost, no privilege).

Replies are `{"ok": bool, "code": str, "detail": str}` where `code` is from a closed list (`bad-verb`, `bad-arg`, `peer-denied`, `precondition`, `rate-limited`, `failed`, `ok`). Every request and reply is one line in the dataflux log with the peer uid, verb, validated args and result, so a refused request is visible rather than silent.

## Capability set

The unit sets `CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_RAWIO CAP_MAC_ADMIN` and `AmbientCapabilities=` empty (the helper runs as root and keeps only the bounding set). `CAP_SYS_ADMIN` is deliberately left out: the man page calls it the catch-all (**read**). The open question is whether `setpci` and `apparmor_parser` work without it on this kernel. If one of them needs it, that verb moves into a second, even smaller helper unit (`root-helper-sysadmin`) instead of widening the main one, so the module verbs never share a process with `CAP_SYS_ADMIN`. `CAP_SYS_MODULE` is by itself equal to root for practical purposes (it can load arbitrary code into the kernel), which is why the verb list is an enum of module names and never a path, and why the socket check matters.

## Unit options (helper)

`NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `ProtectKernelTunables=no` (it writes sysctls and sysfs; narrowed by `ReadWritePaths=/proc/sys/vm /sys/devices/system/cpu`), `ProtectKernelModules=no` (it loads modules), `ProtectControlGroups=yes`, `ProtectClock=yes`, `RestrictAddressFamilies=AF_UNIX`, `RestrictNamespaces=yes`, `RestrictRealtime=yes`, `RestrictSUIDSGID=yes`, `LockPersonality=yes`, `MemoryDenyWriteExecute=yes`, `SystemCallArchitectures=native`, `SystemCallFilter=@system-service @module` plus `~@mount @reboot @swap @debug @cpu-emulation @obsolete`, `PrivateNetwork=yes`, `IPAddressDeny=any`, `UMask=0077`, `DevicePolicy=closed` with `DeviceAllow=char-nvidia-frontend rw`, `char-nvidia-uvm rw`, `char-nvidia-caps rw`, `/dev/nvidiactl rw`, `/dev/greenboost rw`. **Read** (NixOS and systemd docs): `DeviceAllow` is resolved at unit start, so device nodes that appear after a module load can be missed. The helper therefore must not use `PrivateDevices=`, and a unit test must start it with the modules unloaded and then load them through the helper itself. The helper is `Type=notify` with `WatchdogSec=30`.

## Unit options (brain, A2A, Ollama)

The brain runs as `greenboost` with `NoNewPrivileges=yes`, `CapabilityBoundingSet=` (empty), `ProtectSystem=strict`, `ProtectHome=read-only`, `PrivateTmp=yes`, `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`, `SystemCallFilter=@system-service`, `~@privileged @resources`, `RestrictNamespaces=yes`, `MemoryDenyWriteExecute=no` (Python extension modules and NVML need it, to be confirmed), `DeviceAllow` as for the helper but read-only where possible, `SupplementaryGroups=systemd-journal`, `ReadWritePaths=/var/lib/greenboost /run/greenboost`, `ProtectKernelTunables=yes`, `ProtectKernelModules=yes`. A2A keeps the conservative set from script 18 and drops to `greenboost` too. Ollama keeps its own user; it needs `DeviceAllow` for the GPU, its model directory and `LD_PRELOAD` of root-owned libraries, so the `LD_PRELOAD` path must be readable and `PrivateDevices` stays off.

## Targets

`systemd-analyze security` exposure, lower is better:

| unit | today (measured) | target at most |
|---|---|---|
| `greenboost-brain` (was supervisor) | 9.6 | 5 |
| `greenboost-a2a` | 9.6 | 5 |
| `ollama` | 9.2 | 5 |
| `greenboost-root-helper` | none yet | 7 |

The score is a checklist of options, not a security proof (**inferred**): an option that breaks CUDA stays off even if it costs points, and the reason is written next to the unit. If a target cannot be met without breaking the GPU, the unit is accepted at its measured score with the blocking option named, not forced lower.

## Test plan

Everything below that touches a module, the card or systemd runs on the owner's machine, not here. The tests that run without privilege are marked (U).

1. (U) Protocol tests: a helper with the verbs replaced by recorders, run on a `socketpair` or a unix socket in a temp directory as an ordinary user. Cases: unknown verb, missing arg, extra arg, wrong type, string with `..`, a path, a NUL, an oversized frame, malformed JSON, a verb value outside its enum or range, two requests on one connection. Each must return the right `code` and call no recorder.
2. (U) Peer check: connect from a child process with a different uid is not possible unprivileged, so the check function takes the credentials structure as input and is tested with fabricated `(pid, uid, gid)` values; one integration test with a real `SO_PEERCRED` on a socketpair confirms the structure is read correctly and equals `os.getuid()`.
3. (U) Argument fuzz: property tests (random strings, unicode, long values) assert the helper never builds an argv that contains an element not derived from the enum tables.
4. (U) Static gate: grep that the helper has no `shell=True`, no `os.system`, no import outside the standard library, no `subprocess` call whose first argument is not a literal absolute path.
5. (U) `systemd-analyze verify` on the unit files, and `systemd-analyze security --offline` against the unit files with a fake root, to see the score before any install.
6. Owner machine, no card load: install the units with the manifest tool (`tools/manifest`), run `systemd-analyze security` on each and compare with the table; `capsh --print` inside the helper's namespace (or `getpcaps`) to confirm the effective set equals the bounding set.
7. Owner machine, verbs: each verb works as `greenboost` and fails as another uid (`sudo -u nobody`), fails when preconditions are false (unload with a process holding `/dev/nvidia0`), and logs a dataflux line for success and refusal.
8. Owner machine, GPU smoke: a small `cudaMalloc` test under the Ollama unit still succeeds with the new options; the brain still reads NVML; the helper can unload and reload the nvidia modules end to end with the card idle (G-QC1 c). A failed check blocks the apply, and the manifest `uninstall` returns the units to the old state.
9. Failure tests: kill the helper mid-verb (module unload interrupted) and check the brain reports `failed` rather than assuming; stop the helper and check the brain degrades to observe-only and does not fall back to running `rmmod` itself.
10. Reboot test for the boot-guard and the socket unit (socket activation before the brain starts).

## Rollout and risks

Order: write the helper and tests (U) first, then the units as manifest entries, then the brain change that routes each `subprocess` through a client with the same function signatures, one verb per commit, each behind `GB_ROOT_HELPER=1` so the old root path remains until the gate passes. Remove the old path only after one full reboot cycle.

Risks, stated plainly: (1) the capability list per verb is unconfirmed, especially `setpci` and `apparmor_parser`; (2) the `DeviceAllow` timing trap can make the card disappear for the brain after a module reload; (3) the OS tuner writes many sysfs and `vm.*` values; each must become a verb or be dropped, and any forgotten one fails silently at runtime; (4) a compromised brain can still ask for the allowed verbs, so a bad `module-unload` is a denial of service on the GPU, not a root shell, which is the intended trade; (5) the brain depends on the helper being up, so the helper's own failure mode (watchdog restart, brain falls back to observe-only) must be tested, not assumed.
