# Git & Submodules Cheatsheet

- A copy-pasteable quick reference for daily Git status checks, commits, diverged-branch recovery (`⇕`), submodule updates, and worktrees.

## How it works

Pick the command block matching what `git status -sb` reports:

1. **Inspect:** Check branch tracking arrows (`⇡` ahead, `⇣` behind, `⇕` diverged) and staged vs. unstaged diffs before running state-changing commands.
2. **Sync (`--rebase`):** Park uncommitted edits with `git stash push`, replay local commits cleanly onto `origin/main`, and pop the stash.
3. **Submodules & Worktrees:** Push submodule commits *before* parent pointer commits, and pull `origin/main` in root after pushing from a worktree.

## What can go wrong

- **Using `git push --force` instead of `--force-with-lease`:** Blind force-pushing overwrites remote commits pushed by another checkout. Always prefer `git push --force-with-lease` when rewriting a pushed feature branch.
- **Running `git reset --hard` before checking `git status`:** Hard resets permanently discard uncommitted working-directory edits that were never committed or stashed.
- **Skipping `git submodule update --init --recursive`:** Leaves nested submodule folders empty after cloning or creating a worktree.

## Referenced code

Copy-pasteable daily Git, submodule, and worktree commands:

```bash
# 1. Inspect state before touching anything
git status -sb
git diff
git diff --staged
git log --oneline -n 10

# 2. Everyday commit and push
git add <file>
git commit -m "Describe the change"
git push origin main

# 3. Sync when local and remote have diverged (⇕)
git stash push -m "wip"
git pull --rebase origin main
git stash pop
git push origin main

# 4. Submodule update (push submodule FIRST, parent SECOND)
git -C reference/cabinet add . && git -C reference/cabinet commit -m "Update notes"
git -C reference/cabinet push origin main
git add reference/cabinet && git commit -m "Bump cabinet pointer" && git push origin main

# 5. Worktrees
git worktree list
git worktree add -b feat/x .letta/worktrees/x main
git -C .letta/worktrees/x push origin HEAD:main
git worktree remove .letta/worktrees/x
```

Evidence: Official Git documentation (`git-status(1)`, `git-pull(1)`, `git-rebase(1)`, `git-submodule(1)`, `git-worktree(1)`) and verified workflows in `token-template`. Related: [Commits, branches, and remotes](../commits-branches-and-remotes/notes.md), [Rebasing, stashing, and diverged history](../rebasing-stashing-and-conflict-recovery/notes.md), [Submodules and pinned commits](../submodules-and-pinned-commits/notes.md), and [Worktrees and parallel branches](../worktrees-and-parallel-branches/notes.md).
