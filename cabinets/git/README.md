# Git Cabinet

Plain-English Git and submodule reference notes, diverged-history recovery commands, and worktree workflows verified in `token-template` and `reference/cabinet`.

| Drawer | Reusable question | Evidence |
| --- | --- | --- |
| [Commits, branches, and remotes](concepts/commits-branches-and-remotes/notes.md) | Where do files live across working directory, index, local commits, and `origin/main`? | Official Git docs (`git-status`, `git-push`); `token-template` |
| [Rebasing, stashing, and diverged history](concepts/rebasing-stashing-and-conflict-recovery/notes.md) | How does `git pull --rebase` replay local commits cleanly and recover from `⇕` divergence? | Official Git docs (`git-pull`, `git-rebase`, `git-stash`); `token-template` |
| [Submodules and pinned commits](concepts/submodules-and-pinned-commits/notes.md) | How does a parent repo pin a submodule commit hash, and why push the submodule first? | Official Git docs (`git-submodule`); `token-template` + `reference/cabinet` |
| [Worktrees and parallel branches](concepts/worktrees-and-parallel-branches/notes.md) | How do `git worktree` checkouts isolate parallel branches without cloning twice? | Official Git docs (`git-worktree`); `.letta/worktrees` in `token-template` |
| [Git & submodules cheatsheet](concepts/git-cheatsheet/notes.md) | What are the copy-pasteable commands for daily syncs, `⇕` recovery, submodules, and worktrees? | Official Git docs; companion `/cabinet/git/` drawers |
