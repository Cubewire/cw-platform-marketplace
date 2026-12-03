# Branching and tagging: Cubewire/cw-platform-marketplace

## Branches

| Branch | Purpose |
|---|---|
| `develop` | **Source of truth.** All work lands here, pushed directly (no PR required, no branch protection). Release tags are cut from `develop`. |
| `master` | Release line, and the GitHub default branch (protected). Updated **only** through `develop → master` PRs, opened whenever we decide to. |

Those are the only two long-lived branches. Short-lived work branches are deleted once merged. **When merging a `develop → master` PR, never click "Delete branch"**: `develop` is unprotected, so GitHub would delete it.

## Tags and builds

This repo has **no GitHub Actions workflows**. If one is added, it must trigger only on tags (plus `workflow_dispatch`), following the same rules as the other Cubewire repos.

- Workflows run **only** on tag pushes (plus manual `workflow_dispatch`). Nothing builds on branch pushes or pull requests.
- Tag a commit that is on `develop`. Never move, delete or force-push an existing tag; cut a new version instead.
- Push at most 3 tags per `git push` (GitHub does not fire tag events beyond that).

### Release

```bash
git checkout develop && git pull
git tag <tag> && git push origin <tag>
# later, when the release line should catch up: open a PR develop → master
```
