---
name: add-event-url
description: Fetch event info from a URL using agent-browser and add/update the talk README.md
argument-hint: <url> [directory]
allowed-tools: Bash, Write, Read, Edit, Glob, AskUserQuestion
---

# Add Event URL

Open a given URL with agent-browser, extract event information, and create or update a talk's README.md.

## Arguments

- `$0`: URL to fetch event information from (required)
- `$1`: Talk directory name in `YYYY-MM-DD` format (optional — if not provided, infer from the page or ask the user)

## Instructions

Open the URL with agent-browser (binary at `/Users/ryoppippi/.config/claude/skills/agent-browser/agent-browser`) and extract the event title, date, organiser/group name, canonical event URL (connpass, etc.), and any article or recording links. Close the browser session when done.

```bash
./agent-browser open "$URL" && ./agent-browser wait --load networkidle && ./agent-browser snapshot -i
./agent-browser close
```

If `$1` is not provided, infer the date from the event info and look for a matching existing directory; if ambiguous, ask the user which directory to use or whether to create a new one. If the URL points to an article or report rather than an event page, find the matching talk directory by date or title and add it as `article`.

If README.md exists, update or add the relevant fields. Otherwise create one in the format of a recent existing talk's README.md. Frontmatter fields, as appropriate:

- `title`: Talk title
- `date`: Event date in `YYYY-MM-DD` format
- `lang`: `ja` or `en`
- `event`: Event name / organiser
- `eventLink`: Event page URL
- `article`: Article or report URL (if applicable)
- `videoLink`: Recording URL (if applicable)

## Validation

- Confirm with the user before creating a new directory
- If updating an existing README.md, show what will be changed before applying
- Do not overwrite existing fields unless the user explicitly asks
