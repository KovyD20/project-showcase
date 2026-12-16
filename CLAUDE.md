# Project Showcase — Claude Code instructions

Self-contained instructions for Claude Code, including cloud sessions that only see this repository.

## Project

A portfolio repository: one `README.md` that presents team projects from a full-stack and DevOps program, solo DevOps
projects and personal tools, with screenshots. HTML inside Markdown (tables, badges). Status: active.
Visibility: **public**.

## Run locally

Nothing to run. Preview `README.md` in a Markdown viewer (GitHub renders the inline HTML).

## Verify

There is no build or test. After a change, check manually:

- every `screenshots/...` path in `README.md` exists in `screenshots/`;
- every relative or `#anchor` link resolves (the top navigation links point to `#codecool-team-projects`,
  `#devops`, `#personal-projects-vibe-coding` and `#how-i-work`);
- every image has an `alt` text;
- external repository links look correct (they are not fetched here).

CI: `.github/workflows/secret-scan.yml` (gitleaks scan of the full history).
If a link cannot be checked in the current environment (e.g. no network), say so instead of claiming it works.

## Layout

- `README.md` — the whole showcase: team projects, smaller projects, DevOps, personal projects, "How I work".
- `screenshots/` — project images referenced by the README (PNG/JPG).
- `.github/workflows/secret-scan.yml` — secret scan.

## Rules

- Language: chat with the user in Hungarian; code, comments, commit messages and committed docs in English.
- Commit only when the user explicitly asks; Conventional Commits. Never force-push, `--no-verify` or
  `git reset --hard` without an explicit request. In a cloud session, work on a branch and open a pull request;
  do not push to `main`.
- Secrets: never read, print or commit `.env` files, keys or service-account files (`.claude/settings.json`
  denies reading them). Cloud sessions get development-only credentials; never ask for production keys.
- After a change: run the Verify commands, report anything that could not run, show `git status` and suggest one
  short Conventional Commit message.

## Project-specific notes

- Public repository: no local file-system paths, no private workspace or private repository names, no personal data
  beyond what the README already publishes (no new names, e-mail addresses or phone numbers).
- Link only to public repositories. Do not add a project whose repository is private or does not exist yet; the
  commented `PLANNED` block in `README.md` stays commented until the project exists.
- Three table rows carry `<!-- STATUS: uncertain, decide before publishing -->` (Weather Capitals, Movie DB Site,
  Billionaire Game). Leave the marker until the owner decides; do not remove those rows or the marker on your own.
- Keep the existing HTML structure and badge style so new entries match the rest of the page.
