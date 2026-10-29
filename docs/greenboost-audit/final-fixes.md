# Final fixes (A2A authorization, driver_reset kind, secrets scan)

## A2A gateway: actuation needs a Bearer token checked against a token file

What changed: `gb_a2a.py` runs each verb call inside `gb_actuation.actuation_auth(<token>)`, where the token is the one in the request header `Authorization: Bearer <token>`. The token is compared in constant time with the owner's token file. Without a valid token a verb with `confirm: true` stays a dry run, and the reply carries an `auth` field saying why. `confirm` alone authorizes nothing, as before. Browser-origin, foreign-Host, non-JSON and oversized-body refusals are unchanged, and the token is never logged.

What it costs you: until the token file exists, the A2A gateway can only dry-run. Nothing else is affected: reads, the AgentCard and dry runs work as before.

Create the token file once (path from `GB_A2A_TOKEN_FILE`, default `/etc/greenboost/a2a.token`; it must be a regular file, mode 0600, owned by root or the service user):

    sudo sh -c 'umask 077; head -c 32 /dev/urandom | base64 | tr -d "\n=" > /etc/greenboost/a2a.token; chown root:root /etc/greenboost/a2a.token'

Then a caller sends `Authorization: Bearer $(sudo cat /etc/greenboost/a2a.token)`, and the server also needs `GB_ORCH_ACTUATE=1`. A token shorter than 16 characters, a symlink or a looser mode is refused by `gb_actuation`.

Tests: `tests/test_gb_a2a_auth.py` (valid token executes through a fake runner; missing, wrong, non-Bearer, empty token, confirm alone, token without confirm and an unsafe file mode are dry runs). `tests/test_gb_mcp.py::test_a2a_gateway_restart_executes_when_double_gated` now runs inside `actuation_auth` with a token file in `tmp_path`.

Open item for main: `tests/test_gb_services_audit.py::test_a2a_refuses_actuation_without_a_token` expects the old JSON-RPC error `-32001` for `confirm: true` without a token. It now gets a normal result whose gate is a dry run with an `auth` note. Update it (not owned here).

## driver_reset registered

`gb_dataflux_kinds.py` now registers `driver_reset` (group `health`, fields `xid_codes`, `modules`, `sync_scope="host"`), emitted by `gb_supervisor` after an NVIDIA module reload. Test: `tests/test_gb_dataflux_kinds.py::test_driver_reset_is_registered`. `checks/run_checks.py`: the blocking dataflux-coverage item is gone. A new advisory remains: `driver_reset` is not mentioned in `DOCUMENTATION.md` (not owned here, add a row to its dataflux table).

## Secrets scan: three blocking hits, all false positives

- `Makefile:353`: a hard-coded fallback interpreter path in the `GB_PYTHON` search list.
- `greenboost-cli/tests/test_safe_fetch.py:41-42`: fixture addresses that the SSRF guard must refuse.

All three are listed in `checks/allowlists/secrets_reviewed.txt` (path:line). If the Makefile gains lines above 353, the entry must move with it.
