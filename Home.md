# Overview

An outline the processes of RSE.

## Dependencies

The most important packages/dependencies used.

## Major

- [Flutter](https://docs.flutter.dev/)
  - Build for web, iOS, and Android at the same time.
- [Go Router](https://pub.dev/packages/go_router)
  - Routing for web & mobile made relatively easy.
- [Flutter Bloc](https://pub.dev/packages/flutter_bloc)
  - State management.
- [Github Actions](https://docs.github.com/en/actions)
  - Automated work flows for everything from updating code coverage to l10n.
- [Flutter Localizations](https://docs.flutter.dev/accessibility-and-localization/internationalization)
  - Add internationalization to your app.
- [Sync Fusion Charts](https://pub.dev/packages/syncfusion_flutter_charts)
  - Build beautiful charts.
- [Firebase](https://firebase.google.com/docs/flutter/setup?platform=ios)
  - [Analytics](https://firebase.google.com/docs/analytics)
  - [Crashlytics](https://firebase.google.com/docs/crashlytics)
  - [Remote config](https://firebase.google.com/docs/remote-config)
  - [App Distribution](https://firebase.google.com/docs/app-distribution)
  - [Performance Monitoring](https://firebase.google.com/docs/perf-mon)

### Minor

- [Shared Pref](https://pub.dev/packages/shared_preferences)
- [Equatable](https://pub.dev/packages/equatable)
- [Freezed](https://pub.dev/packages/freezed)

## Development Guides

Platform specific guides for local development.

- [Android](https://github.com/PrimeTimeTran/f-RSE/wiki/Android)
- [iOS](https://github.com/PrimeTimeTran/f-RSE/wiki/iOS)
- [Web](https://github.com/PrimeTimeTran/f-RSE/wiki/Web)
- [Firebase](https://github.com/PrimeTimeTran/f-RSE/wiki/Firebase)

## Dev Workflow

A 10,000 ft overview of how we develop, merge, and release.

- Branch from `develop`.
  - Name feature branch with pattern `feature/issue-number`.
  - Open PR into develop when work done.
- Branch from `develop`.
  - Name release branch with semantic version `release/*.*.*`. For example `release/0.0.1`
  - Tag branch with version.
- Merge release into `main`.
- Releasing
  - Netlify builds and releases to prod web.
  - A [Github action](https://github.com/features/actions) uses Firebase [app distribution](https://firebase.google.com/docs/app-distribution) to to distribute.

## Tools

Our commonly used tools. Feel free to use others but we currently like these.

- [Kitty](https://sw.kovidgoyal.net/kitty/overview/)
  - A fast terminal/iterm2 replacement
- [Android Studio](https://developer.android.com/studio?gclid=Cj0KCQjwtamlBhD3ARIsAARoaExar6l7qAyNwmY7Vss-F5ouOtoFe4ERuCgevAMmaz_8B5dxO7gVY-AaAvFMEALw_wcB&gclsrc=aw.ds)
  - IDE for Android app development. Works better for Flutter development than VSCode from my experience
- [Visual Studio Code](https://code.visualstudio.com/)
  - All around great lightweight code editor.
- [Azure Data Studio](https://learn.microsoft.com/en-us/sql/azure-data-studio/download-azure-data-studio?view=sql-server-ver16&tabs=redhat-install%2Credhat-uninstall)
  - Cross platform database tool
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - Run containerized apps

## References

- [Flutter awesome](https://flutterawesome.com/tag/timeline/)
