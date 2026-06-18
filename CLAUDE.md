# Project Rules

> This is a **starter `CLAUDE.md`** for a monorepo where you build many small projects with an AI coding agent. Drop it in your repo root, edit the `<placeholders>`, delete what you don't need. The agent reads this file automatically every session and treats it as standing instructions.

## Working style

- Answer in `<your language>`.
- I build software with an AI agent and understand `<your level — e.g. architecture, Docker, APIs, databases>`. Explain only new or unfamiliar concepts, not basics.
- `<any domain vocabulary the agent can use freely>`.

## Memory Maintenance

- If you notice a stale or wrong entry in memory/notes while working — fix it immediately.
- Don't record code patterns, architecture, file paths, or project structure — derive them from the code.
- Keep any notes compact.

## Repo Hygiene

- **Never create files in the repo root.** The only allowed root file is `CLAUDE.md`.
- Plans and specs live in `docs/plans/` and `docs/specs/`.

## Project Structure

Each project lives in its own folder under `projects/`.

### Project Types

Determine the type at project creation and record it in `README.md`.

| Type | Description | Example |
|------|-------------|---------|
| **web** | Frontend app with HTML/CSS/JS | a landing page |
| **app** | Fullstack app with backend, Docker, deploy | a finance tracker |
| **code** | CLI, library, scripts | a Google API CLI |
| **research** | Research, strategy, analysis — markdown artifacts | a market analysis |

### Example structures

**web:**
```
projects/{name}/
  README.md
  index.html
  style.css
  script.js
  data/              # constants, generated content as JS files
```

**code:**
```
projects/{name}/
  README.md
  setup.py / package.json
  {module}/          # main code
  scripts/           # helper scripts
```

**research:**
```
projects/{name}/
  README.md
  {subject-1}/       # subject folder (e.g. markets/, competitors/)
  {subject-2}/       # subject folder (e.g. website-audit/, ads/)
```

### Rules

1. **Unique slug** — every project gets a unique, URL-friendly slug: `projects/{project-name}/`.
2. **README.md** — every project must have one with: Type, Title, Description, Features, Structure. Update it when adding features.
3. **Independence** — each project is built from scratch. Do not copy or base it on another project.
4. **Nested CLAUDE.md** — a large project may have its own `CLAUDE.md` with project-specific rules.

### File Organization Principles

1. **Group by subject, not chronology** — `competitors/`, not `phase-2/`.
2. **Flat folder = bad sign** — if a folder has 5+ files without subfolders, restructure it. Exception: raw data and assets (e.g. `ads/raw/`).
3. **Folder name must be self-explanatory** — `markets/`, `website-audit/`, not `data/`, `misc/`, `phase-3/`.
4. **Don't duplicate dates in filenames** — git keeps history. Only add a date when it's part of the content (e.g. `market-2024-2025.md`).
5. **README as project map** — project type, current status, and where to find what.

## Git Workflow

One remote: `origin`. Commit and push by project type.

| Project type | Commit to | Push |
|--------------|-----------|------|
| **research** | `main` | Right after committing |
| **web** / **app** / **code** | feature branch | Only on explicit command ("push") |

Branch naming: `{type}/{project}/{description}` — e.g. `feat/finance-app/ask-feature`, `fix/google-cli/token-refresh`.

**Rules:**
1. Never force-push to `main`.
2. Before a new branch — make sure `main` is up to date (`git pull origin main`) and the name follows the convention.
3. Don't leave work uncommitted at the end of a session.

## Secrets Management

- **NEVER** paste, type, or ask for secrets (API tokens, passwords, keys) in chat.
- Keep secrets in a secrets manager or a local `.env` that is **git-ignored** — never commit `.env`, `token.json`, `credentials.json`.
- To use a secret in a command, read it from the manager/env and pipe it silently — never print it to output.
- If a config file needs a secret, fill it in manually rather than having the agent echo it.
