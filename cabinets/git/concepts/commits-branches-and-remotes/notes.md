# Commits, Branches, and Remotes

- Git tracks changes across four separate places—working directory, staging index, local branch, and remote (`origin`)—so you can pack and verify snapshots locally before publishing them.

## How it works

Think of saving code in Git as packing a box before shipping it:

1. **Working Directory:** The live files you edit on disk.
2. **Staging Index (`git add`):** The packing table where you choose which file changes go into the next snapshot.
3. **Local Branch (`git commit`):** A sealed, timestamped snapshot pointing to its parent commit (`HEAD` marks where you currently stand).
4. **Remote (`git push` / `git fetch`):** The shared copy on GitHub (`origin/main`) that others—and your static site build—read from.

## What can go wrong

- **Forgetting to stage modified files (`git commit` says nothing to commit):** Editing a tracked file only changes the working directory; run `git add <file>` (or `git add -p` to review hunks) before committing.
- **`non-fast-forward` push rejection (`! [rejected] main -> main`):** `origin/main` has commits your local branch lacks. Git refuses to overwrite remote history; sync first with `git pull --rebase origin main`.
- **Amending a commit you already pushed (`git commit --amend`):** Amending rewrites the commit hash. Safe for unpushed local commits, but amending after `git push` creates diverged history (`⇕`).

## Referenced code

Inspect branch divergence and publish a clean snapshot:

```bash
# Check branch tracking, ahead/behind arrows, and staged vs. unstaged files
git status -sb

# Stage specific files, commit a local snapshot, and push
git add src/content/blog/post.md
git commit -m "Publish new post"
git push origin main
```

Evidence: Official Git documentation (`git-status(1)`, `git-add(1)`, `git-commit(1)`, `git-push(1)`) and verified push/divergence checks in `token-template`. Related: [Rebasing, stashing, and diverged history](../rebasing-stashing-and-conflict-recovery/notes.md) and [Git & submodules cheatsheet](../git-cheatsheet/notes.md).
