# Rebasing, Stashing, and Diverged History

- `git pull --rebase` fetches new commits from `origin/main` and replays your unpushed local commits on top of them in a straight line instead of creating a merge commit.

## How it works

When your prompt shows `⇕`, local `main` and `origin/main` have split after a shared ancestor commit:

1. **Fetch:** Git downloads the new remote commits onto `origin/main`.
2. **Rewind & Replay:** Git lifts your unpushed local commits off the branch, fast-forwards to `origin/main`, and reapplies your commits one by one on top.
3. **Safety Guard:** Git aborts before moving commits if any uncommitted edits or untracked files would be overwritten.

## What can go wrong

- **Unstaged edits or deletions block the rebase (`error: cannot pull with rebase: You have unstaged changes`):** Stash dirty files (`git stash push`), or discard intentional throwaway changes (`git checkout -- <path>`) before rebasing.
- **Untracked file collision (`error: The following untracked working tree files would be overwritten by merge`):** An untracked file in your folder has the same path as a file added on `origin/main`. Remove or move the duplicate untracked file, then re-run `git pull --rebase`.
- **Rebase conflict on the same lines:** Git pauses and marks conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Resolve the file, stage it (`git add <file>`), and run `git rebase --continue`—or cancel cleanly with `git rebase --abort`.

## Referenced code

Safe stash-rebase-pop recovery sequence when local and remote branches diverge:

```bash
# 1. Park uncommitted edits safely before syncing
git stash push -m "wip-before-rebase"

# 2. Replay local commits cleanly on top of origin/main
git pull --rebase origin main

# 3. Restore parked edits and verify clean status
git stash pop
git status -sb
```

Evidence: Official Git documentation (`git-pull(1)`, `git-rebase(1)`, `git-stash(1)`) and verified diverged-branch recovery in `token-template`. Related: [Commits, branches, and remotes](../commits-branches-and-remotes/notes.md) and [Git & submodules cheatsheet](../git-cheatsheet/notes.md).
