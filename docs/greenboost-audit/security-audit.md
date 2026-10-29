# GreenBoost security audit (GA6), 2026-10-10

Scope: the installed GreenBoost on this workstation (services, files, sockets, MCP servers, CLI venv, telemetry) read live and read-only, plus the repository at `/home/ferran/Dev/greenboost_all/greenboost`. Method: read the code, read file modes with `ls`/`stat`/`find`, `ss -ltnp`, `systemctl show`, `systemd-analyze security`, and three harmless HTTP probes against the loopback A2A and Ollama ports (one POST with `confirm:false`, which executes nothing). No sudo, no restart, no model load, nothing deleted, nothing committed. One owner script was written and only its dry run was executed: `/home/ferran/Dev/investing/ops/owner/18-greenboost-security.sh`.

Evidence labels: **measured** (a command I ran), **read** (code or config I read), **inferred** (follows from what I read, not reproduced). Nothing below was exploited.

## 1. The short version

What actually happened: the GreenBoost A2A gateway runs as root, listens on `127.0.0.1:8790` with no token, and its unit has the actuation gate switched on. Its `run_under_greenboost` verb runs any command it is given. So any process running as you, and in principle any web page open in your browser, can ask root to run a command.

What it costs in practice: the trading engine, the browser, any npm or pip package you run and any MCP server all sit one local HTTP request away from root on this box. Today that is a risk, not an incident: nothing in the logs suggests it was used.

What is NOT broken: Ollama (`11434`) refuses foreign `Origin` and foreign `Host` headers (measured 403 on both), so the rebinding attack that hit older Ollama does not work here. `/dev/greenboost` is `0660 root:video`, not world-accessible. Nothing GreenBoost owns listens on a non-loopback address right now. `dataflux.jsonl` holds no prompt text and is `0600`. The kernel-module side is the runtime agent's audit, not covered here. No secrets are committed (pattern scan of tracked files: no hits).

The one action that closes the top item: `/home/ferran/Dev/investing/ops/owner/18-greenboost-security.sh` (dry run first with `--dry-run`, then `--restart`). It is a mitigation; the real fix is code (SEC-01 fix list).

## 2. Threat model (single-user workstation)

Assets: root on the box, the GPU and its memory, your files and keys, the trading engine's data and decisions.

Attackers, in the order that matters here:

1. **A process running as you** (a compromised package, a malicious script, a browser exploit, a prompt-injected agent). It can already read your files but cannot become root without your password. GreenBoost must not hand it root. This is the main boundary this audit tests.
2. **A web page in your browser**, using requests to `127.0.0.1` (cross-site POST, or DNS rebinding). It acts without any local code at all.
3. **A model or a service account**: `ollama` runs network-facing model parsing code as user `ollama`, which is in the `video` group and (through group `ollama`) can write `/run/greenboost`.
4. **LAN neighbours** (feeder `omen`, `192.168.50.0/24`): only if something binds beyond loopback.
5. **Supply chain** of the Python venv and of the code installed under `/usr/local/lib/greenboost`.

Because you are in the `sudo`, `docker`, `lxd`, `greenboost`, `ollama` and `video` groups (measured, `id`), attacker 1 is closer to root than a plain user: group `ollama` alone gives write access to a directory root writes into (SEC-03).

## 3. Step 0 research (8 sources, kept in the research vault)

Fetched with `hyperresearch fetch` from `/home/ferran/Dev/investing`. The vault index holds these notes by id; at the time of writing the markdown files were not present under `research/notes/` (another agent's sync may have moved them), so use `hyperresearch note show <id>` to read them.

| note id | source | claim taken |
|---|---|---|
| `ollama-dns-rebinding-vulnerability-cve202428224-ncc-group` | NCC Group advisory, CVE-2024-28224 | A loopback-only, unauthenticated API without Host validation is reachable from a web page through DNS rebinding; fixed in Ollama by validating Host. We checked our Ollama: 403 on a foreign Host. |
| `private-network-access-introducing-preflights-blog-chrome-for-developers` | Chrome for Developers | Chrome blocks public-to-private requests unless a preflight succeeds; `no-cors` requests were the CSRF gap. Adversarial note: this is Chrome behaviour. The browser on this machine is Waterfox (Firefox based, seen in `ss`), where I did not find an equivalent preflight rule: **inferred, not tested**. |
| `critical-rce-in-...-mcp-inspector-cve-2025-49596-enables-browser-based-exploits` (search the vault for CVE-2025-49596) | Oligo Security | Real precedent: a localhost developer tool with no auth gave browser-to-RCE. Same shape as SEC-01. |
| `readmemd-26` | llama.cpp `tools/rpc/README.md` | RPC backend is "proof-of-concept", "insecure", never run it on an open network (used for SEC-09). |
| `systemdexec` (existing note) | systemd.exec(5) | Sandboxing options (`NoNewPrivileges`, `ProtectSystem`, `RestrictAddressFamilies`, `SystemCallFilter`, ...) used in the fix lists. |
| `tmpfilesd` (existing note) | tmpfiles.d(5) | Ownership and mode of runtime directories should be declared by root and not follow user-controlled paths. |
| `documentation-for-procsysfs-the-linux-kernel-documentation-2` | kernel `fs.protected_symlinks` | The kernel's symlink protection only applies to world-writable **sticky** directories. `/run/greenboost` (mode 0775, no sticky bit) and `~/.cache/greenboost` are not covered, so a root writer following a planted symlink is not stopped by the kernel (SEC-02, SEC-03). |
| `secure-installs-pip-documentation-v2621` | pip docs | Pinning with hashes (`--require-hashes`) is the supported way to make a venv reproducible and tamper-evident (SEC-10). |

Not fetched (timed out): `ld.so(8)`. I rely on general knowledge that the loader ignores `LD_PRELOAD` for set-uid binaries and that the interposer libraries here are root-owned `0755` (measured), so planting a library needs root.

## 4. What listens (measured, `ss -ltnp`, `systemctl`)

| address | what | owner | auth | verdict |
|---|---|---|---|---|
| `127.0.0.1:8790` | GreenBoost A2A gateway (`gb_a2a.py`) | **root** | **none** | SEC-01 |
| `127.0.0.1:11434` | Ollama (user `ollama`) | ollama | none, but Origin and Host checked | acceptable, measured 403 on both |
| `127.0.0.1:11369` / `11435` | gb-synapse proxy | user, only while serving | none (no `/etc/greenboost/synapse_token`) | not listening now; SEC-07 applies when it is |
| `127.0.0.1:5434`, `5555`, `25`, `631`, `445`, `139` | PostgreSQL (trading), adb, mail, CUPS, Samba | not GreenBoost | not audited | out of scope |
| `10.10.10.1:139/445` | Samba on the LAN-facing address | not GreenBoost | not audited | out of scope, worth a look by the lead |
| `0.0.0.0:22` | sshd | not GreenBoost | not audited | out of scope |

The `ss` process column was empty for root sockets, so the owner of `8790` comes from `ps` (pid 5598, `python3 gb_a2a.py serve`, user root) and from the unit having no `User=`.

## 5. Findings

Ratings: who can trigger, what they gain, likelihood. "Local user" means any process running as `ferran`.

| id | severity | trigger | component | one line | fix owner |
|---|---|---|---|---|---|
| SEC-01 | Critical | local user, web page | `gb_a2a.py` + `gb_actuation.py` + unit | Unauthenticated root command execution over loopback HTTP | services (gb_a2a.py), lead (gb_actuation.py), installer (unit) |
| SEC-02 | High | local user | `gb_snapshot.py:170-177` | Root writes and chmods through a user-plantable symlink | lead |
| SEC-03 | High | local user, `ollama` account | `/run/greenboost` (0775 root:ollama) | Root writes into a directory that you and `ollama` control | services (supervisor, orchestrator), lead (gb_control.py), installer |
| SEC-04 | High | local user | `gb_supervisor.py:979-1015`, `gb_synapse.py:5296,5368` | Root kills a pid read from a user-writable JSON file | services, lead |
| SEC-05 | High | local user | `/usr/local/lib/greenboost/{serving,semantics,synapse_engine,third_party}` | Root imports and builds from code owned by you | installer |
| SEC-06 | Medium | local user | boot guard + unit | Root appends to a file path inside your home | installer |
| SEC-07 | Medium | web page | `gb_synapse_api.py` | Proxy has no Origin or Host check and no token by default | lead |
| SEC-08 | Medium | LAN | `gb_remote_blocks.py:197`, `gb_debug_bundle.py:118,142` | `StrictHostKeyChecking=no` on feeder SSH | lead / services |
| SEC-09 | Medium | LAN | `gb_synapse.py:3198` | Feeder `rpc-server` bound to `0.0.0.0`, no auth | lead |
| SEC-10 | Medium | supply chain | `greenboost-cli/pyproject.toml`, `cli-venv` | Unpinned, unhashed venv, no CVE audit tool installed | installer |
| SEC-11 | Low | local user | dataflux files | Rotated archive is `0664`; `cli_tool_call` records paths and search patterns | services (gb_dataflux.py is not in any wave-1 list: lead) |
| SEC-12 | Low | local user | systemd units | `systemd-analyze security` exposure 9.6 / 9.6 / 9.2 (UNSAFE), no sandbox options | installer |
| SEC-13 | Low | caller | `gb_rotator.py:196`, `gb_remote_blocks.py:227` | `shell=True` on a queue-file string; token on a command line | services |
| SEC-14 | Info | local user | A2A rate limiter | Limit keyed on client IP, so all loopback callers share one bucket | services |

### SEC-01 Critical: unauthenticated root command execution through the A2A gateway

**What happened.** `gb_a2a.py` serves JSON-RPC on `127.0.0.1:8790` and dispatches to `gb_actuation.VERBS`. `_authed()` returns True whenever `GB_A2A_TOKEN` is unset (`gb_a2a.py:101-105`), and the unit has no token. The unit also sets `GB_ORCH_ACTUATE=1` (`/etc/systemd/system/greenboost-a2a.service` and `override.conf`), which is the only server-side half of the "double gate". The other half, `confirm=True`, is a field the caller writes itself (`gb_actuation.py:35-42`). The verb `run_under_greenboost` then runs the caller's argv with `subprocess.run(argv, shell=False)` (`gb_actuation.py:282-323`). The service runs as root (measured: `ps` pid 5598 user root, no `User=` in the unit). `shell=False` stops pipes, not the command itself: `["/bin/sh","-c","..."]` is a valid argv.

**Evidence (measured).**
```
curl -X POST -H 'Content-Type: text/plain' -H 'Origin: http://evil.example' \
  -H 'Host: rebind.evil.example:8790' --data '{"jsonrpc":"2.0","id":1,"method":"run_under_greenboost",
  "params":{"command":["/usr/bin/id"],"confirm":false}}' http://127.0.0.1:8790/
-> 200 {"result":{"verb":"run_under_greenboost",... "dry_run":"would run ['/usr/bin/id'] ..."}}
```
This was the dry run (`confirm:false`): it proves the verb is reachable without authentication, with a foreign Origin, a foreign Host and a `text/plain` body. I did not send `confirm:true`. `GET /.well-known/agent.json` and `agent-card.json` also answer without a token and list every verb. `OPTIONS` returns 501, so there is no CORS preflight to stop a browser, and a `text/plain` POST is a "simple request" that needs no preflight.

**Who can trigger.** Any local process as you: one `curl`. A web page: a cross-site `fetch` to `http://127.0.0.1:8790/` with `Content-Type: text/plain` (the server does not check content type) reaches the handler even if the page cannot read the answer, and the answer is not needed to run a command. DNS rebinding also works because Host is not checked (measured above). Whether Waterfox lets a public page send that request to loopback was not tested (**inferred**: Chrome's Private Network Access would block it, Firefox-based browsers had no such rule when I last knew them).

**What they gain.** Root: run any command, `reclaim_run` kills processes, `tier_actuate` writes kernel/sysfs levers, `serve_and_repoint` writes `/etc/greenboost/inference.env` and starts model servers (against the rule that GreenBoost loads no model by itself).

**Likelihood.** Needs one hostile local process or one hostile page. Both are normal threats for a developer machine with npm/pip/MCP tooling. No evidence of use (the `a2a_request` events in `dataflux.jsonl` were not enumerated: not checked).

**Fix (in order of value).**
1. services, `gb_a2a.py`: never run actuation verbs as root. Either run the unit as `User=ferran` (needs only what the verbs need) or split: a root instance serving read-only verbs and a user instance serving actuation.
2. services, `gb_a2a.py`: always require a Bearer token, even on loopback. Store it root-owned `0640 root:greenboost`; that stops web pages and processes outside group `greenboost`, not processes running as you (you are in that group). Say so in the doc.
3. services, `gb_a2a.py`: reject any request whose `Host` is not `127.0.0.1:8790` or `localhost:8790`, reject any `Origin` header, require `Content-Type: application/json`, cap `Content-Length`. This closes the browser path completely.
4. lead, `gb_actuation.py`: remove `run_under_greenboost` and `reclaim_run scope=all` from `VERBS` when `os.geteuid()==0`; the MCP copy (run as you) can stay.
5. installer, unit: default `GB_ORCH_ACTUATE=0` and stop the installer from writing `override.conf` with `=1` (the comment in the unit explains it was turned on to fix a double gate that was "silently" blocking; the right fix is item 1, not an open gate).
6. Mitigation now: owner script 18, step A (drop-in `zz-security.conf` sets `GB_ORCH_ACTUATE=0` and sandbox options; named `zz-` so it sorts after `override.conf`). Cost: A2A verbs become dry runs; the MCP servers and the trading app do not use the A2A port.

### SEC-02 High: root writes a snapshot through a symlink you can plant

`gb_snapshot.write_snapshot()` (repo `gb_snapshot.py:170-177`; the installed older copy has the same lines) runs in the root supervisor with `GB_SNAPSHOT_PATH=/home/ferran/.cache/greenboost/snapshot.json` (`10-snapshot.conf`). It creates `.<name>.tmp.<pid>` in that directory, calls `write_text` (follows symlinks, truncates), `os.chmod(tmp, 0o644)` (follows symlinks) and `os.replace`. The directory is owned by you (measured: `drwxrwxr-x ferran`), the supervisor pid is stable and readable in `ps` (3282483 now), and the temp name is therefore predictable. A symlink at that name makes root truncate and overwrite the target with the snapshot JSON and make it `0644`. Effect: destroy a root-owned file (`/etc/...`) or make a private root file world-readable (`chmod 0644` on a key). Not reproduced (**read, inferred**). The kernel's `protected_symlinks` does not apply (directory is not sticky).

Fix (lead owns `gb_snapshot.py`): write with `os.open(..., O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, 0o644)` and `os.fchmod(fd)`, random temp name, and refuse a path whose parent is not root-owned. Cleaner: root writes into a root-owned directory (script 18 step C does this and leaves a symlink at the old path for readers).

### SEC-03 High: `/run/greenboost` is writable by group `ollama`, and root writes into it

Measured: `drwxrwxr-x root ollama /run/greenboost`, no sticky bit. You are in group `ollama` (`getent group ollama` lists `ferran,root`), and the `ollama` service account is the group's main member. The supervisor sets this mode on every start (`gb_supervisor.py:307-316`, intentional so the shim can write `shim_stats`). Group members can delete or rename any file in the directory, including the root-owned `control`, `orch_state.json`, `recovery_class`, and plant symlinks at names root writes:

- `/run/greenboost/ecc_dbe_flag`: `Path.write_text` as root (`gb_orchestrator.py:1451`).
- `/run/greenboost/.control.tmp`: fixed name, `write_text` then `rename` (`gb_control.py:108-109,214-215`, runs in supervisor and A2A as root).
- `/run/greenboost/os_tune_baseline.json`: `write_text` (`gb_control.py:279-280`).
- `/run/greenboost/orch_state.json` (`gb_orchestrator.py:146`).

Effect: arbitrary file overwrite by root with controlled-format content (`KEY=VALUE` lines in the `control` case: the content is partly attacker-chosen, since `kv` pairs come from tier levers). It also lets a local process or a compromised `ollama` rewrite `control` and so steer the shim (reserve sizes, throttle). This is **read plus measured permissions**; the symlink race itself is inferred.

Fix: services/lead: root must not write into a group-writable directory. Make `/run/greenboost` `0755 root:root`, give the shim a separate subdirectory `/run/greenboost/shim` (`2770 root:ollama`) for the files it writes (`shim_stats*`, `metrics*`, `phase`, `nvtx_events.log`, `pool_cap_warned`), keep supervisor files in the root-only parent. Where root must write in a shared directory, use `O_NOFOLLOW|O_EXCL`. The module/shim side that creates those files belongs to runtime; the directory modes belong to installer (tmpfiles) and `gb_supervisor.py` (services).

### SEC-04 High: root kills a pid named in a file you can write

`/run/greenboost/synapse/` is owned by you (measured, `drwxrwxr-x ferran ferran`), and holds `<model>.json` run states. Root's supervisor calls `gb_synapse.ps()` every tick (`gb_supervisor.py:979-1015`). `ps()` marks a state with a live `llama_pid` and a dead `proxy_pid` as `proxy_error` (`gb_synapse.py:5412-5428`), and the supervisor then calls `gb_synapse.stop(model)`, which does `_kill_process_group(pid)` = `os.killpg(os.getpgid(pid), SIGTERM)` as root for `llama_pid`, `proxy_pid` and `embed_pid` read straight from the JSON (`gb_synapse.py:5296-5314,5403-5405`). A JSON file naming any live pid as `llama_pid` and a dead pid as `proxy_pid` makes root terminate that process group (your session, `sshd`, the database). `_teardown_feeders` also acts on the `feeders` list from the same file. Effect: targeted denial of service as root; the A2A path (SEC-01) can do worse anyway, but this one needs no network at all. **Read, inferred**; the file format is `ServerState` (`gb_synapse.py:2860`).

Fix (services owns the supervisor, lead owns `gb_synapse.py`): before killing, verify the pid's identity: its `/proc/<pid>/cmdline` must be the engine binary and its `starttime` must match one recorded at launch; verify the state file is owned by the expected uid and is not a symlink; never `killpg` a group whose leader is not the recorded process. Better: keep root-supervised state in a root-owned file and let user processes only read it.

### SEC-05 High: root runs and builds code that you own

Measured: `/usr/local/lib/greenboost/{serving,semantics,synapse_engine,third_party/llama.cpp,turboquant,gemlite,auto_round,hqq}` are `ferran:ferran` with group write (3840 paths owned by you, 3621 group-writable; `find ... -user ferran`). Root-run `gb_synapse` does `sys.path.insert(0, ".../serving"); import resolver` (`gb_synapse.py:4904-4905`) on every preset resolution, so anything you (or any process as you) write into `serving/resolver.py` runs as root the next time the A2A gateway or supervisor resolves a preset (and the A2A can be made to do that by anyone, SEC-01). Preset YAML under `serving/presets` also contributes `extra_args` to root-launched engines (`gb_synapse_backends.py:484`), and `third_party/llama.cpp` is the source root builds the engine from (`build_engine`). `semantics/*.yaml` is read by the root supervisor. The rest of `/usr/local/lib/greenboost` is correctly `root:root`; these directories look like a `cp -a` from the repository that kept your uid.

Effect: local user to root with no race. Likelihood is high given how easy it is (write a file) and that the trigger is routine.

Fix (installer owns `greenboost_setup.sh`): install with explicit ownership (`install -o root -g root`, `rsync --chown=root:root --chmod=go-w`, never `cp -a` from a user tree). Mitigation: owner script 18 step B (`chown -R root:root`, `chmod -R go-w`, with a rollback list in `/var/lib/greenboost/sec18-owners.txt`). Cost: you need `sudo` to edit those in place; the repository copy stays yours.

### SEC-06 Medium: root appends to a path inside your home

`greenboost-boot-guard.service` bakes `GREENBOOST_DATAFLUX_LOG=/home/ferran/.local/share/greenboost/dataflux.jsonl`; `greenboost_boot_guard.sh` runs as root at boot and does `mkdir -p "$(dirname "$_log")"` then `printf ... >> "$_log"` (`gb_dataflux_emit`). The directory is yours (`drwxrwxr-x ferran`). A symlink at `dataflux.jsonl` (or a symlinked parent) makes root create or append a JSON line to any path at boot. Content is a fixed JSON template, so the gain is limited to creating files and corrupting root-owned text files (**read, inferred**). Fix (installer): have the guard log to `/var/log/greenboost/` (root-owned) and let the user-side reader merge it; or write as the owner with `runuser -u ferran`.

### SEC-07 Medium: the gb-synapse proxy accepts any browser request

Not listening right now (measured: nothing on `11369`/`11435`/`8765`), so this applies while a model is served. `gb_synapse_api.py` has token support (`_auth_middleware`, `:132`) but no token is configured (`/etc/greenboost/synapse_token` absent), and there is no `Origin` or `Host` check (grep for `Origin|Host|CORS` finds none). Routes include `POST /api/pull`, `/api/generate`, `/api/chat`, `/slots/...` and `ANY /v1/...`. A web page can therefore start inference or a model pull (loading models without the owner asking, which breaks the standing rule), and a rebinding page can read replies and KV slot data. Ollama on `11434` already blocks both (measured), so the proxy is weaker than the thing it replaces. Fix (lead owns `gb_synapse*.py`): same Host/Origin/Content-Type checks as SEC-01 item 3, plus generate a random token at first serve into `0640 root:greenboost` and send it from the CLI and the MCP.

### SEC-08 Medium: SSH to feeders without host key verification

`gb_remote_blocks.py:197` and `gb_debug_bundle.py:118,142` pass `StrictHostKeyChecking=no`; `gb_synapse.py:153` and `gb_cluster.py:335` use the safer `accept-new`. A LAN attacker who answers as `omen` gets a session that receives code (`rsync` of `gb_remote_blocks.py`, then `python ... --serve`) and pickled `torch.save` modules (`gb_remote_blocks.py:27,136`). Fix: `accept-new` (or a pinned `known_hosts` entry) everywhere; unpickle only with `weights_only=True` or send tensors, not modules. Not exploitable today: the feeder is offline (`/etc/greenboost/cluster.conf`: `192.168.50.246:9740 omen ferran`, `online:false` in the card).

### SEC-09 Medium: feeder `rpc-server` bound to all interfaces

`gb_synapse.py:3198` launches `"$RPC" --host 0.0.0.0 --port {rpc_port}` on the feeder over SSH. The llama.cpp README (note `readmemd-26`) says the RPC backend is insecure and must never run on an open network; it gives remote read/write of device memory and graph execution to any peer that can reach the port. Today it is a latent LAN exposure on the feeder (offline), not on this host. Fix: bind to the feeder's cluster address only (or `127.0.0.1` plus the SSH `-L` tunnel that `gb_remote_blocks.py` already uses), and firewall the port to the host's IP.

### SEC-10 Medium: unpinned venv, no vulnerability scan

Measured: `/usr/local/lib/greenboost/cli-venv` (root-owned, Python 3.14) holds ~150 packages, including `torch 2.14.1`, `transformers 5.18.0`, `aiohttp 3.14.3`, `cryptography 50.0.2`, `playwright`/`patchright`, `curl_cffi`, `scrapling`, `mcp 1.30.0`. `greenboost-cli/pyproject.toml` declares only lower bounds (`openai>=1.30.0`, `aiohttp>=3.9`, ...), there is no lock file and no hashes, so each reinstall pulls whatever is newest, and the installed set is far larger than the declared dependencies (the optional extras are installed). `pip-audit` is not installed (`which pip-audit`: not found) so I did **not** check these versions against a vulnerability database: **not checked**. The browser-automation stack in a root-owned venv used by `gb` is a large surface for a tool whose job is GPU memory. The MCP servers use a separate, user-owned venv (`~/.local/share/greenboost-cli/env`) which is acceptable for user-level code.

Fix (installer): generate `requirements.lock` with `uv pip compile --generate-hashes`, install with `--require-hashes`, drop extras the product does not use, and run `pip-audit` (or `uv`'s audit) from `greenboost doctor`. Run the audit once now and record the result.

### SEC-11 Low: telemetry and privacy

`~/.local/share/greenboost/dataflux.jsonl` is `0600` (measured), 57,269 lines, 41.9 MB, kinds: snapshots (49,850), semantic transitions, agent tasks, reclaim, tok/s, serve events, CLI tool calls. Prompts are NOT recorded: I found no `prompt`, `messages` or `content` text field; only `prompt_tokens` counts and `query_hash` (measured over the whole file). What it does hold: 373 lines containing `/home/ferran` paths, and `cli_tool_call` events with `args` (a `Glob`/`Grep` pattern and the path searched, e.g. a source tree under `~/Apps/...`), model names and recipe file paths, error strings. It stays local (nothing sends it anywhere: the cluster sync tool copies it to a feeder only when invoked, not checked further). Issues: the rotated `dataflux.jsonl.1.gz` is `0664` (group-writable, world-readable), and the writer should create all rotated files `0600`; search patterns are content, so `args` should be hashed or dropped for tools that take free text. The `/run/greenboost/synapse/*_proxy.log` files hold no prompt text (grep 0). Fix: `gb_dataflux.py` (not in any wave-1 list, lead): `os.open(..., 0o600)` for rotation and a redaction list for `args`.

### SEC-12 Low: no systemd sandboxing

Measured, `systemd-analyze security`: `greenboost-supervisor` 9.6 UNSAFE, `greenboost-a2a` 9.6 UNSAFE, `ollama` 9.2 UNSAFE. None sets `NoNewPrivileges`, `ProtectSystem`, `ProtectHome`, `PrivateTmp`, `RestrictAddressFamilies` or a syscall filter, `UMask` is default. The supervisor legitimately needs wide access (`modprobe`, `rmmod`, sysfs, `setpci`), so do not copy A2A's options onto it blindly; the A2A gateway and Ollama can take most of them (Ollama needs the GPU devices and its model directory only). Script 18 step A adds a conservative set to the A2A unit. The Ollama unit has `Environment=LD_PRELOAD=/usr/local/lib/libgreenboost_vmm_override.so:...` (root-owned libraries, `0755`: measured), so planting a library needs root; there is no `/etc/ld.so.preload`.

### SEC-13 Low: `shell=True` and a token on a command line

Full grep of the repository for `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load(`, outside `third_party`, `synapse_engine` and tests: `gb_rotator.py:196` (`subprocess.run(job.work, shell=True)` with `job.work` from a JSON queue file, `:228`), `greenboost-cli` (`instruments/handlers.py:432`, `hooks.py:68`, `background.py:103`, which are the agent's own Bash tool and hooks, run as you by design), `gb_pilot.py:515` (constant `stty`), `rag/contextual_rag.py:320` (`pickle.load` of a cache file you own). No `yaml.load` without a safe loader and no `eval` on external input in the services. Every other `subprocess` call in `gb_*.py` uses an argv list; model names pass through `_safe_name` (`gb_synapse.py:2929`) for file names, and the feeder commands quote the model path with `shlex.quote` (`gb_synapse.py:3265`), although `feeder.ip`, `rpc_port` and `master_ip` are interpolated unquoted into the remote shell command (`gb_synapse.py:3198`, `3262`): they come from `/etc/greenboost/cluster.conf` (root-owned), so not attacker-controlled today. `gb_remote_blocks.py:227-229` puts `--token <hex>` on the `ssh` and remote command line, visible in `ps` on both machines for the life of the worker. Fix: services; pass the token through stdin or an environment variable; keep `shell=True` out of the rotator by storing argv lists.

### SEC-14 Info: rate limiter

`gb_a2a.py:52-61` keys the limit on `client_address[0]`, which is always `127.0.0.1` on loopback, so a hostile local process can use up the 30 requests/minute and block legitimate callers, and the limiter does not distinguish callers at all. `rfile.read(n)` trusts `Content-Length` (no cap): a large value makes the thread allocate. Fix: services, with SEC-01 item 3.

## 6. MCP servers: what a caller can make them do

All five servers run as you (measured, `ps`: pids 1753720-1753735, 1752616). They do not run as root, which is why the root-side findings above matter more than these.

| server | tools that act | gate | what an unprivileged caller (the model, or a prompt injection into it) can do |
|---|---|---|---|
| `greenboost-orchestrator` (`gb_mcp.py`) | `tier_actuate`, `reclaim_run`, `run_under_greenboost`, `set_quant_policy`, `a2a_gateway` (restart), `support_bundle` | `confirm=True` and `GB_ORCH_ACTUATE=1` in the server's env | The env var is not set in the MCP server's environment (`GB_ORCH_ACTUATE` reads "unset" unless the client config adds it), so by default these are dry runs. If it is set, `run_under_greenboost` runs any command as you. The `confirm` flag is chosen by the same model that chooses the command, so it is a safety interlock against mistakes, not a security boundary. |
| `greenboost-synapse` | `synapse_serve`, `synapse_stop`, `serve_and_repoint`, `cli_run`, `cli_prompt`, `synapse_pause/resume`, `synapse_recover_cache` | `serve_and_repoint` double gated; serve/stop/pause are not | The model can load and stop models (serving needs an explicit request by design, but a prompt injection is an explicit request). `cli_run` uses an allowlist of read-only subcommands but passes free `args` (file paths for `convert`/`compress`): reads and writes files you can access. `cli_prompt` runs `gb -p` with attacker-chosen text. |
| `greenboost-cluster` | `cluster_dispatch`, `cluster_ensure_feeder_ready` | gated | Gated; the readiness verb runs `rsync`/`ssh` to the feeder. |
| `greenboost-dataflux`, `greenboost` (CLI) | read-only plus RAG indexing and goals | none | Reads telemetry; `rag_index_folder` can ingest any folder you can read into the local index, then return it via `rag_search`. |

None of this is privilege escalation by itself. The exposure is that the same verbs are reachable as root through SEC-01.

## 7. Root services' inputs (checked list)

| input | read by | controlled by | result |
|---|---|---|---|
| `/run/greenboost/control`, `.control.tmp`, `ecc_dbe_flag`, `os_tune_baseline.json`, `orch_state.json` | supervisor, A2A, orchestrator (root) | `ferran` and `ollama` via the group-writable directory | SEC-03 |
| `/run/greenboost/synapse/*.json` | supervisor (root) | `ferran` (owns the directory) | SEC-04 |
| `/run/greenboost/shim_stats`, `metrics*.json`, `phase` | supervisor and `gb_semantics`/`gb_snapshot` (root) | shim processes run as `ferran` or `ollama` | JSON/KV parsed with try/except and `int()`; no shell or path use seen (**read**); worst case wrong numbers steer the tuner. The pid in `metrics.<pid>.json` is checked against `/proc` (`gb_snapshot.py:74`). |
| `~/.cache/greenboost/snapshot.json` (write) | supervisor (root) | `ferran` (directory owner) | SEC-02 |
| `/usr/local/lib/greenboost/{serving,semantics,...}` | supervisor, A2A (root) | `ferran` (owner) | SEC-05 |
| `/var/lib/greenboost/synapse/{kv_measurements.json,shim_probe.json,models}` | root serve path | group `greenboost` (setgid dir, you are a member) | `shim_probe.json` decides whether the shim is preloaded into an engine (`gb_shim_probe`); an edited verdict can switch the preload on or off. Low. **read**. |
| `GREENBOOST_DATAFLUX_LOG` in the boot-guard unit | boot guard (root) | `ferran` (path owner) | SEC-06 |
| `/etc/greenboost/cluster.conf`, `cluster.key` | netd, cluster code | root only (`0644` and `0640 root:greenboost`) | fine; the PSK is readable by you through group `greenboost` |
| `/etc/greenboost/synapse` (dir owned by `ferran`, inside root's `/etc/greenboost`) | `hf_token` reader | `ferran` | intended: it holds your Hugging Face token. It is empty now; nothing from it reaches a root action. |
| environment | systemd gives the services a fixed environment | root only | no user-controlled env var reaches a root service (units are root-owned, no `EnvironmentFile` under a user path). Confirmed by `systemctl show` for the supervisor. |

## 8. Files and modes (measured)

| path | mode | verdict |
|---|---|---|
| `/dev/greenboost` | `crw-rw---- root video` | OK; anything in group `video` (you, `ollama`) can open it, so ioctl input validation (runtime agent) is the control that matters |
| `/run/greenboost` | `drwxrwxr-x root ollama` | SEC-03 |
| `/run/greenboost/capabilities.json`, `metrics.json`, `shim_stats`, `dcgm_health.json` | owned by `ferran`, `0644`/`0664` | written by processes as you; readable, fine; `metrics.json` and `metrics.3483455.json` are hard links (`link count 2`) |
| `/etc/greenboost/cluster.key` | `0640 root:greenboost` | OK for a LAN PSK, but any process as you can read it |
| `/etc/greenboost/synapse` | `ferran` | intended (token store) |
| `/usr/local/lib/libgreenboost_*.so`, `/usr/local/sbin/greenboost_boot_guard.sh`, `/usr/local/bin/gb*` | `0755 root:root` | OK; several old `.so.bak-*` copies are kept next to the live libraries (executable, root-owned): harmless but delete in a cleanup |
| `/var/lib/greenboost/swapfile`, `t3_store` | `0600 root` | OK (the swap file holds memory contents) |
| `~/.cache/greenboost` | `ferran`, holds a root-owned file | SEC-02 |
| `~/.config/greenboost` | empty, `ferran` | OK |
| `~/.local/share/greenboost/dataflux.jsonl` | `0600` | OK; archives `0664` SEC-11 |
| `/usr/local/lib/greenboost/cli-venv` | `root:root`, no world-writable files found | OK |
| `/usr/local/lib/greenboost/{serving,semantics,synapse_engine,third_party/*}` | `ferran`, group write | SEC-05 |

## 9. Secrets

No keys or tokens in tracked files (regex scan for HF, OpenAI-style, GitHub, AWS and private-key patterns: no hits). The Hugging Face token lives in `/etc/greenboost/synapse/hf_token` (documented as `0600`; the directory is empty now). The cluster PSK is in `/etc/greenboost/cluster.key`. The synapse proxy token path is root-only by design but unused. Remaining gaps: the A2A token has no file source (environment only; SEC-01 item 2), the remote-block token is on a command line (SEC-13).

## 10. What I did not check

- Whether a Waterfox page can actually reach `127.0.0.1:8790` with a cross-site POST (browser behaviour, not tested; I did not run a hostile page).
- Whether `dataflux.jsonl` records past `a2a_request` events from outside callers (not enumerated).
- Known CVEs for the pinned versions in the venv (`pip-audit` absent, no network audit run).
- The kernel module's ioctl validation, `greenboost_netd.c` PSK handling (not running), the LD_PRELOAD shim's own input handling: runtime agent's scope.
- Samba, sshd, PostgreSQL, CUPS and the other listeners.
- That the symlink attacks in SEC-02, SEC-03, SEC-04 and SEC-06 work end to end: they are code reads plus measured permissions, not exploited.
- `greenboost_setup.sh` internals (installer agent).

## 11. Requests to the owners (file, what, why)

| to | file | change | finding |
|---|---|---|---|
| services | `gb_a2a.py` | token always; Host/Origin/Content-Type checks; body size cap; per-process identity for rate limiting (`SO_PEERCRED` not available on TCP: move to a Unix socket with `0660 root:greenboost` and drop TCP) | SEC-01, SEC-14 |
| services | `gb_supervisor.py` | verify pid identity before any kill from state; do not chmod `/run/greenboost` to 0775; move shim files to a subdirectory | SEC-03, SEC-04 |
| services | `gb_orchestrator.py` | `O_NOFOLLOW|O_EXCL` for `ecc_dbe_flag` and `orch_state.json` | SEC-03 |
| lead | `gb_actuation.py` | drop `run_under_greenboost` and `reclaim_run scope=all` for euid 0 | SEC-01 |
| lead | `gb_snapshot.py`, `gb_control.py`, `gb_dataflux.py` | no symlink following as root; `0600` rotation; redact `args` | SEC-02, SEC-03, SEC-11 |
| lead | `gb_synapse.py`, `gb_synapse_api.py`, `gb_remote_blocks.py`, `gb_debug_bundle.py` | state file identity checks; Host/Origin checks and auto token; `accept-new`; rpc-server bind; token off the command line | SEC-04, SEC-07, SEC-08, SEC-09, SEC-13 |
| installer | `greenboost_setup.sh` | install with root ownership (`install -o root`), A2A unit with `GB_ORCH_ACTUATE=0` and sandbox options, `/run/greenboost` tmpfiles with `0755` and a shim subdirectory, boot-guard log path, hashed lockfile and `pip-audit` | SEC-01, SEC-03, SEC-05, SEC-06, SEC-10, SEC-12 |
| runtime | `greenboost.c` ioctls | confirm that every ioctl validates arguments, since group `video` (and `ollama`) can open `/dev/greenboost` | not in this audit |

## 12. Owner script

`/home/ferran/Dev/investing/ops/owner/18-greenboost-security.sh` (not run; its `--dry-run` and `--check` were run, they need no sudo). Steps: A (A2A drop-in `zz-security.conf`: `GB_ORCH_ACTUATE=0` and sandbox options), B (`chown -R root:root` and `go-w` on the eight directories of SEC-05, old owners saved for rollback), C (snapshot written by root in `/var/lib/greenboost/pub`, symlink at the old path, applied at the supervisor's next start). `--restart` restarts only the A2A gateway. `--rollback` undoes all three. It does not touch `/run/greenboost` permissions (the supervisor resets them at each start, so the fix is in code: SEC-03), the boot guard (SEC-06), the venv (SEC-10) or the proxy (SEC-07). Check: `./18-greenboost-security.sh --check`.
