# Markdown Atlas

Markdown Atlas is an Omarchy plugin that maps the Markdown files in folders you
register. It shows which files link to which, files nothing links to, broken
links, docs older than the code they describe, and the approximate size of
the instruction files each AI coding agent loads when a session starts
(`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, Copilot, Cursor, Windsurf and Cline
rules). It never edits, moves or renames a
file.

## Try the CLI from a checkout

From the checkout root, run this synthetic fixture with `python3` and `git`.
The CLI uses only the Python standard library and needs no Omarchy desktop:

```sh
python3 -B atlas.py dangling --path "tests/fixtures/cli/root with spaces"
```

Sample finding (exit status 1):

```text
root with spaces:docs/guide.md:5	[Missing document](missing.md)
```

Replace the fixture path with your project directory. `--path` indexes fresh without
reading or writing Atlas state. In text mode, `dangling` exits 0 with no findings,
1 with findings, 2 for malformed arguments, or 3 for an error. With `--json`, a written
reply exits 0; inspect its `ok` field. See [Command line](#command-line).

Follow the [documentation repair case](docs/repair-case.md) to fix a generated broken link and clear stale findings.

> **Definitions and limits.** Orphans have no inbound references; readmes, instructions
> and logs are exempt. Dangling references have unresolved targets. A doc is stale when
> the newest source matched by its `docs/impact.yml` rule is newer than the doc.
> The map must be JSON; missing or invalid maps make staleness unavailable. Dates come
> from Git commits or filesystem modification times; mixed time sources are unavailable.
> Instruction tokens are estimated as bytes ÷ 4, not a tokenizer count or a bill.
> Indexing is read-only and does not validate a document's meaning.
> See the [definitions](docs/contract.md#definitions) and [impact map example](#stale-files).

Markdown Atlas has three parts that share one index:

- a bar widget whose popup holds search, roots, findings and file facts;
- a reader and map in the browser, opened as an Omarchy web app, following
  the active Omarchy theme;
- the `atlas` command line, for you, your agents and CI.

![Filament whole map in Tokyo Night, showing Markdown files and their references](docs/assets/whole-map.png)

![The same map view in the light Catppuccin Latte theme](docs/assets/light.png)

![Reader showing a Markdown document and a red recency pill](docs/assets/reader.png)

![Neighbourhood map showing a document and its direct references](docs/assets/neighbourhood.png)

![Contact sheet of the map in all 22 Omarchy themes](docs/assets/themes.png)

Markdown Atlas follows every Omarchy theme live; the theme tests and `scripts/theme-shots`
exercise the browser views.

## Requirements

- Omarchy with its shell plugins (`omarchy plugin add`, the bar and the
  `qs.Ui` / `qs.Commons` panel API).
- `python3` and `git`. Markdown Atlas uses only the Python standard library.
- A Chromium-based default browser for the reader, which Omarchy opens as a
  web app (`omarchy-launch-or-focus-webapp`).

All of these ship with Omarchy. Nothing else is installed: the reader's
libraries are pinned files in `reader/vendor/`.

## Install

```sh
omarchy plugin add https://github.com/broken-branch/omarchy-atlas.git --enable
mkdir -p ~/.local/bin
ln -s ~/.config/omarchy/plugins/io.github.broken-branch.atlas/bin/atlas ~/.local/bin/atlas
```

The link puts `atlas` on your `PATH`. Without it, call the command by its
full path: `~/.config/omarchy/plugins/io.github.broken-branch.atlas/bin/atlas`.

The Markdown Atlas mark appears in the bar, and the plugin's service starts the
reader's server on `127.0.0.1:4137`. Update with
`omarchy plugin update io.github.broken-branch.atlas`. If an open shell still
shows the old popup after an update, run `omarchy restart shell` once.

## First root

Nothing is indexed until you add a root, a folder Markdown Atlas may read:

```sh
atlas root-add ~/Projects
atlas index
```

A root can be one project, a whole projects folder, a drive's mount point or
`/`. `--name NAME` gives it a different name; two roots with the same folder
name need one. The popup's Roots page adds the same three ways: Whole system,
A drive, or A path. `atlas roots` lists them and `atlas root-remove NAME`
removes one; removing a root never touches its files.

In a git repository Markdown Atlas lists files with `git ls-files`, so the project's
own ignore rules apply, and dates files from one Git history pass per root.
Outside git it walks the folder, skips `node_modules`, `.venv`, `build` and similar
directories, and uses the file's modification time.

## Using Markdown Atlas

**Popup.** Click the Markdown Atlas mark in the bar, or run
`omarchy-shell io.github.broken-branch.atlas toggle` (also `open` and
`close`). The popup shows the roots, the findings (orphan files, dangling
references, stale files), Recently edited, All files and the map. Pick a file to see its
facts: kind, date, references in and out. Markdown Atlas sets no key binding; to add
one, bind that command in `~/.config/hypr/bindings.lua`. Right-clicking the
mark opens the selected file in the reader.

**Reader.** Opens a document with headings, tables, task lists, highlighted
code, Mermaid diagrams shown as source, an outline and a backlinks footer. The header has
Back, Forward and Files; Previous file and Next file walk the list you opened the
document from; Edit opens it in the Omarchy default editor. The reader
reloads when a file changes and restyles when the theme changes. Indexed
references in document text are links in the reader; impact relationships
from `docs/impact.yml` appear in facts and the map.

**Map.** Neighbourhood shows one document with the files it links to and the
files that link to it. Whole map shows every file as a node and every
reference as a line, coloured by kind and grouped by root. Hover to isolate a
file's links, drag to pan, scroll to zoom, search to fly to a file, click to
select it, double-click or Enter to read it. Orphans sit at the edge, broken
link targets are hollow, and stale files carry a yellow tick. Log files are
hidden until you turn them on in the Kinds filter.

The reader and map mark files open in an editor or modified within 30 minutes
in red; files modified within 24 hours are orange. The map shows counts for
both and has a Recent filter. The popup's Recently edited list includes open
files regardless of their modification age. Editor detection has limits;
see the [recency rule](docs/contract.md#definitions).

From the command line, `atlas show --root NAME --path REL` opens a file in
the reader and `--map` opens it in the whole map.

### Keys

Keys never act while you type in a search field or other text entry.

| Key | Popup | Reader | Whole map |
| --- | --- | --- | --- |
| `/` | Search paths, titles and content | Find in document | Search and fly to a file |
| `j` / `k`, Down / Up | Next / previous row | Scroll, or next / previous row in a list | Next / previous file |
| `l` / Right | Open a file's facts | Activate the focused link or row | Read the selected file |
| Enter | Read the file | Activate the focused control or link | Read the selected file |
| Backspace / `h` / Left | Previous page | Back | Back |
| Esc | Clear search, then close the popup | Clear search, close an overlay | Clear search, clear the selection |
| `o` | Read the file | Files picker | Files picker |
| `n` | — | Neighbourhood | Whole map, from a neighbourhood |
| `m` | Whole map at the file | Whole map at the file | Centre the current target |
| `e` | Edit the file | Edit the file | Edit the selected file |
| `d` | File facts | Details | Details |
| `t` | — | Outline | — |
| `b` | — | Backlinks | — |
| `r` | Re-index | Refresh | Refresh |
| `f` | — | Fit the neighbourhood graph | Fit to view |
| `0` | — | — | Back to the last `atlas show` target |
| `v` | — | Neighbourhood labels on / off | Labels on / off |
| `c` | — | — | Hide / show the controls |
| `z` | — | Hide / show the top bar | Hide / show the top bar |
| `+` / `-` | — | Zoom the neighbourhood graph | Zoom |
| Alt+Left / Alt+Right | — | Browser back / forward | Browser back / forward |

Right-click a node in the map to hold it in place or release it.
The visible handle restores a hidden top bar.

## Command line

`atlas --help` lists every command. The ones you use most:

| Command | Reports |
| --- | --- |
| `atlas orphans` | Files nothing refers to. Readmes, agent instruction files and logs are entry points and are left out; `--all` lists them separately. |
| `atlas dangling` | Markdown links, `[[wikilinks]]` and `@path` imports whose target does not exist. |
| `atlas stale` | Docs whose sources changed after the doc did (see [Stale files](#stale-files)). |
| `atlas cost` | Approximate size of the instruction files an agent loads for each root. |
| `atlas search QUERY` | Paths, titles and lines that contain QUERY. |
| `atlas files`, `atlas file` | The indexed files, or one file's facts and content. |

Each collection command takes `--root NAME` for one registered root, or
`--path DIR` to index a directory on the spot without reading or writing any
Markdown Atlas state. Kinds (instructions, readmes, plans, logs and others) colour the
map; `atlas kinds` lists them and `atlas kind-set` adds or changes one.
`--json` gives programs one JSON object per call; the shapes are
in [docs/contract.md](docs/contract.md).

Report commands read the saved index and re-index first when it is older
than 2 s; `--path` always indexes fresh.

Exit codes in text mode:

| Code | Meaning |
| --- | --- |
| 0 | No findings, or a report command succeeded |
| 1 | `orphans`, `dangling` or `stale` found something |
| 2 | Malformed arguments |
| 3 | An error, such as no roots, a missing root or an unreadable file |

With `--json`, a written reply exits 0 whether it holds data or an error;
read its `ok` field. `stale` exits 0 when a root has no impact map and
prints an `unavailable` line for it instead.

### In CI

Markdown Atlas needs only `python3` and `git`, so it runs in your own repository's CI
without Omarchy. A GitHub Actions job:

```yaml
jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: git clone --depth 1 https://github.com/broken-branch/omarchy-atlas.git "$RUNNER_TEMP/atlas"
      - run: python3 -B "$RUNNER_TEMP/atlas/atlas.py" dangling --path .
      - run: python3 -B "$RUNNER_TEMP/atlas/atlas.py" stale --path .
```

Run it from your repository's root; `--path .` indexes that checkout.
`fetch-depth: 0` gives Markdown Atlas each file's real last-commit time, which `stale`
compares. There is no exclude option, so `orphans` also reports test
fixtures and other Markdown that is not meant to be linked; choose the
checks that fit your repository.

## Stale files

Example `docs/impact.yml` at the root of a project:

```json
{
  "rules": [
    {"source": ["src/**"], "docs": ["docs/guide.md"]},
    {"source": ["lib/**", "cli.py"], "docs": ["docs/cli.md", "README.md"]}
  ]
}
```

Each rule pairs `source` globs with the `docs` globs that describe them,
relative to the project root. Markdown Atlas never guesses a dependency.

## Instruction cost

`atlas cost` estimates, per root and per agent, what a session loads before
you type anything, so you can see which instruction files are worth
trimming. An agent gets a row when it has at least one startup file; files
in your home folder alone are enough:

| Agent | Loaded at startup |
| --- | --- |
| Claude Code | `CLAUDE.md`, `.claude/CLAUDE.md`, `CLAUDE.local.md`, `.claude/rules/**/*.md` without a `paths` key, `~/.claude/CLAUDE.md`, the first 200 lines of the project's auto memory `MEMORY.md`, and every `@path` they import |
| Codex | `AGENTS.md`, `~/.codex/AGENTS.md` |
| Gemini CLI | `GEMINI.md`, `~/.gemini/GEMINI.md`, and their `@path` imports |
| GitHub Copilot | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` without an `applyTo` key |
| Cursor | `.cursor/rules/*.mdc` with `alwaysApply: true`, `.cursorrules` |
| Windsurf | `.windsurf/rules/*.md`, `.windsurfrules` |
| Cline | `.clinerules` (a file or a directory) |

Claude Code counts `AGENTS.md` only when a startup file imports it with
`@AGENTS.md`. Claude rules with `paths` and Copilot instructions with
`applyTo` are referenced files, loaded for matching work rather than at
startup; see the [cost table](docs/contract.md#definitions).

Each row leads with the startup total and lists the startup files largest
first. A second, separate figure counts what those files only mention, plus
nested instruction files and Claude skills, agents and commands: an agent
reads those when it needs them, so they are not added to the startup total.
A file several agents read appears in each of their rows. Markdown Atlas
calls no model and needs no account.

## What Markdown Atlas reads and writes

- **Roots, read-only.** Markdown Atlas indexes files only inside the roots you
  register, and follows `@path` imports only inside those roots and your
  home folder. The cost report also reads the agent files listed below.
  Files that look like credentials (`.env`, keys and similar) are never
  indexed or served.
- **Its own state.** `~/.config/omarchy-atlas/config.json` holds your roots
  and kinds; `~/.cache/omarchy-atlas/index.json` holds the index. Markdown Atlas
  also keeps an owner-only server credential and short-lived browser launch
  files in these Atlas directories. It writes nothing into a project or the
  plugin folder.
- **Agent files for cost.** `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`,
  `~/.gemini/GEMINI.md` and `~/.claude/projects/*/memory/MEMORY.md`, read
  only for `atlas cost`.
- **Theme.** The current Omarchy `colors.toml` and `shell.toml`, and
  `hyprctl` for corner rounding, so the reader matches the desktop.
- **Server.** `127.0.0.1:4137`, local only, no accounts. It serves the reader
  and files inside registered roots after checking the owner-only credential
  or a port-bound browser token started by `atlas show`.
- **No network.** No requests beyond `127.0.0.1`, no telemetry, no model
  calls.

## Troubleshooting

- **The reader says it cannot load.** The server is not running. Check that
  the plugin is enabled (`omarchy plugin list`); from a plain checkout, run
  `python3 -B atlas.py serve`. The service restarts the server 2 s after it
  exits, backing off to 30 s after five exits in a minute.
- **Port 4137 is taken.** The server exits with a one-line reason in the
  shell's log and the service keeps retrying. Stop the other program on that
  port (`ss -ltnp 'sport = :4137'` names it); Markdown Atlas starts on the next retry.
- **A root moved or was deleted.** The other roots keep working; every
  command lists the missing one as `unavailable NAME root missing`, and
  `--root NAME` for it replies `invalid_root`. Restore the directory, or run
  `atlas root-remove NAME` and add the new location.
- **A file is missing from the index.** In a git repository, check that git
  tracks it or would add it (`git status`); ignored files are left out.

## Removal

```sh
omarchy plugin remove io.github.broken-branch.atlas
rm -rf ~/.config/omarchy-atlas ~/.cache/omarchy-atlas
rm ~/.local/bin/atlas
```

The first line removes the plugin and stops its server. The second removes
your roots and the index; the third removes the link, if you made one.

## Development

Try Markdown Atlas on a demo workspace: run `sh scripts/demo-workspace OUT-DIR` and add the four generated projects as roots.

The [check script](scripts/check) runs portable Python and Node test suites, syntax,
manifest and vendored-library checks; it needs `python3`, `git` and Node.js.
Native QML lint/format and plugin validation need Omarchy tools and shell sources;
missing tools are reported as unavailable, or fail the gate with `ATLAS_DESKTOP_CI=1`.
The [workflow](.github/workflows/check.yml) configures Ubuntu for public CI and an Omarchy
runner for private CI, without pinning Python or Node versions. Desktop UI, live themes
and scaling still need human checks; see [Contributing](CONTRIBUTING.md#checks).

## Documentation

- [Documentation index](docs/index.md): every document below in one list.
- [Using Markdown Atlas](docs/features.md): the flow from first root to the map.
- [Documentation repair case](docs/repair-case.md): reproduce findings and repairs in a generated workspace.
- [CLI, index and server reference](docs/contract.md): commands, JSON
  shapes, HTTP routes, and the exact definitions of orphan, dangling, stale
  and cost.
- [Stack](docs/stack.md): how Markdown Atlas is built and why.
- [Contributing](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE). The reader's bundled libraries keep their own
licences; see [reader/vendor/NOTICE](reader/vendor/NOTICE).
