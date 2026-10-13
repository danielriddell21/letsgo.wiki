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
- [Prerelease channels and `letsgo promote`](Prereleases) — RC tags, `foo-next`,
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
`plugin`, `manifest`, `selfupdate`, `modsyntax`). `docs/stability.md` and an
ADR carry the promise; `plugin.ReadConfig` is removed as the one break;
`letsgo tag --major` can finally graduate a v0 project. This is
[PR #254](https://github.com/danielriddell21/letsgo/pull/254).

Trunk has moved on since the PR opened. More than one image landed in
`v0.42.0-rc.6` ([ADR-0027](https://github.com/danielriddell21/letsgo/blob/trunk/docs/adr/0027-images-hook-plugin-builds-core-pushes.md)):
suffixed `image` blocks in core, `image plugin`, and a fourth hook, `images`,
answered by `letsgo-docker` — see [Publishing](Publishing#more-than-one-image).
The PR needs a rebase, a new number for its own ADR (it also claims 0027), and
the `images` hook and its wire types added to what the promise freezes.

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

Each lives in its own repository, versions itself and states the letsgo version
it needs. They are packaging and tooling around the core, so they do not hold
up v1.0.0 unless noted.

### letsgo-dashboard · v0.1.0-rc.9

[Dashboard](Dashboard) — for the people who *install* Go tools released
with letsgo rather than the people who release them. Watch any `owner/repo` or
monorepo module and see which version to use, whether it was retracted or has a
known vulnerability, how to install it, what changed (API, dependencies, Go
version, size), and the fingerprint `letsgo verify` prints. It stores nothing
server-side and can also be published as a static GitHub Pages snapshot. It is
released with letsgo and currently at `v0.1.0-rc.9`, which added search and pin
for any public repository.

Road to its first stable release, `v0.1.0`. It imports no letsgo Go package, so
nothing in core's v1 breaks it, and it needs no release branch or PR:

1. ~~Land search and pin and cut `v0.1.0-rc.9`.~~ Done.
2. Check it against `v1.0.0-rc.1` in M11. It reads `letsgo.json` and
   `audit.json`, which the compatibility promise freezes at schema 1, so add a
   repository released with the candidate and confirm the overview, diff, audit
   and verify views still render.
3. Promote the last candidate to `v0.1.0`, by unticking "Set as a pre-release"
   in the GitHub UI or running the `promote` workflow.

Calling it 1.0 is a separate decision after `v0.1.0` has been used, and is not
part of letsgo v1.0.0.

### letsgo-plugins · v0.7.1

The things some repositories need at release time and most do not, as separate
binaries pinned by digest ([Plugins](Plugins), [Plugin-Store](Plugin-Store)).

| plugin | hook | shipped |
| --- | --- | --- |
| `letsgo-multi` | `archive-layout` | one archive per target and one formula for every command |
| `letsgo-env` | `ldflags` | environment values compiled into the binary |
| `letsgo-cask` | `tap-files` | a Homebrew cask beside the formula, written through core's tap files |
| `letsgo-docker` | `images` | container images from Dockerfiles with `docker buildx`, pushed by core (`v0.7.0`) |
| `letsgo-tfplan` | none (companion) | a plan file as `terraform show -json`, or as a markdown summary |

Done: the plugins share core's wire contract and base-name rules (ADR-0023),
and read their config through core's `plugin.LoadConfig` (ADR-0025) on trunk.
Trunk requires a pseudo-version of letsgo trunk (`v0.42.0-rc.5.0.…`), because
`letsgo-docker` needs the `images` hook.

Road to v1:

- Move the `require` to a tagged letsgo (`v0.42.0-rc.6` carries the hook), then
  `v1.0.0` once the core release is out. [PR #5](https://github.com/danielriddell21/letsgo-plugins/pull/5)
  (draft, `release/v1.0.0`) did the `LoadConfig` switch trunk now has, so it
  mostly reduces to that version bump.
- The wire contract (hooks `ldflags`, `archive-layout`, `tap-files`, `images`)
  is frozen by the compatibility promise, so existing pins keep working across
  v1.
- Its own `v1.0.0` follows once the plugins have run against the final core.

### letsgo-action · v1.4.0

Runs letsgo in GitHub Actions ([GitHub-Action](GitHub-Action)).

Done: install a release (`latest`, a tag, or `local` to build from the
checkout), `plan` and `apply` with a saved plan artifact, `plan --format md`
for the job summary, outputs derived from the binary rather than re-derived,
pinned plugin install, tap-token minting, provenance attestation, and a git
identity for `tag` and `promote`. letsgo uses it for its own releases.

Road to v1:

- It is already `v1`; the promise is that `@v1` keeps working with core v1.
  That needs the action to fall back when `letsgo version --json` reports
  something it does not know, which it does.
- [PR #5](https://github.com/danielriddell21/letsgo-action/pull/5) (draft)
  updates the `v0.8.0` examples to `v1.0.0` and explains `latest`: it is the
  newest stable letsgo, and stays on the v1 line because the module path has
  no `/v2`. No behaviour change. It merges after the core release.
- Verify it against `v1.0.0-rc.1` in M11 by releasing letsgo itself through it.
- Land the pending dependency bumps (`cache`, `download-artifact`,
  `upload-artifact`) after that rehearsal, not during it.

### letsgo-vscode · v1.2.2

The editor client, published to the Marketplace and Open VSX
([Editor-Support](Editor-Support)). Everything it knows comes from the binary.

Done: language features through `letsgo lsp` (diagnostics, completion, hover,
formatting, outline), the Explorer module view from `plan --json`, the status
bar, Update pin, Tag next version, the manifest viewer with Verify, palette
commands, a `letsgo` task type with a problem matcher, and feature-gating by
`letsgo version --json` capabilities so an older binary switches features off
instead of breaking.

Road to v1:

- No version bump is needed for core v1; it is already v1 and capability-gated.
- [PR #6](https://github.com/danielriddell21/letsgo-vscode/pull/6) splits
  `extension.ts` and moves plan warnings to LSP diagnostics. It needs letsgo
  `v0.42.0-rc.1` or later and the extension has no capability to gate on, so it
  merges and releases after the core release.
- The open questions below, pinned-version preference and the activity-bar
  icon, are post-v1 unless they turn out to bite.

## Project health

Standing work rather than milestones: letsgo releases itself with the
reproducibility check running on Linux, macOS and Windows on every push, with
lint, CodeQL, SonarCloud, coverage and a mutation-test job in CI. These are why
the v1 gate in M11 can be "verify passes" and not "it looked fine".

## After v1

Not promised, not scheduled, and each must earn its place under the two
commitments below.

- **GitLab and Gitea.** The forge interface exists so a second forge is an
  addition rather than a rewrite, but nothing has been built against it yet.
- **Dashboard 1.0**, once `v0.1.0` has been used.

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
