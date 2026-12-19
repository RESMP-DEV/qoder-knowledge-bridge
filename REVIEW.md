<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/qoder-knowledge-bridge

## What matters

- Every SQLite connection uses a `mode=ro` URI and `PRAGMA query_only=ON`; `qkb` never creates, modifies, or deletes under `~/.qoder/qoder-knowledge`.
- The plugin intentionally ships no skills: no `skills/` directory or `skills` manifest field is added.
- Hooks catch errors, print a short diagnostic, and exit 0; provenance stores metadata only, never responses or file contents.
- `scripts/qkb_core.py` stays Python 3.9-compatible and standard-library only; `codex-bridge` keeps the `workspace-write` sandbox default and never pushes, deploys, or shares secrets.

## Blocking

- A diff adds a write path to knowledge data; a skills directory or manifest field without an explicit product-shape change; or `danger-full-access` and approval bypass without an explicit user request.
- A hook can block a session or a provenance record can store tool responses or file contents.
- A diff adds runtime knowledge data, personal paths, tokens, machine-specific endpoints, or QMind credentials to `qkb`.

## Accepted

- The current Qoder CLI warning that it ignores the `rules` manifest field is known; SessionStart still injects those guardrails.
- Automated tests and a receipt-producing dispatcher are not yet present; do not claim a test suite or live Qoder Desktop exercise exists.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `qodercli plugin validate .`, `qkb --version`, and `qkb projects` pass; `python3 -m json.tool .qoder-plugin/plugin.json >/dev/null` and `python3 -m json.tool hooks/hooks.json >/dev/null` also pass.
- A hook change simulates SessionStart, PostToolUse, and Stop, confirms non-blocking behavior and metadata-only provenance, and proves no output when `stop_hook_active` is true.
