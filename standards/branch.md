# BRANCH: Branching and merging

How work reaches the main branch: short-lived branches, tests first, linear history, nothing
pushed straight to main.

## Rules

- **BRANCH-1** (blocking) — The main branch is protected: no direct pushes, no force pushes;
  changes arrive by pull or merge request only.
- **BRANCH-2** (blocking) — A change merges only when its CI passes on the result.
- **BRANCH-3** (blocking) — A story's failing tests are committed on their own, before the code
  that makes them pass, and the history keeps them apart (rebase merge, no squash).
- **BRANCH-4** — Branches are named `<story key>/<slug>` (`fac-6/reviewer`), or `fix/…`,
  `docs/…`, `chore/…` for work outside a story.
- **BRANCH-5** — Every commit message starts with the story key (`FAC-5: …`) and says what
  changed and why; a change to a test after its failing-tests commit is disclosed.
- **BRANCH-6** — One story per branch and pull request; a branch lives days, not weeks, and is
  rebased on main rather than merging main in.
- **BRANCH-7** — Nobody force-pushes a branch someone else is working on.

## Policy

- merge.method: rebase
- merge.squash: disabled
