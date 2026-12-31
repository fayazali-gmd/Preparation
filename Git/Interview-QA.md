# Git and GitLab Interview Q&A

### 1. What is the difference between git fetch and git pull?
fetch downloads remote data and updates remote-tracking references without integrating it into the current branch. pull fetches and then integrates by merge or rebase based on configuration/options.

### 2. What is the difference between merge and rebase?
Merge combines branch histories and can create a merge commit. Rebase replays commits onto a new base, producing new commit IDs and usually a linear history.

### 3. What is git stash?
It temporarily stores uncommitted changes so the working tree can be used for another task. Use stash pop to reapply and remove the entry, or stash apply to reapply while keeping it.

### 4. How do you resolve a merge conflict?
Inspect git status and conflict markers, edit the file to the intended final content, remove markers, run tests, stage the result and complete the merge/rebase. Use git merge --abort or git rebase --abort if you need to abandon the operation.

### 5. What is a GitLab Merge Request?
An MR proposes merging a source branch into a target branch. It provides a place for code review, discussion and CI checks before the team merges the change.

### 6. What is git cherry-pick?
It applies the changes from a selected commit onto the current branch as a new commit. It is useful for a targeted fix but may require dependent commits and conflict resolution.

### 7. How do you undo a commit that has already been pushed?
Prefer git revert <commit-id>, which creates a new commit reversing the change. Avoid reset --hard and force-push on shared branches unless a coordinated history rewrite is explicitly intended.

### 8. What are Git tags used for?
Tags name specific commits, often to identify software releases. Annotated tags include metadata and are preferred for release markers. Push tags explicitly to the remote.
