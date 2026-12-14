# Repository Guidelines

## Project Structure & Module Organization

Date-stamped folders such as `2024-11-19/` or `2024-08-30/` hold individual Slidev talks; each contains `slides.md`, supporting Vue overrides, and a `public/` asset bucket. Shared tooling and configuration live at the repo root: `scripts/build.ts` orchestrates multi-talk builds and feed generation, `vite.config.ts` holds the shared Slidev markdown setup plus the Vite+ lint, format, test, and pre-commit configuration, `unocss.config.ts` centralises styling rules, and `reuse/` stores reusable content. The build output is written to `dist/` (ignored in VCS) during CI or manual builds.

`reuse/` holds shared slides: self-introductions (`personal.md`, `personal-stackone.md` for StackOne branding, `personal-rork.md`) and `sponsors.md`. Include one in a deck with `src: '../reuse/<file>.md'` in a slide's front matter.

Slide markdown supports GitHub-style cards via `markdown-it-magic-link`; wrap the handle in braces like `{@ryoppippi}` to auto-link and show the avatar. Use this for companies or individuals whenever a GitHub profile is available.

## Build, Test, and Development Commands

The toolchain is [Vite+](https://viteplus.dev) (`vp`) on pnpm; Node.js is pinned through `devEngines` in `package.json`, and `nix develop` provides `vp`. Install dependencies with `vp install`. Use `pnpm run new` to scaffold a fresh talk folder via Slidev. Develop a specific deck with a workspace filter, e.g. `vp run --filter ./2024-11-19 dev` to open the local server. `vp run build` performs a full repo build: it runs every talk’s Slidev build, copies PDFs, and regenerates `dist/talks.json` plus `dist/feed.xml`. Run `vp check` to lint (Oxlint) and check formatting (Oxfmt), and `vp check --fix` to apply fixes; the pre-commit hook runs `vp staged`. Deployments are published through Cloudflare Pages using `vp run deploy` once `dist/` is up to date.

## Coding Style & Naming Conventions

Linting and formatting use Oxlint and Oxfmt through Vite+, configured in the root `vite.config.ts`. Oxfmt does not understand Slidev markdown, so `*.md` files are excluded from formatting; keep slide markdown tidy by hand. Scripts are ESM TypeScript that Node.js runs directly through type stripping, so use only erasable type syntax and import local modules with their `.ts` extension. Use tabs and single quotes (the formatter enforces this). Name new talk directories as `YYYY-MM-DD-*` so workspace filtering remains predictable, and keep slide filenames descriptive if you add additional Markdown entry points.

## Testing Guidelines

`vp test` runs the Vitest suite under `scripts/`, which checks every talk `README.md` front matter against the feed schema; import test APIs from `vite-plus/test`. Before committing, run `vp run --filter ./<talk> build` for the deck you touched, plus `vp run build` to confirm feeds regenerate. When exporting speaker PDFs, prefer `vp run --filter ./<talk> export` so shared scripts can copy artefacts into `dist/` automatically. Attach regenerated PDFs to the relevant talk folder and keep exports under version control as required by the event.

## Commit & Pull Request Guidelines

Commit history follows Conventional Commits (`type(scope): summary`), frequently using `chore(deps)` for maintenance. Keep messages imperative and scoped to a single change. PRs should include: a concise description of the talk or tooling update, links to the event or recording (mirroring frontmatter in `README.md` inside the talk folder), and screenshots or export diffs when visual changes occur. Note the commands you ran (e.g. `vp run build`) so reviewers can reproduce your checks.

## Documentation & Comments

refer https://sli.dev/llms.txt or search for "slidev" in mcp servers such as deepwiki or context7
