# letsgo

A release tool for Go. Only Go.

> **Status: early.** letsgo releases itself, and reproducibility is proven across
> Linux, macOS and Windows on every push.

It builds your Go project, refuses to ship it if it's wrong, publishes it
reproducibly, and lets anyone prove afterwards that the binaries match the
source.

**GoReleaser is a distribution tool. letsgo is an integrity tool.** GoReleaser's
job is getting your software to many places — Homebrew, Docker, deb, rpm, snap,
AUR, Discord. It's very good at that. letsgo's job is proving a release is what
it claims to be and never leaving it half-finished. The two overlap on "makes a
GitHub release," but they optimise different things. If you need deb packages,
snap or a dozen package managers, use GoReleaser for that repo.

## Documentation

| Page | Description |
|---|---|
| [Commands](Commands) | Every verb, and what each one is for |
| [Configuration](Configuration) | Zero config, `letsgo.mod`, and the derived defaults |
| [Plan and apply](Plan-Apply) | A reviewable release plan, and an approval gate before publishing |
| [Reproducibility](Reproducibility) | Why builds are deterministic, and how `verify` uses it |
| [Publishing](Publishing) | `install.sh`, Homebrew taps, container images (Dockerfile ones included) and the SBOM |
| [Prereleases](Prereleases) | RC channels, `letsgo promote`, and `update --channel` |
| [Monorepos](Monorepos) | Scoped tags for a module nested in a repository |
| [What shipped](What-Shipped) | The manifest-diff section in release notes, and `letsgo diff` |
| [Doctor](Doctor) | Read-only diagnosis of tools and repository state |
| [Audit](Audit) | Re-checking published releases against today's vulnerability database |
| [Features](Features) | `disable`/`require`, the catalogue, and `letsgo features` |
| [Plugins](Plugins) | The external programs a release can call, and why each is pinned |
| [Plugin store](Plugin-Store) | Content-addressed plugin installs, and per-plugin config |
| [Editor support](Editor-Support) | `letsgo lsp`, `--json` everywhere, and the VS Code extension |
| [Global config](Global-Config) | `config.mod`: machine settings that can't change a release |
| [GitHub Action](GitHub-Action) | Running letsgo on a runner, and why the version is pinned |
| [Dashboard](Dashboard) | Watching releases you install: versions, retractions, vulnerabilities, what changed |
| [Self-update](Self-update) | Verified self-update for any binary letsgo released |
| [Migrating from GoReleaser](Migrating-from-GoReleaser) | What to delete, what to keep, what to expect |
| [Design](Design) | The full rationale, including the alternatives rejected |
| [Roadmap](Roadmap) | Milestones, open questions, and how this should change |

## Install

```bash
go install github.com/danielriddell21/letsgo/cmd/letsgo@latest
```

Or from the release itself, using the installer letsgo generated for it:

```bash
curl -fsSL https://github.com/danielriddell21/letsgo/releases/latest/download/install.sh | sh
```

That script carries each archive's SHA-256, so it fails rather than installing a
substituted archive. See [Publishing](Publishing).

## Links

- [GitHub](https://github.com/danielriddell21/letsgo)
- [Releases](https://github.com/danielriddell21/letsgo/releases)
- [letsgo-action](https://github.com/danielriddell21/letsgo-action)
- [letsgo-plugins](https://github.com/danielriddell21/letsgo-plugins)
- [letsgo-vscode](https://github.com/danielriddell21/letsgo-vscode)
- [letsgo-dashboard](https://github.com/danielriddell21/letsgo-dashboard)
