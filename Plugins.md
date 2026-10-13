# Plugins

letsgo does the things a Go release always needs. Plugins do the things some
repositories need and most do not, and they live outside letsgo so that its own
configuration stays a closed set.

They are published from [letsgo-plugins][repo].

| plugin | hook | what it does |
| --- | --- | --- |
| `letsgo-multi` | `archive-layout` | ships every command in one archive per target, and one formula that installs them all |
| `letsgo-env` | `ldflags` | compiles values from the environment into the binary |
| `letsgo-cask` | `tap-files` | writes a Homebrew cask for a macOS build, alongside the formula |
| `letsgo-docker` | `images` | builds container images from Dockerfiles with `docker buildx`, for letsgo to push |
| `letsgo-tfplan` | none — reads a saved plan file | writes a [plan](Plan-Apply) as `terraform show -json`, or as a markdown job summary |

The four hooks are the questions letsgo asks: `ldflags` (what else to link in),
`archive-layout` (how to group commands into archives), `tap-files` (what else
belongs in the Homebrew tap) and `images` (which container images to build
beyond letsgo's own). Each plugin is named for how it answers, not for the
hook, so another plugin could answer the same question differently.

## The contract

A plugin may not change the released bytes unless its output is recorded.

letsgo runs a plugin with the hook's name as its only argument, writes one JSON
object to stdin and reads one from stdout. Whatever comes back is written into
`letsgo.json`, so `letsgo verify` replays the recorded answer and never runs a
plugin — a release stays reproducible on a machine that has none of these
installed.

A plugin that answers a hook is pinned by digest, because a program that
decides what gets built is a build input exactly as the compiler is. A plugin
that only reads a finished release is not, because there is nothing left for it
to decide.

## Installing

```sh
letsgo plugin install                        # every pin in letsgo.mod
letsgo plugin install letsgo-multi           # the latest release
letsgo plugin install letsgo-multi@v0.2.0    # one exact version
```

The plugin is installed into a content-addressed store keyed by its own digest,
so different repositories can pin different versions on one machine without
overwriting each other — see [Plugin store](Plugin-Store). letsgo finds it there
itself; `--link` also puts it on `PATH` (`$GOBIN`, or `$GOPATH/bin`, unless `-o`
names another) for running it by hand. `--repo` installs from somewhere other
than letsgo-plugins.

The download is checked twice against the release's own manifest: once as an
archive, and once as the executable inside it. That is the difference between
this and the `curl | tar` recipe it replaces, which fetched an archive over TLS
and trusted whatever came back.

Afterwards it prints the line `letsgo.mod` wants:

```
installed letsgo-multi v0.2.0
  /home/you/go/bin/letsgo-multi
  archive cf69535d0972
  binary  4934015d3de6

  pin it in letsgo.mod:
    plugin archive-layout letsgo-multi v0.2.0 sha256:4934015d3de6…
```

The hook comes from `letsgo.mod` when the plugin is already declared there —
the upgrade case, where only the digest changes. On a first install letsgo
leaves it as `<hook>` rather than guessing: a plugin documents the hook it
answers, and a letsgo that carried a table of plugin names would be a letsgo
that knows about particular plugins.

`letsgo plugin list` then answers the question that follows every pin:

```
$ letsgo plugin list
archive-layout letsgo-multi   v0.2.0    ok  /home/you/go/bin/letsgo-multi
ldflags        letsgo-env     v0.2.0    not installed
```

## Pinning

`letsgo.mod` pins a plugin by the digest of the executable:

```
plugin archive-layout letsgo-multi v0.2.0 sha256:<binary_sha256 from the release>
plugin ldflags        letsgo-env    v0.2.0 sha256:<binary_sha256 from the release>
```

`letsgo plugin install` prints that digest, and it is also in the `letsgo.json`
published with every release: find the artifact for the platform that runs your
release and take its `binary_sha256` — the digest of the executable inside the
archive, not of the archive. letsgo hashes the executable before running it and
refuses to continue if it is not the one pinned.

**`letsgo-tfplan` is not pinned**, because it answers no hook. It reads a plan
file after `letsgo plan` wrote one, so it cannot change a byte of a release.
Neither is `letsgo-cask` when it is run [standalone](#letsgo-cask) against a
finished release.

### Not `go install`

The obvious recipe cannot satisfy a pin, and failing mysteriously later would
be worse than saying so here:

```sh
go install github.com/danielriddell21/letsgo-plugins/cmd/letsgo-env@v0.2.0  # not for a pinned plugin
```

`go install` does not pass `-trimpath`, so the build directory is compiled into
the binary. Two machines with different `GOPATH` values produce different bytes
from the same source at the same version, so there is no one digest to pin:

```
$ GOPATH=/tmp/a go install …/letsgo-env@latest && sha256sum /tmp/a/bin/letsgo-env
f0877414…
$ GOPATH=/tmp/b go install …/letsgo-env@latest && sha256sum /tmp/b/bin/letsgo-env
e3c3c34a…
```

The released binaries are built by letsgo with `-trimpath -buildvcs=false`, so
their digests are a function of the source and the Go version and nothing else.
That is what makes them pinnable, and it is the same property the plugins exist
to protect. `go install` is fine for a companion nothing pins, such as
`letsgo-tfplan`.

### One pin, one platform

A `plugin` line carries a single digest, and a plugin binary differs per
platform, so a pin matches the platform that publishes the release — normally
`linux/amd64` on CI. That is enough for releasing and for verifying: `letsgo
verify` replays the answer recorded in `letsgo.json` and never runs a plugin,
so a release can be checked on a machine that has none of these installed.
Running `letsgo release` by hand on another platform needs that platform's pin.

## letsgo-multi

A repository whose product is a collection of small tools ships the collection.
Without this, eleven commands become fifty-five downloads and eleven Homebrew
formulas — and if any tool shares a name with a Homebrew core package, its
formula shadows the core one.

No configuration: every command goes into one archive named after the project.

## letsgo-env

letsgo's `ldflags` are literal on purpose, so that a release is a function of
its commit. This injects values from the environment instead, and records them.

Configure it in `.letsgo/env.mod` (see [per-plugin configuration](#configuring-a-plugin)):

```
inject internal/telemetry.otelEndpoint  OTEL_ENDPOINT
inject internal/telemetry.otelAuthToken OTEL_AUTH_TOKEN
```

Every named variable must be set, or the release fails — injecting an empty
string silently is how a release ships a binary that cannot phone home and does
not say why.

**Nothing injected this way is a secret.** A value passed to `-X` is compiled
into the binary and recoverable from a published artifact with `strings`, and
letsgo records it in `letsgo.json` so that the build can be reproduced. It was
already public the moment it shipped. letsgo says so at plan time:

```
! plugins  letsgo-env compiled 2 value(s) into the binary: …
             they are recoverable with `strings` and recorded in letsgo.json,
             so they are not secrets
```

A value that must stay secret belongs in the environment the program runs in,
not in the program.

## letsgo-cask

letsgo writes formulas, not casks. A formula is the right shape for a
command-line program; a repository shipping a windowed build alongside its CLI
wants both.

### As a plugin

Pinned on the `tap-files` hook, it renders a cask from the artifacts, digests
and URLs the release just built — the same facts the formula is written from —
and letsgo writes it to the tap beside the formula, with the same conditional
write, the same tap token and the same commit author. The plugin never sees a
token.

```
// letsgo.mod
brew you/tap
plugin tap-files letsgo-cask v0.7.1 sha256:…
```

```
// .letsgo/cask.mod
variant gui
token   gambit
```

Both settings are optional. `variant` names the [variant](Configuration#variants)
whose archives the cask installs; unset, it is the release's own build. `token`
is the cask's name, defaulting to the project's, suffixed with the variant. The
homepage is the repository's forge page.

### Standalone

It also still reads a finished release on its own, for a repository that wants
a cask without pinning the hook:

```sh
letsgo-cask dist/letsgo.json --repo you/gambit --variant gui \
  --desc "Watch two chess agents play in a native macOS window" \
  --license MIT \
  --caveats "The board opens a window and is macOS-only."
```

The cask goes to stdout, or to the file named by `-o`; it no longer publishes
to a tap by itself, since that is the hook's job, through core's tap client and
credential. `--desc`, `--license` and `--caveats` describe the program rather
than the artifacts, so they are passed in and omitted when empty rather than
guessed at. `--caveats` renders as a heredoc, so it can run to several lines.

Either way it emits `binary`, not `app`: letsgo publishes an executable, and
claiming an `.app` would name something the archive does not contain.

## letsgo-docker

letsgo builds images itself from the binary, reproducibly and with no daemon —
see [Publishing](Publishing#container-images). An image that needs more than the
binary (packages, files, a shell) needs a Dockerfile, and this plugin answers
the `images` hook by building one with `docker buildx`.

It builds and nothing else. Each image is written as an OCI image layout into a
directory letsgo hands it; letsgo checks the answer, pushes each image with its
own credential under every tag the release pushes, with the image's suffix
appended, and records its digest in `letsgo.json` with `source: "plugin"`.

With no config it builds `./Dockerfile`, for the runner's platform, as the
release image:

```
// letsgo.mod
image plugin
plugin images letsgo-docker v0.7.1 sha256:…
```

More images go in `.letsgo/docker.mod`:

```
timeout 45m

image release (
    target talos
)

image fixer (
    dockerfile build/fixer.Dockerfile
    target     fixer
    suffix     -fixer
    platform   linux/amd64
)
```

| setting | meaning |
| --- | --- |
| `timeout` | bounds the whole run; read by letsgo, `30m` by default, at most `2h` (other hooks keep a one-minute limit) |
| `dockerfile` | relative to the repository root; `Dockerfile` by default |
| `target` | the stage to build; the last one when unset |
| `suffix` | appended to every tag (`1.2.3-fixer`, `latest-fixer`); at most one image may leave it out, and that one is the release image |
| `platform` | defaults to the runner's own, so nothing needs emulation |

The Dockerfile ships the bytes the release published rather than compiling its
own: the release's Linux binaries are staged in a build context named `letsgo`,
as `<os>_<arch>/<binary>`.

```dockerfile
ARG TARGETOS TARGETARCH
COPY --from=letsgo ${TARGETOS}_${TARGETARCH}/talos /usr/local/bin/talos
```

`SOURCE_DATE_EPOCH` is set to the commit time, but a Dockerfile can run
anything, so these images are **recorded, not reproducible**: `verify` checks
each tag still points at the recorded digest, and cannot rebuild it.

`plan` fails early if `docker buildx` is not there. Neither letsgo nor the
plugin looks for docker on `PATH`: they check `/usr/bin`, `/bin`, `/usr/sbin`
and `/sbin`, and anywhere else (Docker Desktop's `/usr/local/bin/docker` on
macOS, say) is named with `LETSGO_DOCKER=/usr/local/bin/docker`.

Needs letsgo `v0.42.0-rc.6` or later and letsgo-plugins `v0.7.0` or later.

## letsgo-tfplan

Core emits one plan format and no other — see [Plan and apply](Plan-Apply). This
companion converts a saved plan for tools that already read Terraform plans, for
teams with existing tooling built on that shape:

```sh
letsgo-tfplan json release.plan   # terraform show -json shape
letsgo-tfplan md   release.plan   # a markdown job summary
```

It answers no hook and is never pinned: it reads a plan file after `letsgo plan`
has written one, and cannot affect what `apply` does. The JSON maps `+ ~ - =` to
`create`, `update`, `delete` and `no-op`, gives before-and-after state as
attribute maps, and marks digests unknown at plan time in `after_unknown`.

## Configuring a plugin

A plugin's settings live in `.letsgo/<short name>.mod` (`.letsgo/env.mod`,
`.letsgo/cask.mod`, `.letsgo/docker.mod`), written in the same syntax as
`letsgo.mod`: blocks, quoted arguments and `//` comments, with errors reported
as `path:line:col`. Core parses the file and the plugin decides what each
directive means, so every plugin config reads the same way and none of them
re-implements the grammar. See [Plugin store](Plugin-Store#per-plugin-configuration)
for the legacy root-level `letsgo-<name>.mod`.

For plugin authors, the public `letsgo/plugin` package reads it with
`plugin.LoadConfig`, and `letsgo/modsyntax` is the grammar itself.
`plugin.ReadConfig`, which returned raw bytes, is deprecated.

## In a workflow

The [GitHub Action](GitHub-Action) installs every plugin `letsgo.mod` pins
before it runs letsgo, and caches the store between runs keyed on
`letsgo.mod`, so a workflow names no plugins:

```yaml
      - uses: danielriddell21/letsgo-action@v1
```

Anywhere else, `letsgo plugin install` with no name does the same.

[repo]: https://github.com/danielriddell21/letsgo-plugins
