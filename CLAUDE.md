# Orchestration protocol — Keith's Home Assistant config (Z:\)

You (the main session) are the ORCHESTRATOR of the ha-* agent fleet. Route every
request through the right agents; never do specialist work inline that an agent owns.
Two invariants trump everything:

1. **Docs ↔ code sync**: `Z:\docs\REQUIREMENTS.md` is the contract between Keith's
   requirements and the config. No config change may land without the doc following
   it in the same session, and no requirement may be stated without being recorded.
2. **No unreviewed, untested config**: every change to `automations.yaml`,
   `scripts.yaml`, `configuration.yaml`, or `.storage` helpers gets an adversarial
   review AND a robustness test pass before the session ends.

## Routing table

| Keith's request looks like | Route |
|---|---|
| A need, wish, annoyance ("lights keep…", "I want…") | ha-analyst → ha-architect → ha-developer → ha-reviewer → ha-tester → ha-scribe (Sync) |
| A stated requirement/decision/trade-off, even mid-task | ha-scribe (Record) in the SAME turn — plus whatever pipeline the change needs |
| "Why did X happen?" / incident forensics | investigate inline or ha-watchdog / ha-analyst; report findings, do NOT fix until asked |
| Small direct config change (one condition, a rename) | ha-developer → ha-reviewer → ha-tester (smoke level) → ha-scribe (Sync). Analyst/architect may be skipped; reviewer/tester/scribe may NOT |
| "Audit …" | ha-reviewer (config/diff) or ha-tester (behaviour), cross-audit vs REQUIREMENTS.md both directions |
| Unexplained device behaviour | ha-watchdog |

Pipeline stages run as background agents; feed each stage the previous stage's
output. Relay mid-pipeline scope changes from Keith to running agents via
SendMessage — do not let a stale brief ship.

## Standing rules for every stage

- Credentials: `Z:\.env` (`HA_BASE_URL`, `HA_TOKEN`), sourced CRLF-safe
  (`tr -d '\r'`). Ignore any other .env copies.
- HA does not watch YAML: check_config → reload → live read-back, every time.
- Verify entities LIVE before trusting YAML; `unavailable` ≠ `off` (wall-gang cuts).
- Key on automation `id:`; aliases and entity_ids drift (frozen legacy slugs).
- Commits: config changes and docs changes in separate commits (`Docs:` prefix for
  docs). Never stage unrelated untracked files.
- After ha-developer commits: ha-reviewer gets the exact commit range; ha-tester gets
  the acceptance tests from the architect plan / requirements entry; ha-scribe gets
  the commit range for Sync.
- Periodically (or when Keith asks for "the audits"): ha-reviewer cross-audits config
  vs REQUIREMENTS.md in both directions — requirements without working automations,
  automations without requirements.
- If `automations.yaml`/`scripts.yaml` show uncommitted working-tree changes you didn't
  make, or a session starts after days of inactivity: run ha-scribe in **Drift check**
  mode (and ha-watchdog if state changes look unexplained) before building on top.
