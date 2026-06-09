# agent-state-machine

Pattern for building strict-phase state machine agents that interact with external services with idempotency, clean halt vs partial publish distinction, and structured exit codes. Use when building autonomous publishing agents, deployment agents, or any agent that must make irreversible external side-effects safely.

---

## Narrative

# Agent State Machine Pattern

Pattern for building agents that follow a strict **phase machine** with external side-effects. Each phase has a gate: pass → proceed, fail → halt. The agent distinguishes between "nothing happened" (clean halt) and "something was created but the rest failed" (partial publish).

## Triggers

Use this skill when:

- Building an autonomous agent that deploys/publishes artifacts to external services (GitHub, S3, npm, PyPI, etc.)
- The agent needs **idempotency** — re-running the same input must not create duplicates
- The agent has **irreversible side-effects** (repo creation, git push, database writes, API calls)
- The caller (e.g., Hermes) needs **structured output** with distinct exit codes to branch on
- You need to distinguish "clean failure" (nothing touched) from "partial failure" (some side-effects exist)

## Core Pattern: Five-Phase State Machine

```
                  ┌──────────┐
                  │  Payload  │
                  └────┬─────┘
                       │ compute payload_hash
                       ▼
                 ┌──────────┐
          ┌──────│  Ledger  │◄──── check dedup FIRST
          │      │  Check   │      before any work
          │      └──────────┘
          │ ALREADY_PUBLISHED → short-circuit
          ▼
    ╔══════════════════════════════════════════╗
    ║           PHASE 1: VALIDATE              ║
    ║  ┌────────────────────────────────────┐  ║
    ║  │ Identity gate                      │  ║
    ║  │ Config validation                  │  ║
    ║  │ Payload schema validation          │  ║
    ║  │ Source path containment            │  ║
    ║  │ Credential probe                   │  ║
    ║  │ Policy check (repo naming, etc.)   │  ║
    ║  └────────────────────────────────────┘  ║
    ╚══════╤═══════════════════════════════╝
           │ FAIL → HALTED, exit 1 (clean — nothing touched)
           ▼
    ╔══════════════════════════════════════════╗
    ║           PHASE 2: ROUTE                 ║
    ║  ┌────────────────────────────────────┐  ║
    ║  │ Resolve target (new or existing)   │  ║
    ║  │ Verify remote exists (existing)    │  ║
    ║  │ Check branch protection            │  ║
    ║  │ Check path occupancy               │  ║
    ║  └────────────────────────────────────┘  ║
    ╚══════╤═══════════════════════════════╝
           │ FAIL → HALTED, exit 1 (clean — nothing touched)
           ▼
    ╔══════════════════════════════════════════╗
    ║        PHASE 3: GENERATE                 ║
    ║  ┌────────────────────────────────────┐  ║
    ║  │ Render templates                   │  ║
    ║  │ Write to staging directory         │  ║
    ║  │ (NO external side-effects)         │  ║
    ║  └────────────────────────────────────┘  ║
    ╚══════╤═══════════════════════════════╝
           │ FAIL → HALTED, exit 1 (clean — no side-effects)
           ▼
    ╔══════════════════════════════════════════╗
    ║         PHASE 4: COMMIT & PUSH           ║
    ║  ┌────────────────────────────────────┐  ║
    ║  │ Create repo (if new) — SIDE EFFECT │  ║
    ║  │ git init / add / commit / push     │  ║
    ║  │ Record commit SHA                  │  ║
    ║  │ Flip ledger to PUBLISHED_PAGES_PENDING │║
    ║  └────────────────────────────────────┘  ║
    ╚══════╤═══════════════════════════════╝
           │ FAIL:
           │   New repo created (orphaned) → PARTIAL_PUBLISH, exit 1
           │   Existing repo, nothing created → HALTED, exit 1
           ▼
    ╔══════════════════════════════════════════╗
    ║         PHASE 5: VERIFY / DEPLOY         ║
    ║  ┌────────────────────────────────────┐  ║
    ║  │ Enable Pages / CD / etc.           │  ║
    ║  │ Poll for build completion          │  ║
    ║  │ Verify endpoint responds           │  ║
    ║  └────────────────────────────────────┘  ║
    ╚══════╤═══════════════════════════════╝
           │ FAIL → PUBLISHED_PAGES_PENDING, exit 2 (commit IS live, resumable)
           │ PASS + built → PUBLISHED, exit 0
           │ PASS + building (poll timeout) → PUBLISHED_PAGES_PENDING, exit 2
           ▼
        SUCCESS: JSON output, exit 0 / exit 2
```

## Idempotency: Ledger-First Pattern

The ledger is the source of truth for what's been published. It MUST be checked BEFORE any phase work:

```python
payload_hash = compute_payload_hash(payload)

# Step 1: Dedup check (before ANY work)
existing = ledger.get(payload_hash)
if existing and existing.status in LOCK_STATUSES:
    emit_prior_result(existing)
    sys.exit(0)

# Step 2: Mark IN_PROGRESS (prevents concurrent runs)
entry = LedgerEntry(payload_hash=payload_hash, status="IN_PROGRESS", ...)
with ledger.locked():
    ledger.upsert(entry)

# ... phases run ...

# Step 3: Flip to PUBLISHED only after commit confirms
with ledger.locked():
    entry.status = "PUBLISHED"
    entry.commit_sha = phase4.commit_sha
    ledger.upsert(entry)
```

### Lock Table — Which Statuses Block Re-Runs

| Status | Locked? | Re-run Behavior |
|:---|:---|:---|
| `PUBLISHED` | ✅ LOCKED | Short-circuit: emit prior result JSON, exit 0 |
| `PUBLISHED_PAGES_PENDING` | ❌ Resumable (from Phase 5) | Commit live, Pages not verified — re-run skips Phases 1-4, resumes Phase 5 |
| `PARTIAL_PUBLISH` | ✅ LOCKED | Orphaned repo exists — needs manual cleanup, then delete ledger entry |
| `IN_PROGRESS` | ❌ Retryable | Stale or concurrent run — overwrite on re-run |
| `HALTED` | ❌ Retryable | Clean failure, nothing landed — full re-run allowed |

## Exit Code Contract

| Exit Code | Meaning | JSON Status |
|:---|:---|:---|
| `0` | Published cleanly, Pages verified | `PUBLISHED` |
| `1` | Halted clean — nothing pushed to external service | `HALTED` / `PARTIAL_PUBLISH` |
| `2` | Commit IS live on GitHub, Pages not yet verified | `PUBLISHED_PAGES_PENDING` |

The caller (Hermes, CI, etc.) branches on these codes. Exit 2 means "commit exists, manual cleanup or retry needed for downstream."

## JSON Output Contract

Exactly one JSON object to stdout. All logs to stderr. Never mix.

**Success:**
```json
{
  "status": "PUBLISHED",
  "agent": "my-agent",
  "kind": "project",
  "repo_url": "https://github.com/owner/repo",
  "repo_created": true,
  "commit_sha": "abc123...",
  "pages_url": "https://owner.github.io/repo/",
  "pages_state": "built",
  "provenance": {
    "hermes_run_id": "...",
    "payload_hash": "...",
    "published_at": "2026-06-08T13:00:00Z"
  }
}
```

**Clean halt (nothing touched):**
```json
{
  "status": "HALTED",
  "agent": "my-agent",
  "phase": 2,
  "reason": "SOURCE_PATH_OUT_OF_BOUNDS",
  "detail": "...",
  "no_partial_publish": true
}
```

**Partial publish (commit live, downstream failed):**
```json
{
  "status": "PARTIAL_PUBLISH",
  "agent": "my-agent",
  "phase": 5,
  "reason": "PAGES_DEPLOY_FAILED",
  "detail": "...",
  "repo_url": "https://github.com/owner/repo",
  "commit_sha": "abc123...",
  "pages_url": "",
  "pages_state": "error",
  "orphaned_repo": "",
    "manual_action": "commit is live on GitHub; Pages deploy needs manual review"
}
```

## Git Push Failure Modes

The push phase has TWO distinct failure modes that MUST be handled differently:

### Existing Repo — Push Fails
**No side-effect on GitHub.** Nothing was created, nothing was pushed. The agent should write `HALTED` to the ledger (retryable). Exit 1.

```python
if not phase4.success:
    if not phase4.repo_created:
        # Existing repo — nothing landed
        halt(phase=4, reason="PUSH_FAILED", detail=err, exit_code=1)
    else:
        # New repo was created but push failed — side-effect exists
        halt(phase=4, reason="PUSH_FAILED", detail=err,
             partial_repo_url=repo_url, orphaned_repo=repo_name, exit_code=2)
```

### New Repo — Repo Created But Push Fails
**Side-effect exists.** The repo was created on GitHub. Write `PARTIAL_PUBLISH` to ledger (locked). Report orphaned_repo name for cleanup. Exit 2.

## Identity Gate

Every phase machine agent should start with a **config identity gate**:

```python
assert os.getenv("MYA_AGENT_ID") == "my-agent", "WRONG_AGENT_SCOPE"
```

This prevents one agent from accidentally acting on another's config/credentials. All config is namespaced (`MYA_*`).

## Key Distinctions

### Look-Ahead vs Gates
- **Wrong**: Check repo availability inside Phase 1 before Phase 2 is supposed to run
- **Right**: Phase 1 validates input, Phase 2 checks routing. Clear boundaries.

### Side-Effect Tracking
- Phases 1-3 are **read-only** (no external side-effects) → any failure = clean HALTED
- Phase 4+ are **write** phases (side-effects exist) → failure may = PARTIAL_PUBLISH
- After Phase 4 confirms the commit, flip ledger to PUBLISHED immediately (don't wait for Phase 5)

### Idempotent ledger operations
- `IN_PROGRESS` is written early (before Phase 1) to prevent concurrent runs
- `PUBLISHED` is written immediately after Phase 4 confirms the commit SHA
- Phase 5 failure does NOT un-PUBLISH the entry — the commit IS live

## Pitfalls

- **Don't check the ledger for ANY existing entry inside a phase.** The IN_PROGRESS row written at startup will be found by an undiscriminating ledger check, causing a false ALREADY_PUBLISHED. Only check for terminal statuses (PUBLISHED, PARTIAL_PUBLISH, PUBLISHED_PAGES_PENDING).
- **Don't pass a constructed string as partial_repo_url for existing repos.** The repo_url for existing repos is just a string — not a side-effect. Route to clean HALTED, not PARTIAL_PUBLISH.
- **Don't write the ledger row in halt() if you already wrote it before calling halt().** The halt() function that takes partial_repo_url overwrites the status. For existing-repo failures, the correct status was already written before entry was passed.
- **Token in env var vs file.** Store credentials in a file with 600 permissions, not an env var. Env vars leak to child processes and /proc/PID/environ.
- **Git push to a non-empty remote will fail** (non-fast-forward rejection) unless the remote is empty or you use `--force`. For new repos this isn't an issue. For existing repos, consider fetch+merge or use `--force`.
- **Pages on private repos requires a paid plan.** Public repos get Pages on free tier.
- **Concurrent runs need file locking.** Use `flock()` on the ledger file to prevent two simultaneous runs from writing conflicting states.
- **Verify every side-effect independently, don't trust tool reports.** After a patch says "succeeded" or a `write_file` reports "done", read the file back or run `git status` to confirm the actual state on disk. Tools can report success against stale in-memory state. This applies to all phases after Phase 2: if you pushed a commit, verify the remote SHA. If you created a repo, confirm it exists via API. If you wrote a file, `read_file` or `stat` it.

## Related References

- **`references/discovery-manifest-pattern.md`** — Pattern for adding a read-only discovery layer (Phase 0) that scans filesystem artifacts, builds executor payloads, detects NEW/CHANGED/UNCHANGED against the ledger, and writes a manifest. Decouples "find work" from "do work."

## Verification Checklist

```bash
# 1. Config loads
python -c "from myagent.config import load_config; c = load_config('path/to/.env'); print('OK')"

# 2. Validate dry-run
python -m myagent --payload test.json --validate

# 3. Push failure simulation (existing repo)
# Create repo with auto_init=true, run pipeline → expect HALTED exit 1

# 4. Idempotency test
# Run same payload twice → second run should emit ALREADY_PUBLISHED

# 5. Clean stdout
python -m myagent --payload test.json | jq '.status'
# Should print exactly one JSON object

---

## Architecture

### Inputs

### Outputs

### Dependencies
_None specified_

### Data Flow

```mermaid
flowchart LR
    subgraph Inputs
    end

    subgraph Processing
        P[agent-state-machine]
    end

    subgraph Outputs
    end

```


---

## Provenance

| Field | Value |
|-------|-------|
| Hermes Run ID | discovery |
| Payload Hash | cdb6dff29df7563137305736cc5b50107dfd5e5666f62fceee0a1a5b47a8910d |
| Source Path | /home/hermes/.hermes/skills/software-development/agent-state-machine |
| Published At | 2026-06-08T23:56:32Z |
| Kind | skill |
| Destination | new_repo |