---
name: new-talk
description: Scaffold a new talk directory with README.md and optionally package.json for Slidev
argument-hint: <date-slug> [readme|slidev]
disable-model-invocation: true
allowed-tools: Bash, Write, Read, Glob
---

# New Talk Scaffolder

Create a new talk directory. README.md is always created. When mode is `slidev`, package.json is also created for Slidev builds.

## Arguments

- `$0`: Directory name in `YYYY-MM-DD` or `YYYY-MM-DD-slug` format (required)
- `$1`: Mode — `readme` or `slidev` (optional — if not provided, ask the user)

## Instructions

`$0` must start with a `YYYY-MM-DD` date; its first 10 characters are the date portion. If `$1` is not provided, ask the user whether this is a `readme`-only talk or a `slidev` talk. Create the directory if it doesn't exist.

Match the format and conventions of the most recent existing talk's `README.md` and, for `slidev`, its `package.json`.

### README.md (always created)

Ask the user for:

- `title`: Talk title
- `lang`: `ja` or `en` (default: `ja`)
- `event`: Event name
- `eventLink` (optional): Event URL

Omit optional fields (like `eventLink`) if not provided.

### package.json (only when mode is `slidev`)

Ask the user for:

- `slug`: Short name for the package (e.g. `vimconf`, `findy`). Suggest one based on the directory name.

Use the correct date and slug. The `--base` and `--out` paths use the date portion only, not the full directory name with slug. Use tabs for indentation.

## Validation

- If the directory already has a README.md or package.json and the mode would overwrite it, warn the user and ask before proceeding.
- When mode is `slidev`, ensure `--base` and `--out` in the build script match each other and use the correct date.
