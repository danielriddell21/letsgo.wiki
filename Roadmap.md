# Roadmap

Milestones M0 to M9 have shipped. M10 and M11 are the road to v1.0.0. There
are no dates: a milestone is done when its gate passes.

**M0 · Foundation**
Config parser, discovery, target matrix, deterministic archive writers,
`SHA256SUMS`, `letsgo build`, `plan --explain`.

Plus the reproducibility test suite — same commit built twice on one machine,
then built on Linux and macOS runners and compared byte for byte. **This is the
project's go/no-go gate.** If cross-machine reproduction can't be made to work,
`verify` can't ship, and without `verify` this is just a smaller GoReleaser. We
find that out first, before building anything on top of it.

**M1 · The release path**
`letsgo plan` with configuration gates and the smoke test. Changelog. GitHub
release creation and asset upload with resume. Manifest. Stable source archive.
Module proxy warm-up. `--snapshot`. `letsgo release`.

**M2 · Verification**
`letsgo verify`. OIDC provenance attestation. Build cache. The `govulncheck` and
`apidiff` gates, plus the API-derived changelog section that falls out of the
latter.

**M3 · Adoption**
A migration guide rather than a converter. `letsgo diff`, size budgets, a
generated `install.sh` that carries its own digests, and Homebrew tap generation
pointed at our own reproducible archives.

*At the end of M3 letsgo can replace GoReleaser for the repos it targets, and
does several things GoReleaser cannot.*

**M4 · Container images**
Multi-arch OCI images built from the binaries we already have: a deterministic
tar layer, a JSON config, and a push over the registry API. No daemon, no buildx,
no Dockerfile. The image digest goes in the manifest, so `verify` covers it
exactly as it covers an archive. This reverses a non-goal, which is explained in
[Design](Design).

**M5 · Shipped**
[`letsgo yank`](Commands#yank) — automating Go's `retract` directive, including
the part people get wrong, that a retraction only takes effect once published in
a *later* tag. A reproducible CycloneDX [SBOM](Publishing). An embeddable
[`selfupdate`](Self-update) package, so any binary released with letsgo gets
verified self-update for free — and `letsgo update`, which is that package
pointed at letsgo. A [reusable GitHub Action](GitHub-Action) — this was listed
as out of scope originally, which was about *this repository* rather than about
the idea: the Action is packaging rather than tooling, so it lives in
[its own repository](https://github.com/danielriddell21/letsgo-action).

**M6 · Trust after the fact**
Everything about a release that isn't finished the day it ships.

- [`letsgo doctor`](Doctor) — a read-only, offline diagnosis of tools and
  repository state.
- [`letsgo audit`](Audit) — re-checking published releases against today's
  vulnerability database, with results appended to `audit.json` on the release.
- The [checksum database cross-check](Global-Config) — `sum.golang.org`
  checked against the source archive before any asset is attached, as a
  [feature](Features) you can disable or require.
- [Feature toggles](Features) — `disable`/`require`, the catalogue, and
  `letsgo features`, which the other M6–M8 work is built on.
- [Prerelease channels and `letsgo promote`](Prereleases) — RC tags, `foo@next`,
  floating Docker tags, `update --channel`, and promoting an RC to stable from
  the CLI or the GitHub UI.
- The ["what shipped"](What-Shipped) section in release notes, and
  `letsgo diff --format md|json`.

**M7 · Scale and editors**
Letting letsgo work on more than one machine and more than one module.

- [Monorepo releases](Monorepos) — scoped tags, the `module` directive, and a
  release title that names the module.
- [Global config and the plugin store](Global-Config) — `config.mod`, the
  directive set, flag-over-env-over-global-over-default precedence, and a
  content-addressed [plugin store](Plugin-Store) so two repositories can pin
  two versions of one plugin on one machine.
- [Editor support](Editor-Support) — `letsgo lsp`, `fmt -`, `--json` output
  everywhere a tool needs it, and the `letsgo-vscode` extension.
- [Plugin-aware core](Plugins) — the public SDK, `letsgo/manifest`, first-party
  plugins publishing their own tap files, and `letsgo plugin install` replacing
  the `curl | tar` recipe.

**M8 · Reviewable releases**
[`plan` and `apply`](Plan-Apply) — a saved, digest-only plan that `apply`
rebuilds and checks itself against before any write, so a release can be agreed
to before it happens and an approval gate can sit between the two. Yank plans.
`plan --format md` for a job summary. The exported `letsgo/plan` package and the
`letsgo-tfplan` companion for tools that already read Terraform plans.

**M9 · Hardening**
The last chance to reshape letsgo for free, taken before promising anything.
One internal release flow (`internal/releaser`), one release reader, one plugin
pin module, a built release that owns its files and digests, typed feature
names, config resolved once and passed down, `plan.Plan` grouped into
sub-structs, and the plugins sharing core's wire contract
([ADR-0021 to 0026](https://github.com/danielriddell21/letsgo/tree/trunk/docs/adr)).
The architecture-review epics (#147, #161 to #163, #178 to #181) and the
refactor stack (#225 to #238) are closed.

**M10 · Compatibility promise** *(in progress)*
What v1 will and will not break, written down and enforced: the command line,
`letsgo.mod`, the JSON forms, the manifest and plan files, the plugin wire
contract, reading earlier v1 releases, and five public Go packages (`plan`,
`plugin`, `manifest`, `selfupdate`, `modsyntax`). `docs/stability.md` and
ADR-0027 carry the promise; `plugin.ReadConfig` is removed as the one break;
`letsgo tag --major` can finally graduate a v0 project. This is
[PR #254](https://github.com/danielriddell21/letsgo/pull/254), and CI is green.

**M11 · v1.0.0**
The release itself, rehearsed with the machinery letsgo ships.

1. Merge the compatibility PR.
2. `letsgo tag --major --pre` proposes `v1.0.0-rc.1`; tag it and let the
   release workflow publish it.
3. `letsgo verify v1.0.0-rc.1` passes on a clean machine.
4. Use the candidate for real: the `v0.42.0` line is the current prerelease
   channel, and the companions below move onto it.
5. `letsgo promote` turns the last candidate into `v1.0.0`, rebuilt at the
   final tag.
6. The companions follow: `letsgo-plugins` takes `letsgo@v1.0.0`, and
   `letsgo-vscode` merges its v1 PR (#6).

*At the end of M11 the surface in the compatibility promise is frozen, and
letsgo is a v1 tool.*

## Companions

These version themselves and state the letsgo version they need.

| repository | state |
| --- | --- |
| [letsgo-action](https://github.com/danielriddell21/letsgo-action) | v1.4.0, builds letsgo from a checkout and installs pinned plugins |
| [letsgo-plugins](https://github.com/danielriddell21/letsgo-plugins) | v0.6.2; moves to letsgo v1.0.0 after M11 |
| [letsgo-vscode](https://github.com/danielriddell21/letsgo-vscode) | v1.2.2 on the Marketplace and Open VSX; v1 PR waiting on M11 |
| [letsgo-dashboard](https://github.com/danielriddell21/letsgo-dashboard) | v0.1.0 release candidates, see [Dashboard](Dashboard) |

## After v1

Not promised, not scheduled, and each must earn its place under the two
commitments below.

- **GitLab and Gitea.** The forge interface exists so a second forge is an
  addition rather than a rewrite, but nothing has been built against it yet.
- **Dashboard 1.0**, once its release candidates have been used.

## Questions still open

- **Should the extension prefer a repository-pinned letsgo version** (a
  `letsgo` line in `letsgo.mod`, or whatever letsgo-action's workflow pins)
  over whatever is on `PATH`? The version shapes the archive layout, so a
  mismatch shows a plan CI would not produce.
- **Own activity-bar icon, or a section in the Explorer?** The module view is
  a section in the Explorer today; it earns its own container only if a
  monorepo with enough modules makes that section feel cramped.

## How we'd like this to change

Two commitments that constrain future features more than they enable them:

**The config surface should shrink over time, not grow.** If a repo needs a new
config option, the first question is whether we could have inferred it. A growing
config file is the failure mode we're specifically trying to avoid, and every
option added is a small admission that inference wasn't good enough. [Global
config](Global-Config) is the one addition that cuts the other way on purpose —
it exists because machine-specific settings had nowhere honest to go but
`letsgo.mod`, and it earns its place by being checked, not just documented:
nothing that changes a release is allowed in it.

**New gates are welcome; new publishing targets mostly aren't.** Checks that
catch a class of mistake Go lets you make silently are exactly on-thesis. Another
packaging backend is how a focused tool becomes an unfocused one — and GoReleaser
already occupies that ground well.
