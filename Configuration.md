# Configuration

## Zero config is the primary path

There is usually no config file. Everything is derived from `go.mod`, `git`, and
your directory layout: project name, module path, main packages, repo owner and
version.

Run `letsgo plan --explain` to see which defaults were inferred and from what
evidence. Zero config only feels safe if the inference is inspectable.

## letsgo.mod

When a config file exists it is written in the same directive syntax as
`go.mod`, because you already read that fluently:

```
// letsgo.mod

project foo

build (
    linux/amd64
    linux/arm64
    darwin/arm64
)

archive (
    README.md
    LICENSE
)

budget linux/amd64 15MB

brew danielriddell21/tap

image
```

`letsgo fmt` formats it.

## Directives

| Directive | What it does |
|---|---|
| `project` | Overrides the project name inferred from the module path |
| `module` | Directory of a second module released under the *root* tag, not a scoped release of its own — see [Monorepos](Monorepos#the-module-directive-is-a-different-thing) |
| `build` | The target matrix, as `os/arch` entries |
| `tags` | Build tags passed to the compiler |
| `variant` | A second build of the same commands, published beside the release rather than instead of it — see [Variants](#variants) below |
| `plugin` | Pins an external plugin by digest for a named hook — see [Plugins](Plugins) |
| `ldflags` | Extra linker flags, appended after the version-injection flags letsgo already sets |
| `version` | Names the symbol version information is injected into, when it isn't `main.version` |
| `archive` | Extra files to include in each archive |
| `budget` | Caps a target's binary size — off until this directive turns it on; see [Features](Features) |
| `image` | Publishes multi-arch container images; `image <name> ( … )` adds suffixed images and `image plugin` takes the release image from a Dockerfile — see [Publishing](Publishing#container-images) |
| `brew` | Writes a Homebrew formula to the named tap — see [Publishing](Publishing) |
| `release` | Release metadata: `draft`, `prerelease=true` — see [Prereleases](Prereleases) — and `latest=auto\|true\|false` — see [Monorepos](Monorepos#the-latest-badge) |
| `disable` / `require` | Switch an optional behaviour off, or turn its skip into a failure — see [Features](Features) |

A plugin's own settings, and a legacy `<command>.mod` at the repository root,
move to `.letsgo/<short name>.mod` — see [Plugin store](Plugin-Store). Machine
settings that must not change what a release is — the Go and git to use, the
build cache, the plugin store location, a token helper — belong in the separate
global [`config.mod`](Global-Config), not here.

## Variants

A repository that ships a windowed build alongside its CLI — a headless
formula plus a GUI cask, say — names the second build as a `variant`:

```
build linux/amd64 windows/amd64

variant gui (
    build darwin/amd64 darwin/arm64
    tags ebiten
)
```

The variant compiles the same commands a second time, with its own `build`
matrix and `tags`, and publishes archives named `<project>-<variant>` beside
the release's own. Nothing else may go in a `variant` block — no `project`,
no `brew` — because a variant is the same source built differently, not a
second release configuration wearing the same file.

letsgo writes no formula or cask for a variant's archives on its own; pin the
[`letsgo-cask`](Plugins#letsgo-cask) plugin on the `tap-files` hook, with
`variant gui` in `.letsgo/cask.mod`, and the release writes a cask for them
beside the formula.

## Size budgets

A `budget` caps a target's binary. The size is parsed during `plan`, so a typo
fails in two seconds rather than after a five-target cross-compile; the cap
itself is checked the moment the binaries exist, and every target is reported at
once rather than one rebuild at a time.

Reaching 90% of a budget is a warning, because a cap you only hear about on the
day it breaks tends to break on release day.

## The config surface should shrink, not grow

If a repo needs a new config option, the first question is whether we could have
inferred it. A growing config file is the failure mode letsgo is specifically
trying to avoid, and every option added is a small admission that inference
wasn't good enough. See [Design](Design).
