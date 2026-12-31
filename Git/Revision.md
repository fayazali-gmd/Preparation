# Git and GitLab Revision

## Common command differences

| Command | Remember |
|---|---|
| fetch | Downloads commits/refs and updates remote-tracking branches; does not integrate into current branch. |
| pull | Fetches, then integrates by merge or rebase according to configuration/options. |
| merge | Integrates branch histories; may create a merge commit. |
| rebase | Replays commits on a new base; changes commit IDs. |
| stash | Temporarily shelves uncommitted changes. |
| cherry-pick | Applies a selected commit to current branch as a new commit. |
| revert | Creates a new commit that reverses a previous change. |
| reset | Moves the branch pointer; --hard can discard local changes. |
| tag | Names a commit, commonly for releases. |

## Conflict Resolution

1. git status
2. Inspect markers and understand both edits.
3. Manually resolve and remove markers.
4. Run build/tests.
5. git add the resolved file.
6. Complete the operation: git commit for merge or git rebase --continue for rebase.

## GitLab Merge Request

Update target → create feature branch → implement/test → commit → push → open MR → CI/review → address comments → merge.

## Safety Reminders

- Use git revert for already-pushed shared commits.
- Avoid git reset --hard and force-push on shared branches.
- Use git stash -u when untracked files must be included.
- Do not rebase public/shared commits without team coordination.
- Published version tags should normally be treated as immutable.
