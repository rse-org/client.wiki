# Release Process

Commits to main trigger a few actions.

- Run workflows
  - Run l10n script/workflow if `./lib/l10n/app_en.arb` has been modified.

- Web distribution
  - Netlify

- Mobile distribution
  - iOS
    - Firebase App Distribution
    - Defined at `./.github/workflows/build-distribute-ios.yml`
  - Android
    - Firebase App Distribution
    - Defined at `./.github/workflows/build-distribute-android.yml`
