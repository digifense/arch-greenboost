# GreenBoost audit for the trading project: plan (created 2026-10-11 by the lead)

Source prompt: `/home/ferran/Dev/prompts/greenboost-audit-for-trading.md` (subplans GA1 to GA12). Tracking in the trading repository: `/home/ferran/Dev/investing/docs/room-architecture/PLAN.md` section SP40. Rules for parallel agents: `/home/ferran/Dev/investing/docs/room-architecture/agent-rules.md` plus the GreenBoost additions below.

## File ownership (wave 1, parallel; nobody edits a file another agent owns)

| agent | subplan | owns (only these) | owner scripts numbered |
|---|---|---|---|
| installer | GA5 | greenboost_setup.sh, greenboost_setup_arch.sh, configure_boot_machine.sh, any install-*.sh helper, docs/greenboost-audit/installer-audit.md, tests/installer/ (new) | 15 and 16 |
| runtime | GA2 | greenboost.c, greenboost_cuda_shim.c, greenboost_vmm_override.c, Kbuild, Makefile, docs/greenboost-audit/runtime-audit.md, tests/runtime/ (new, userspace only) | 17 |
| security | GA6 | docs/greenboost-audit/security-audit.md only (read-only audit; fixes are requests to the owners of the files) | 18 |
| services | GA3 | gb_supervisor.py, gb_orchestrator.py, gb_telemetry.py, gb_a2a.py, their tests, docs/greenboost-audit/services-audit.md | 19 |

Not owned by wave 1 (lead only): this PLAN.md, REPORT.md, CHANGELOG.md, gb_lease.py, gb_snapshot.py, gb_synapse*.py (done earlier), greenboost-cli/, the owner README.

## Additions to the shared rules for this repository
- No root, ever: no sudo, no module load, no edits under /etc or /usr/local, no service restarts, no Ollama restart; every privileged change is an owner script in `/home/ferran/Dev/investing/ops/owner/NN-name.sh` with `--dry-run`, `--rollback` and a check command, using only the number range assigned above.
- Read the repository's CLAUDE.md and AGENTS.md first. Run only the tests of the files you touch plus their direct neighbours.
- Every finding: id (prefix by agent: INS, RT, SEC, SVC), severity, component, evidence (file:line, command output or measurement, labelled measured, read or inferred), effect, fix, status.
- Every subplan opens with internet research (primary sources, adversarial search, notes copied into `/home/ferran/Dev/investing/research/notes/`) before any change.
