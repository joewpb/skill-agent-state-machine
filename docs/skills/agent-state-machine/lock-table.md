# Lock Table — What Statuses Block Re-Runs

The ledger is a SQLite table keyed on `payload_hash` (SHA256 of the sorted-artifact JSON).
Each run records its lifecycle: IN_PROGRESS → (PUBLISHED | HALTED | PARTIAL_PUBLISH).

## Schema

```sql
CREATE TABLE IF NOT EXISTS publishes (
    payload_hash TEXT PRIMARY KEY,
    status TEXT NOT NULL,
    hermes_run_id TEXT NOT NULL,
    repo_url TEXT,
    commit_sha TEXT,
    pages_url TEXT,
    pages_state TEXT,
    orphaned_repo TEXT,
    error_phase INTEGER,
    error_reason TEXT,
    error_detail TEXT,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

## Lock Decision Table

| Status | Locked? | Re-Run Behavior |
|--------|---------|-----------------|
| `PUBLISHED` | ✅ LOCKED | Short-circuit: emit prior result JSON, exit 0 |
| `PUBLISHED_PAGES_PENDING` | ✅ LOCKED | Short-circuit (commit IS live, Pages building) |
| `PARTIAL_PUBLISH` | ✅ LOCKED | Short-circuit — repo/side-effect exists, needs manual cleanup |
| `IN_PROGRESS` | ❌ Retryable | Overwritten by new IN_PROGRESS row on re-run |
| `HALTED` | ❌ Retryable | Overwritten by new IN_PROGRESS row on re-run |

## Implementation Rule

In the dedup check function (inside the phase that validates), check ONLY for terminal statuses:

```python
LOCK_STATUSES = ("PUBLISHED", "PUBLISHED_PAGES_PENDING", "PARTIAL_PUBLISH")

existing = ledger.get(payload_hash)
if existing and existing.status in LOCK_STATUSES:
    return fail("ALREADY_PUBLISHED", ...)
# IN_PROGRESS and HALTED fall through — retryable
```

Do NOT check `if existing:` indiscriminately — that catches IN_PROGRESS rows the startup code just wrote.

## Status Lifecycle

```
IN_PROGRESS ──► PUBLISHED (Phase 4 commit confirms)
    │                    │
    │                    └──► PUBLISHED_PAGES_PENDING (Phase 5 building)
    │                    └──► PUBLISHED (Phase 5 built)
    │
    └──► HALTED (Phases 1-3 fail, or existing-repo Phase 4 push fails)
    └──► PARTIAL_PUBLISH (new repo created but push failed; or Phase 4 OK but Phase 5 failed)
```

## Concurrency

Use `flock()` on the ledger file to prevent two simultaneous runs from writing conflicting states:

```python
import fcntl
lock_path = db_path.with_suffix(".lock")
with open(lock_path, "w") as fd:
    fcntl.flock(fd.fileno(), fcntl.LOCK_EX)
    # ledger operations
```

The lock must be held for the entire read-upsert cycle to be atomic.
