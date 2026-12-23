---
name: cleanup
description: Land finished work and tidy git. Merges the finished branch the way the repo's rules say, then deletes merged local branches and removes merged, idle worktrees, and reports what was freed. Use when the user says "merge and clean up", "merge to main", "clean up the branches", "remove the worktree", or "tidy up".
---

The guard rails, which hold through every step:

- Use only the safe forms: `git branch -d`, `git worktree remove` (no `--force`), normal `git merge`. If git refuses, leave the item and list it with git's reason.
- Uncommitted work stays where it is.
- Push or delete remote branches only when the repo's rules or the user's message say so.
- A worktree that is locked, or that has a file changed in the last hour, may belong to another running session. List it; leave it.

## 1. Read how work lands here

Read the repo's CLAUDE.md, `.claude/rules/`, and any contributing or process doc it points to. Look for: the default branch, a staging branch, whether work lands by pull request, which checks must pass, and whether a merge needs the user's go.

- **The repo lands by pull request, or needs the user's go:** follow that flow exactly. Open or update the pull request if the rules allow it, then stop at the point that needs the user and ask. Steps 3 to 4 still run for branches that are already merged.
- **The repo defines no flow:** the default is a normal merge commit into the default branch after the checks pass.

## 2. Merge the finished work (default flow)

"Finished" means this session's branch, plus any branch the user named. Other branches are left alone.

1. Find the default branch (`git symbolic-ref refs/remotes/origin/HEAD`, else `main`, else `master`).
2. Run the checks the repo names (its test or check command). If any fail, stop and report; nothing merges.
3. In the checkout that has the default branch, confirm `git status --short` is empty. If not, stop and report.
4. `git merge --no-ff <branch>`. On a conflict, resolve it if the fix is mechanical; otherwise `git merge --abort` and report.

## 3. Remove merged worktrees

For each entry in `git worktree list --porcelain`, other than the main checkout and the one this session is standing in, remove it only when all of these hold:

- its branch appears in `git branch --merged <default>`
- `git -C "<path>" status --porcelain` is empty
- it has no commits its upstream lacks (`git -C "<path>" log @{u}..` is empty, or there is no upstream)
- it is not locked, and no file in it (outside `.git`) changed in the last hour

Before removing, measure the folder's size. Then `git worktree remove "<path>"`, and `git worktree prune` at the end.

## 4. Delete merged local branches

`git branch --merged <default>`, then `git branch -d` each one except the default branch, a staging branch, and any branch a remaining worktree has checked out.

A branch that looks landed by squash or rebase is not "merged" to git. List it as "landed another way, kept"; leave it.

## 5. Report

Plain words, short, in this order:

1. **Merged:** what landed, into which branch, and whether it was pushed.
2. **Removed:** worktrees and branches deleted.
3. **Left, and why:** each item with its reason (unmerged, uncommitted work, unpushed commits, locked, in use in the last hour, waiting on the user's go).
4. **Disk space freed:** total, from the sizes measured in step 3.
