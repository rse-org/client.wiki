Many tips work for Jetbrains [family of tools](https://www.jetbrains.com/products/) as well.

IntelliJ, Rider, PyCharm, Datagrip, etc.

## Scopes

Use scopes to limit the search field for `cmd+shift+f`. For example the following value:

```sh
file:lib//*&&!file[rse]:lib/l10n/venv//*&&!file:*g.dart&&!file:*freezed.dart ||file[rse]:.github/workflows//*||file[rse]:notes//*
```

Does the following things when searching project with `cmd+shift+o`.

- Includes:

  - `./lib/\*`
  - `./.github/workflows/\*`
  - `.notes/\*`

- Excludes:
  - `./lib/l10n/venv/\*`
  - files ending with `*.g.dart`
  - files ending with `*.freezed.dart`
  - files ending with `*.pb.dart`
