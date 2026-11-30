# Worktrees and Parallel Branches

- `git worktree` checks out a second branch into a separate folder on disk while sharing the same underlying `.git` object store and remotes.

## How it works

Adding a worktree creates an isolated working folder with its own staging index and `HEAD` without cloning the repository twice:

1. **Isolated Working Tree:** Edits and untracked files inside `.letta/worktrees/<name>` never touch files in your root `token-template` checkout.
2. **Shared Object Store:** Commits created in a worktree immediately exist in the shared `.git` database and push to the same `origin` remote.
3. **One Branch Per Worktree:** Git blocks checking out the exact same branch name in two worktrees at once so two directories cannot corrupt each other's branch pointer.

## What can go wrong

- **Root checkout falls behind (`⇣`) after pushing from a worktree:** Pushing from a worktree updates `origin/main`, leaving your root `main` folder behind. Run `git pull origin main` in the root folder before starting new work there.
- **Duplicate untracked files blocking `git pull` in root:** Copying an asset into both a worktree and the root folder causes `git pull` in root to abort rather than overwrite the untracked duplicate. Remove the untracked copy in root first.
- **Uninitialized submodules in new worktrees:** Linked worktrees start with empty submodule directories until you run `git submodule update --init --recursive`.

## Referenced code

Create an isolated worktree, push its branch to `main`, and clean up afterward:

```bash
# Create an isolated worktree on a new branch from main
git worktree add -b feat/git-cabinet .letta/worktrees/git-cabinet main

# Push the worktree branch directly to remote main
git -C .letta/worktrees/git-cabinet push origin HEAD:main

# List active worktrees and remove when finished
git worktree list
git worktree remove .letta/worktrees/git-cabinet
```

Evidence: Official Git documentation (`git-worktree(1)`) and verified multi-worktree workflows in `token-template` (`.letta/worktrees/cabinet-ai-cert-notes`). Related: [Submodules and pinned commits](../submodules-and-pinned-commits/notes.md) and [Git & submodules cheatsheet](../git-cheatsheet/notes.md).
