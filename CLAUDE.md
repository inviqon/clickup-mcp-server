<!--
Instructions for coding agents. Claude Code loads this file into every
session; HTML comments are stripped first. Keep it under 200 lines and only
write what an agent cannot find in the code. docs/RELIABILITY.md is imported
at the end because its nine rules apply to every tool; README.md,
CONTRIBUTING.md and docs/ARCHITECTURE.md are named, not imported.
Personal notes: CLAUDE.local.md. Structure and reasons: inviqon/create
docs/claude-md-best-practices.md.
-->

# @inviqon/clickup-mcp-server

An MCP server for ClickUp (stdio and Streamable HTTP) that agents use to
read and change tasks, time entries, comments, docs and the workspace
structure. Built so an agent cannot misread the result: zod-parsed
responses, explicit empty results, announced truncation, ids never guessed.

## Rules

- npm, not pnpm: the lockfile is `package-lock.json`.
- Never print, log, commit or paste a secret: `CLICKUP_API_KEY` (`pk_...`)
  lives only in `.env` or the MCP client config. Do not read `.env`;
  `.env.example` lists the keys. Tests run against MSW mocks, never the real
  ClickUp API.
- Never call the real ClickUp API from tests or scripts without explicit
  approval, and never in `admin` mode: it can delete spaces, lists and tasks.
- Nothing under `src/` writes to stdout (`console.log` is forbidden and
  tested): stdout is the stdio transport's protocol channel. Use
  `console.error`.
- Never hand-edit `docs/TOOLS.md`; `npm run docs:tools` writes it and a test
  fails on drift.
- Destructive tools exist only in `admin` mode and require a `confirm_name`
  checked against a freshly fetched name (pattern in
  `src/tools/structure.ts`).
- Never push to `main` and never merge a pull request. Work on a branch and
  open a pull request; CI must be green.

## Architecture

- `src/core/`: context, tool registry and mode filter, config, errors,
  dates, cache, rate limiter.
- `src/clickup/`: `client.ts` (auth, retry, 429 backoff, zod-parsed
  responses), `endpoints/` per resource, `schemas.ts` for API responses.
- `src/tools/`: one file per category, `clickup_<verb>_<noun>` tools;
  `index.ts` exports `ALL_TOOLS`.
- `src/format/`: typed object to compact markdown, one renderer per shape.
- `src/bin/stdio.ts`, `src/bin/http.ts`: the two transports; no module-level
  mutable state, one context per request over HTTP.
- Layering: `tools/` calls `clickup/endpoints/` and `format/`, never
  `clickup/client.ts`. Why each decision: `docs/ARCHITECTURE.md`.

## Commands

- `npm install` (Node 24).
- Check your work, as CI does: `npm run typecheck` (src, scripts and tests),
  `npm run coverage` (thresholds 80/75/80/80 on `src/`), `npm run build`,
  `npm run docs:tools && git diff --exit-code docs/TOOLS.md`.
- One test file: `npx vitest run tests/<path>.test.ts`.
- Try it: `npm run inspect` (MCP Inspector on the stdio build).

## Conventions

- Test first: the failing test before the implementation. Every reliability
  rule has at least one test enforcing it.
- A new tool: follow "Adding a tool" in `CONTRIBUTING.md` (schema, handler,
  `render`, MSW handler tests, `render` test, `docs:tools`). Descriptions
  over 80 characters with "Example" or "Use ", enforced by
  `tests/docs.test.ts`.
- ESM, strict TypeScript, no `any` in application code.
- Plain ASCII in prose and commit messages: no em dashes, en dashes or smart
  quotes.
- Commits: Conventional Commits in English. Branches: `<user>/<type>/<topic>`.

## Release and deploy

- Not published to any registry and not deployed (version 0.1.0). Users run
  it from source (`npm run build`, then `npm link` or the `dist/src/bin`
  path). There is no release workflow; do not add a `publishConfig` or tags
  without Tiemo.

## Pitfalls

- The HTTP transport binds to `127.0.0.1` by default. Binding elsewhere is a
  security decision (`SECURITY.md`), not a convenience change.
- A response without an item list (one task, one doc page) cannot be
  truncated and is returned whole, even over `CLICKUP_MAX_RESPONSE_CHARS`.

## References

- `README.md`: configuration table, transports, tool surface, examples.
- `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `SECURITY.md`, `docs/TOOLS.md`.
- `evals/`: the agent evaluation template.

@docs/RELIABILITY.md
