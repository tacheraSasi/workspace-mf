# workspace-mf

Manifest of the Git repositories in the `~/tach` workspace. Used with the [`mf`](https://github.com/tacheraSasi/mf) workspace manifest CLI to rebuild the development environment on any machine.

## Contents

- `mf.manifest.json` — the workspace manifest: every git repo in `~/tach` with its `dir` (relative path) and `git` (remote URL).

## Restore

```sh
cd ~/tach
mf clone
```

`mf clone` reads `mf.manifest.json` and pulls every repository into place.

## Regenerate

After adding/removing repos, regenerate from a fresh clone:

```sh
mf scan
```

> Note: `mf scan` currently tracks a single directory level. The manifest here uses nested `dir` paths (e.g. `go/beamdrop`) as the source of truth.
