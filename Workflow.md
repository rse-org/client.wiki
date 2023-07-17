# Git Workflow

A 10,000 ft overview of how we develop, merge, and release.

- Developing:
  - Branch off `develop`.
  - Name feature/issue branch with pattern `issues/issue-number`.
  - Open PR into `develop` when work done.
    - Use feature/issue template.
    - "Demos not memos"
      - Add a screen shot/gif/video because they're a lot more helpful in understanding the PR update.

- Creating Release:
  - Create `release` branch off of `develop`.
  - Tag release branch with semantic version, `v1.2.3` for example.
  - Merge `release` into `main`.

- Releasing:
  - Netlify builds and releases to prod web.
  - A [Github action](https://github.com/features/actions) uses Firebase [app distribution](https://firebase.google.com/docs/app-distribution) to to distribute iOS & Android apps.
