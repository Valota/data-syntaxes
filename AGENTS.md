# CLAUDE.md

## What this repo is

Valota's public **data syntaxes**: one JSON Schema (draft-07) per Valotalive data
source / app, describing the shape of the data a source produces and a display
consumes. There is no application code here — the only executable is
`transferDataSyntax.php`. Nothing is built, bundled, or tested; the schemas are
consumed directly from `raw.githubusercontent.com` by other Valota systems.

## Layout

One directory per syntax, named in kebab-case, containing:

- `<name>/<name>.json` — the schema (file name always matches the directory)
- `<name>/README.md` — optional, usually a one-liner pointing back at this repo

Add a new syntax by creating that directory pair; there is no index or registry
file to update.

## Schema conventions

Every schema starts with the same three keys:

```json
"$id": "https://raw.githubusercontent.com/Valota/data-syntaxes/refs/heads/master/<name>/<name>.json",
"$schema": "http://json-schema.org/draft-07/schema#",
"description": "<Title Case Name> data syntax for Valotalive"
```

`$id` history matters when editing existing files — do not "normalise" it:

- Older syntaxes point at per-syntax repos pinned to a tag, e.g.
  `.../Valota/data-syntax-weather/v1.0.0/weather.json`. Those repos are the
  published location; bump the version segment only when the syntax is
  re-published there.
- Newer ones live in this repo and point at `master` (either
  `data-syntaxes/master/...` or `data-syntaxes/refs/heads/master/...`, both in
  use). Keep whichever form the file already has.
- Slashes are escaped (`https:\/\/`) in most files, unescaped in some. Match the
  file you are editing rather than reformatting it.

Field documentation uses `title` for the short label and `description` for the
longer explanation of when a value is present and what a display should do with
it — see `linkedin2/linkedin2.json` for the fullest example of the intended
style. Nullable fields are typed as `"type": ["string", "null"]`, not with a
separate nullable flag.

Several app syntaxes are deliberate stubs — an `options` (and sometimes
`syntax`, `tasks`) object with empty `properties` — because the real shape is
defined by the app rather than here (`questionnaire`, `todo`).
Leave them as stubs unless asked to fill them in.

`open-dock` was one of those stubs and is now fully specified. Its `options`
object stays, carrying the source's own display configuration, while
`warehouse`, `docks` and `appointments` are the real contract. The `status`,
`type` and `direction` enums are Open Dock's own values verbatim — do not
re-case them. Timestamps are unix seconds, and each appointment also carries
`startDate`/`startTime`/`endTime` preformatted in the facility's timezone so a
display never converts zones itself.

Indentation is inconsistent across files (tabs, 2-space, 4-space, mixed).
Follow the surrounding file; never reindent a whole schema as a side effect of
an edit.

## Fake data

Test data is generated with
[json-schema-faker](https://www.npmjs.com/package/json-schema-faker) outside
this repo, so schemas may carry generator keywords alongside the standard ones:

- `"faker"` — [faker](https://www.npmjs.com/package/@faker-js/faker), as a
  string (`"lorem.url"`) or a single-key object of method → args
  (`{"datatype.hexaDecimal": [32]}`)
- `"chance"` — [chance](https://www.npmjs.com/package/chance)
- `"vlt"` — Valota's own [vlt-data-faker](https://github.com/Valota/data-faker-ts),
  e.g. `{"formattedDateWithinFromNow": [-2, 14, "d", "X"]}`

Preserve these when editing; add them to new fields where neighbouring fields
have them.

## transferDataSyntax.php

Converts a legacy internal `vType` syntax description into a draft-07 schema.
Used only when porting an old syntax, not part of any routine workflow.

```
php transferDataSyntax.php input.json [output-name [version-tag]]
```

With no output name it prints to stdout; otherwise it writes `<output-name>.json`
and sets `$id` to the per-syntax-repo URL at `[version-tag]` (default `v1.0.0`).
It prints `Processing missing for <vType> !!` for `vType`s it does not know.

## Commits

`feat: <what>, <ticket>` / `fix: <what>, <ticket>`, where the ticket is a
Jira key (`PM-1068`) or `#1` for general repo work.
