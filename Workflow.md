# Git Workflow

- Branch from `develop` to `issues/issue-number`.
  - Do work.
  - Ensure pre commit hook checks pass.
  - Open PR into `develop`.
    - "Demos not memos"
      - Add a screen shot/gif/video because they're a lot more helpful in understanding the PR update.

- When all issues/tickets/features are completed for sprint:
  - Create `release` branch.
  - Tag release branch with semantic version, `v1.2.3` for example.
  - Merge `release` branch into `main`.
