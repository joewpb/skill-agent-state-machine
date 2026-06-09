# Git Push Failure Modes — Existing Repo vs New Repo

The Phase 4 push failure has TWO distinct modes that produce DIFFERENT output and exit codes.

## Decision Tree

```
Phase 4 push fails
    │
    ├── repo_created = False (EXISTING REPO)
    │   ├── Nothing was created on GitHub
    │   ├── No commit landed
    │   ├── No orphaned repo
    │   ├── Output: HALTED, no_partial_publish=true
    │   ├── Exit code: 1
    │   └── Ledger: status=HALTED (retryable)
    │
    └── repo_created = True (NEW REPO)
        ├── Repo EXISTS on GitHub (side-effect)
        ├── Commit may or may not have landed
        ├── orphaned_repo = repo name
        ├── Output: PARTIAL_PUBLISH, repo_url set, orphaned_repo set
        ├── Exit code: 2
        └── Ledger: status=PARTIAL_PUBLISH (LOCKED — needs manual cleanup)
```

## Implementation

```python
if not phase4.success:
    if phase4.repo_created:
        # New repo — side-effect exists on GitHub
        halt(phase=4, reason=..., partial_repo_url=repo_url,
             orphaned_repo=repo_name, exit_code=2)
    else:
        # Existing repo — nothing landed
        halt(phase=4, reason=..., exit_code=1)
        # Ledger already has status=HALTED from before the halt() call
```

## Common Push Failures

| Failure | Cause | Resolution |
|---------|-------|------------|
| Non-fast-forward rejection | Remote has commits not in local history | For existing repos that already have content, use `git push --force` or fetch+rebase |
| Auth failure (401) | Invalid/expired token | Re-issue token with correct scopes |
| 403 on push | Token lacks Contents: Write | Add Contents: Read & Write scope |
| Network timeout | Transient failure | Retry with backoff (5s, 15s, 45s ceiling) |

## Testing the Failure Modes

### Simulate Existing-Repo Push Failure

```bash
# 1. Create repo with content (so push is non-fast-forward)
gh repo create test-push-fail --private --add-readme

# 2. Run agent against it as existing_repo
python -m myagent --payload test.json
# → Expected: HALTED exit 1, no commit SHA

# 3. Verify ledger
sqlite3 .ghblog/ledger.db "SELECT status, commit_sha, orphaned_repo FROM publishes"
# → status=HALTED, sha=null, orphaned=null

# 4. Reset remote, re-run (proves retry)
gh repo delete test-push-fail --yes
gh repo create test-push-fail --private
python -m myagent --payload test.json
# → Expected: succeeds (PARTIAL_PUBLISH or PUBLISHED depending on Pages)
```

### Simulate New-Repo Push Failure

Harder to force without modifying the token mid-run. Approach:

1. Save the good token
2. Write a bad token to the token file
3. Run agent with `destination: new_repo`
4. Phase 4 repo create succeeds (uses API), but git push fails (auth)
5. Verify: repo exists on GitHub, ledger shows PARTIAL_PUBLISH, orphaned_repo set
6. Restore good token, delete orphaned repo, retry
