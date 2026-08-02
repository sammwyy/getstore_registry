# gets registry

Package index for [gets](https://github.com/sammwyy/getstore). One directory per package, one
manifest per version:

```
packages/<name>/<version>.yaml
```

## Using it

```sh
gets registry add example https://github.com/sammwyy/getstore_registry
gets refresh
gets search ripgrep
```

A local checkout works too, which is the fastest way to try a change:

```sh
gets registry add local /path/to/gets_registry
```

## Adding a package

Copy an existing manifest, change the fields and open a pull request. The name of the
file must be the version inside the manifest.

- `source` describes where the bits come from: `git`, `github-release`,
  `gitlab-release`, `archive` or `direct`. Release assets and archives can be declared
  per platform with `assets:` and `targets:`.
- `recipe` describes how to turn the source into artifacts: `prebuilt` when the release
  already ships binaries, or one of `cargo`, `go`, `node`, `python`, `dotnet`, `gradle`,
  `maven`, `cmake`, `meson`, `zig`, `make`, `script`.
- `binaries` lists what ends up linked into `~/.gets/bin`.
- `keep_versions: true` lets several versions live side by side, switched with
  `gets use <package>@<version>`. See `packages/openjdk` and `packages/node`.
- `hooks` set or unset environment variables, extend `PATH` and run commands when a
  version is activated or removed. `{app}`, `{bin}`, `{root}`, `{name}` and `{version}`
  are expanded.

## Layout

| Package                | Kind                                     |
| ---------------------- | ---------------------------------------- |
| `ripgrep`, `fd`, `bat`, `zoxide` | prebuilt github releases       |
| `openjdk`, `node`      | multi version archives with env hooks    |
| `gets`                 | built from source with the cargo recipe  |
| `hello`                | minimal git package used for smoke tests |
