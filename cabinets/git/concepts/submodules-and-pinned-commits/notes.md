# Submodules and Pinned Commits

- A Git submodule embeds another repository inside a subdirectory by storing a pinned commit SHA (`gitlink`) in the parent repository rather than copying the files.

## How it works

Inside `token-template`, `reference/cabinet` is its own full Git repository pinned to a specific commit hash:

1. **Independent Repo:** `reference/cabinet` has its own commit history, branch (`main`), and remote (`origin`).
2. **Pinned Pointer:** Committing inside `reference/cabinet` advances its `HEAD` to a new SHA. The parent repo shows `modified: reference/cabinet (new commits)` until you stage and commit that updated pointer in the parent.
3. **Push Order Matters:** Because the parent commit points to the submodule's new SHA, pushing the parent first leaves it pointing at an unpushed commit nobody else can fetch.

## What can go wrong

- **Pushing the parent repo before pushing the submodule:** Fresh clones or CI builds fail because the pinned commit SHA does not exist on the submodule's remote yet. Always push the submodule first.
- **Empty submodule folder after cloning or switching worktrees:** `git clone` and `git worktree add` do not automatically check out submodule files. Run `git submodule update --init --recursive` to populate them.
- **Detached `HEAD` inside the submodule:** `git submodule update` checks out a raw commit SHA rather than a branch. Run `git -C reference/cabinet checkout main` before making new commits inside it.

## Referenced code

Two-step commit and push order for a submodule and its parent repository:

```bash
# 1. Commit and push inside the submodule FIRST
git -C reference/cabinet add .
git -C reference/cabinet commit -m "Add Git cabinet drawers"
git -C reference/cabinet push origin main

# 2. Record and push the updated submodule pointer in the parent repo SECOND
git add reference/cabinet
git commit -m "Update cabinet submodule pointer"
git push origin main
```

Evidence: Official Git documentation (`git-submodule(1)`, `gitsubmodules(7)`) and verified submodule sync workflows between `token-template` and `reference/cabinet`. Related: [Worktrees and parallel branches](../worktrees-and-parallel-branches/notes.md) and [Git & submodules cheatsheet](../git-cheatsheet/notes.md).
