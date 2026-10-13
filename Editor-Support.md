# Editor support

```
letsgo lsp [--restricted]
letsgo fmt [file|-]
```

Everything an editor knows about letsgo comes from the letsgo binary on the
machine. There is no second copy of the directive table, the hook list or the
feature catalogue living in an extension, because two copies of a closed set
become two different closed sets on the first release that adds to one of them.

## The language server

`letsgo lsp` speaks stdio JSON-RPC and serves `letsgo.mod`, the global
[`config.mod`](Global-Config) and `.letsgo/*.mod`:

| Request | What it gives |
| --- | --- |
| `publishDiagnostics` | parse and decode errors on every change; plan failures and warnings that point at a line, on save |
| `formatting` | byte-for-byte what `letsgo fmt` produces |
| `completion` | directive names, build targets, hooks, [feature](Features) names, first-party plugins |
| `hover` | a directive's documentation; on a `plugin` line, whether that pin is installed and which targets it supports |
| `documentSymbol` | an outline |
| `codeAction` | fix a misspelt name ("did you mean"), update a plugin pin, install missing pinned plugins, move a legacy plugin config into `.letsgo/`, remove a machine-only directive that belongs in `config.mod` |

Checks that point at a line — a `budget` naming a target that is not built, or a
failed `require` — carry a `file:line:col` position, so they appear as
squiggles on save rather than as text in a terminal. Warnings with a position
do the same, as warning-level diagnostics.

It is a plain LSP server with no client-specific extensions: Neovim's built-in
client gets diagnostics and completion from the same binary VS Code does.

### Restricted mode

`--restricted` parses, decodes, formats and completes, and does nothing else: no
plan, no plugin lookup, no subprocess. It is what an editor starts for a
workspace you have opened but not trusted — a repository you are only reading
should not be able to execute its own pinned plugins through your editor.

## fmt

```sh
letsgo fmt                # format letsgo.mod in place
letsgo fmt path/to.mod    # a named file
letsgo fmt -              # stdin to stdout
```

`-` is what makes an editor's format-on-save work without a temporary file, and
it exits 1 on a parse error rather than emitting something it guessed at.

## Machine-readable output

`--json` is available on `plan`, `verify`, `tag`, `features`, `plugin list`,
`diff` (as `--format json`) and `version`.
Every one carries `schema`, and removing a field bumps it:

```json
{"schema": 1, "...": "..."}
```

That is the contract a tool can build on. The rendered text output is for people
and is not a stable interface.

## The VS Code extension

[`letsgo-vscode`](https://github.com/danielriddell21/letsgo-vscode) is a thin
client over the binary. It needs `letsgo` on `PATH`, or pointed at with
`letsgo.path`.

**A letsgo view** in the Explorer sidebar, one entry per module — a directory
with a `letsgo.mod` — built from `plan --json`: resolved values, gates with
their status, the artifacts a release would produce, features that depart from
their defaults, and plugin pins. The status bar shows the current module's
version and gate-failure count.

**Update pin** — a lightbulb on a `plugin <hook> <command> <version> sha256:...`
line installs that plugin's latest release into the [store](Plugin-Store) and
rewrites the pin.

**Tag next version** — asks letsgo for a proposal (`tag --json`), shows
major/minor/patch with the proposed level first and its reason, tags on your
pick, then offers to push. Pushing the tag is what starts the release in CI; the
extension never publishes one itself.

**Manifests** — a `letsgo.json` gets a Verify lens, and "Reopen Editor With... →
letsgo manifest" shows its artifacts, gates, features and plugins with a Verify
button.

**Commands**, all running the binary on your machine:

| Command | Runs |
| --- | --- |
| Plan with analysis | `letsgo plan --json --analyse` |
| Build snapshot | `letsgo build --snapshot` |
| Rehearse release | `letsgo release --snapshot` |
| Diff releases | `letsgo diff <from> [to]` |
| Install pinned plugins | `letsgo plugin install` |
| Update letsgo | `letsgo update`, after showing what is available and asking |

**Tasks** — a `letsgo` task type with a `$letsgo` problem matcher for
`letsgo.mod:L:C: message` lines:

```json
{ "type": "letsgo", "command": "plan", "args": ["--analyse"], "problemMatcher": "$letsgo" }
```

It runs `plan`, `build`, `verify`, `diff`, `doctor`, `features`, `audit` and
`plugin`, plus `release` only with `--snapshot`.

### Untrusted workspaces

The extension never runs `plan`, tasks or plugins, and starts the server with
`--restricted`. Update pin and Tag next version are not offered.

### Older letsgo

The extension asks the binary what it can do with `letsgo version --json` and
switches off whatever a capability is missing for, naming those features once
rather than erroring repeatedly. It keeps no table of which letsgo release
added what. A binary that predates `version --json` (before 0.41.0), or fails
to answer, is treated as having everything: guessing that a working binary is
too old would only take features away.

| feature | capability |
| --- | --- |
| module panel and status bar | `plan-json` |
| Tag and Verify | `tag-json` |
| Install pinned plugins | `plugin-install` |
| language features | `lsp` |
| Update pin | `update-pin` |
| did-you-mean quick fix | `did-you-mean` |

Tag next version pushes the tag through the same hardened git lookup letsgo
uses, and reads the ref to push from `tag --json --yes` rather than guessing it.

The extension publishes no releases and stores no tokens.
