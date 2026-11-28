# A documentation repair case

Run these commands from the checkout root, in order, in one shell.
Use `python3` and standard shell tools. No install or network is needed.
Expected finding commands exit 1, so do not enable `set -e`.
The outputs below came from running this synthetic case in text mode.

## Generate the workspace

```sh
atlas_case=$(mktemp -d)
sh scripts/demo-workspace "$atlas_case/demo"
atlas_project="$atlas_case/demo/harbor-api"
```

These setup commands emit no output and exit 0. Keep the temporary directory
until you finish. The generator creates four fictional projects. Omit `--git`
so their timestamps come from file modification times.
`--path` builds a fresh index without reading or writing Atlas config or cache.

## Find and repair a broken link

The generator puts `[Missing handoff](docs/missing-handoff.md)` on line 30
of `harbor-api/README.md`, but does not create the target.

```sh
python3 -B atlas.py dangling --path "$atlas_project"
```

Output, exit 1:

```text
harbor-api:README.md:30	[Missing handoff](docs/missing-handoff.md)
```

Create the missing document with a link to the existing guide:

```sh
printf '# Handoff\n\nFollow the [project guide](guides/architecture.md).\n' > "$atlas_project/docs/missing-handoff.md"
```

No output, exit 0. Rerun the same check:

```sh
python3 -B atlas.py dangling --path "$atlas_project"
```

Output, exit 0:

```text
No dangling references.
```

## Find and clear stale documents

The generated `harbor-api/docs/impact.yml` contains JSON rules linking
`src/router.py` to `docs/guides/storage.md` and `src/store.py` to
`docs/guides/access.md`. Both sources are newer than their documents.

```sh
python3 -B atlas.py stale --path "$atlas_project"
```

Output, exit 1:

```text
stale	harbor-api:docs/guides/access.md	src/store.py
stale	harbor-api:docs/guides/storage.md	src/router.py
```

Touch both documents so neither generated rule has an older document:

```sh
touch "$atlas_project/docs/guides/storage.md" "$atlas_project/docs/guides/access.md"
```

No output, exit 0. This changes timestamps only; it does not review the text.

```sh
python3 -B atlas.py stale --path "$atlas_project"
```

Output, exit 0:

```text
No stale files.
```

## Missing input means unavailable

The generated `lantern-ui` project has no `docs/impact.yml`.

```sh
python3 -B atlas.py stale --path "$atlas_case/demo/lantern-ui"
```

Output, exit 0:

```text
unavailable	lantern-ui	impact map absent
```

Exit 0 here does not establish freshness. Staleness could not be checked.

## What this case does not show

All files and relationships are synthetic. There is no semantic validation:
resolving a link does not prove the target is useful, and a newer timestamp
does not prove a document matches its source. This case does not show real
user outcomes, time saved, or who wrote any work.
