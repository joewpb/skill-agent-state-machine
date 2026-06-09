# Discovery-Publish Decoupling Pattern

Add this as **Phase 0** when the autonomous publishing agent needs to find its own work rather than receiving a single JSON payload per run. The pattern separates *"[what exists on disk?]"* from *"[what should be published?]"* from *"[publish it]"* — each is a distinct concern.

## Three-Phase Architecture

```
                    ┌───────────────────┐
                    │  Filesystem       │
                    │  (skills/ repos/) │
                    └────────┬──────────┘
                             ▼
     ╔═══════════════════════════════════════╗
     ║        DISCOVERY LAYER                ║
     ║  (cron job, runs on schedule)         ║
     ║                                       ║
     ║  Scan filesystem for artifacts        ║
     ║  Parse metadata (YAML frontmatter,    ║
     ║    README H1, git remotes)            ║
     ║  Build executor-compatible payloads   ║
     ║  Compare against publish ledger       ║
     ║    (source_key + content_version)     ║
     ║  Classify: NEW / CHANGED / UNCHANGED  ║
     ║  Write discovery_manifest.json        ║
     ╚═════════╤═════════════════════════════╝
               │
               ▼ filesystem
     ┌──────────────────┐
     │ discovery_manifest.json  │
     │  - summary               │
     │  - per-artifact payloads │
     │  - status per artifact   │
     │  - empty fields flagged  │
     └──────────────────┘
               │
               ▼ (separate cron step / human review)
     ╔═══════════════════════════════════════╗
     ║        PUBLISH EXECUTOR                ║
     ║  (the 5-phase state machine)          ║
     ║                                       ║
     ║  For each NEW/CHANGED artifact:       ║
     ║    Read payload from manifest         ║
     ║    Run Phases 1-5 (validate→route→    ║
     ║      generate→commit→deploy)          ║
     ║    Record source_key + content_version ║
     ║      in ledger                        ║
     ╚═══════════════════════════════════════╝
```

## Why Decouple?

| Benefit | Explanation |
|---------|-------------|
| **Human gate** | Manifest can be reviewed before any publish happens. |
| **Idempotent scanning** | Discovery runs safely on cron (read-only). No repos created. |
| **Schema evolution** | Discovery and executor evolve independently. |
| **Failure isolation** | Wrong manifest = no side-effects. Wrong publish = orphaned repos. |
| **Selective publishing** | Publish only NEW, batch CHANGED separately, skip UNCHANGED. |

## Source Key — Stable Artifact Identity

The ledger needs both `payload_hash` (content-sensitive dedup) and `source_key` (stable identity for change detection):

```python
# Examples of stable source keys:
source_key = "repo:legal-clear"                  # git repo
source_key = "skill:devops/takeover-supervisor"  # Hermes skill
source_key = "tool:creative/excalidraw"          # Hermes tool
```

- **`payload_hash`** = dedup (same content = same hash, re-run protection)
- **`source_key`** = identity (same artifact over time despite content changes)

## Content Version — Change Detection Signal

| Artifact Type | Content Version | How to Compute |
|:---|:---|:---|
| Git repo with remote | HEAD SHA | `git rev-parse HEAD` |
| SKILL.md skill | SHA-256 of SKILL.md bytes | `hashlib.sha256(open('SKILL.md','rb').read())` |
| pyproject.toml package | SHA-256 of pyproject.toml | Same approach |

**Rule:** git repos → use SHA (canonical). Everything else → content hash of the metadata source.

## Ledger Schema Extension

```sql
ALTER TABLE publishes ADD COLUMN source_key TEXT;
ALTER TABLE publishes ADD COLUMN content_version TEXT;
CREATE INDEX idx_source_key ON publishes(source_key);
```

The executor records both on success:
```python
entry.source_key = manifest_entry["source_key"]
entry.content_version = manifest_entry["content_version"]
ledger.upsert(entry)
```

## Manifest File Format

```json
{
  "generated_at": "2026-06-08T22:41:10Z",
  "discovery_version": "1.0.0",
  "summary": {
    "total": 128,
    "skill": 21,
    "tool": 104,
    "project": 3,
    "new": 128,
    "changed": 0,
    "unchanged": 0
  },
  "artifacts": [
    {
      "source_key": "skill:devops/takeover-supervisor",
      "source_type": "tool",
      "source_path": "/home/user/.hermes/skills/...",
      "content_version": "70591835ce6caf1f...",
      "status": "NEW",
      "fields_empty": ["interfaces"],
      "payload": {
        "provenance": { "hermes_run_id": "discovery", ... },
        "classification": { "kind": "tool", "destination": "new_repo", ... },
        "artifact": { "name": "takeover-supervisor", "summary": "...", ... }
      }
    }
  ]
}
```

## Change Detection Algorithm

```python
def classify_artifact(artifact, ledger_entries):
    by_source = {}
    for entry in ledger_entries:
        if entry.get("source_key"):
            by_source[entry["source_key"]] = entry

    prior = by_source.get(artifact["source_key"])
    if prior is None:
        return "NEW"
    if prior.get("content_version") == artifact["content_version"]:
        return "UNCHANGED"
    return "CHANGED"
```

## First Run Semantics

On first run, the ledger has no source_key entries (pre-dates the migration). Two choices:

1. **Match by heuristic** (repo_url, artifact name) — fragile, best-effort
2. **Mark everything NEW** — clean, all artifacts published on first run

Option 2 is preferred. After the first publish cycle, source_key entries exist and subsequent runs produce accurate results.

## Publishing from Manifest

```python
manifest = json.loads("discovery_manifest.json")
for artifact in manifest["artifacts"]:
    if artifact["status"] not in ("NEW", "CHANGED"):
        continue
    payload_str = json.dumps(artifact["payload"])
    result = publish_executor.run(payload_str)
```

## Pitfalls

- **Don't use file mtime as a freshness signal.** Doesn't distinguish "finished" from "work in progress."
- **Don't skip the manifest write.** It's the contract between discovery and publisher.
- **Don't call the executor for UNCHANGED artifacts.** Skip them at the manifest level.
- **Don't fabricate interfaces.** If absent, set `interfaces: null`. Mark in `fields_empty`.
- **Don't match by heuristic on first run.** Mark everything NEW instead.
- **Don't include the agent's own project** in the catalog. Filter by lack of GitHub remote.
