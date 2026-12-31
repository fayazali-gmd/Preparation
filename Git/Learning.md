# Git and GitLab Learning Notes

Interview-focused notes for everyday Git commands and a GitLab Merge Request workflow.

## Table of Contents

- [Fetch and Pull](#fetch-and-pull)
- [Merge and Rebase](#merge-and-rebase)
- [Stash](#stash)
- [Merge Conflicts](#merge-conflicts)
- [Merge Request Workflow](#merge-request-workflow)
- [Cherry-pick](#cherry-pick)
- [Undoing Commits](#undoing-commits)
- [Tags](#tags)
- [Safe Team Practices](#safe-team-practices)

## Fetch and Pull

- git fetch downloads remote objects and updates remote-tracking references. It does not merge changes into the current branch or change the working tree.
- git pull fetches first, then integrates the configured upstream branch. Integration may use merge or rebase depending on configuration/options.

~~~bash
git fetch origin
git status
git log --oneline --graph --decorate --all
git pull --ff-only
~~~

Use fetch when you want to inspect remote changes before integrating them.

## Merge and Rebase

| Merge | Rebase |
|---|---|
| Integrates branch histories, often with a merge commit. | Replays commits onto a new base, creating new commit IDs. |
| Preserves the actual branch-merge topology. | Produces a more linear history. |
| Does not rewrite existing commits. | Rewrites the commits being replayed. |

~~~bash
git switch feature/report
git fetch origin
git rebase origin/main
~~~

Do not rebase commits that other developers have already based work on unless the team explicitly coordinates the history rewrite. After a rebase of a shared branch, a normal push may be rejected; do not force-push a shared branch casually.

## Stash

Stash temporarily stores uncommitted changes so the working tree can be used for another task.

~~~bash
git stash push -m "WIP: report filter"
git switch main
# Complete the urgent work.
git switch feature/report
git stash pop
~~~

- git stash applies the latest stash and removes it if the apply succeeds.
- git stash apply reapplies but retains the stash entry.
- git stash list shows available stashes.
- Include untracked files with git stash push -u when needed.

## Merge Conflicts

A conflict occurs when Git cannot automatically combine changes.

1. Run git status to see conflicted files.
2. Open each file and inspect the conflict markers.
3. Resolve the content intentionally; do not blindly choose ours/theirs.
4. Remove all conflict markers and run tests/build.
5. Stage resolved files with git add.
6. Complete the merge or rebase using the appropriate continue command.

During a merge, finish with git commit (unless the tool auto-commits). During a rebase, use git rebase --continue after staging the resolution. Use git rebase --abort or git merge --abort to return to the pre-operation state if needed.

## Merge Request Workflow

A typical GitLab Merge Request workflow:

1. Update the target branch and create a feature branch.
2. Make a focused change and run tests locally.
3. Commit with meaningful messages.
4. Push the branch and open a Merge Request to the target branch.
5. Let CI run and request code review.
6. Address comments and rerun checks.
7. Merge according to team policy.

~~~bash
git switch main
git pull --ff-only
git switch -c feature/employee-modal
# Implement, test, and commit.
git add .
git commit -m "Add employee modal validation"
git push -u origin feature/employee-modal
~~~

GitLab calls this a Merge Request (MR); GitHub commonly calls it a Pull Request (PR).

## Cherry-pick

Cherry-pick applies the change introduced by a selected commit onto the current branch, creating a new commit.

~~~bash
git switch release/2.1
git cherry-pick a1b2c3d4
~~~

Use it for a targeted fix when merging an entire source branch would bring unrelated commits. Resolve conflicts and check dependencies/tests because the selected commit may rely on earlier commits.

## Undoing Commits

- git revert creates a new commit that reverses an earlier commit. It is generally the safest approach for changes already pushed to a shared branch.
- git reset moves the current branch reference and can uncommit changes. --hard also discards working-tree changes.
- git reset --hard followed by force-push rewrites shared history; avoid this unless the team explicitly agrees.

~~~bash
git revert <commit-id>
git push origin main
~~~

For a local commit that has not been shared, git reset --soft HEAD~1 keeps changes staged; git reset HEAD~1 keeps them in the working tree (unstaged).

## Tags

Tags mark a specific commit, commonly for release versions. Lightweight tags are simple references; annotated tags include metadata and are generally preferred for releases.

~~~bash
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0
~~~

Tags do not move automatically when new commits are added. Treat published release tags as immutable unless the team has a controlled retagging process.

## Safe Team Practices

- Fetch before integrating and inspect branch history when uncertain.
- Prefer focused commits and meaningful messages.
- Use revert for shared-history corrections.
- Avoid force-pushing main or shared release branches.
- Never commit secrets; rotate them if accidentally exposed.
- Run tests after conflict resolution, cherry-picks and rebases.
