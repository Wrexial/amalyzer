# AGENTS.md

Guidance for coding agents working in this repo.

## Project

**Amalyzer** — a Warcraft Logs window damage analyzer for Augmentation Evokers
(Prescience / Shifting Sands planning). Zero runtime dependencies; TypeScript
sources run directly on Node's type stripping.

- `src/wcl/` — auth, GraphQL client, queries, report metadata, filters, rankings
- `src/analysis/` — window building, damage aggregation, ranking, phases
- `src/cli.ts` — CLI (`token`, `meta`, `damage`, `rankings`)
- `src/server.ts` + `src/api.ts` — local/Netlify API handler (`/api/login`, `/api/meta`, `/api/damage`)
- `public/index.html` — single-file browser UI (no framework, no bundler)
- `netlify/functions/api.ts` — Netlify wrapper around `src/api.ts`
- `tests/` — `node:test` unit tests, no network access
- `.reference/augmentator3001/` — original implementation, read-only, gitignored

`README.md` documents the full pipeline and WCL semantics; keep it in sync when
behaviour changes. The API result shape (`AnalyzeResult`) is shared with the
browser cache, so bump the cache prefix in `public/index.html` if it changes.

## Commands

```bash
npm test            # unit tests (no network)
npm run typecheck   # tsc --noEmit; also what `npm run build` runs
npm run cli -- damage <report> --fight last --slots 4
npm run serve       # local server on 127.0.0.1:3000
npm run dev         # netlify dev on :8888
```

Requires Node >= 22.6. There is no build step locally: imports must keep the
`.ts` extension (`allowImportingTsExtensions`), `module: NodeNext`, and
`verbatimModuleSyntax` (use `import type` for types).

## Conventions

- **No runtime dependencies.** Stick to Node built-ins and the standard library.
  Don't add npm packages unless explicitly requested.
- `tsconfig` is strict with `noUncheckedIndexedAccess`: non-null assertions /
  guards are expected where index access is used.
- Comments/UI/docs in English. Keep changes focused; match existing style
  (single quotes, semicolons, 2-space indent).
- Pure analysis functions live in `src/analysis/` and must stay free of I/O so
  they remain unit-testable. WCL access belongs in `src/wcl/`.
- New behaviour in analysis/window/rank logic should come with a test in
  `tests/`. Run `npm test` and `npm run typecheck` before finishing.
- Never commit secrets or `.env`; WCL credentials travel in request headers and
  `sessionStorage`, never server-side storage.

## WCL / API gotchas

- `table`, `playerDetails`, and `encounterRankings` return GraphQL **JSON
  scalars**: select them with no sub-selection/braces.
- Report times are relative to report start; `table` window timestamps are
  absolute report time (`fight.startTime + offset`); `endTime` is inclusive
  (subtract 1).
- Actor ids may come back as strings from some endpoints — normalise with
  `Number(...)` before joining.
- `playerDetails` requires explicit `endTime: 2147483647`.
- GraphQL cannot alias from variables: query builders inline window timestamps
  and use variables only for report code/fight id/filter.
- Rate limits are point-based; `WCLClient` handles 401 refresh, 429 retry with
  `Retry-After`, and optional min request interval.
- Pet damage is credited to owners via `masterData.actors[].petOwner`; pet buff
  applications are ignored.
- Prescience/Shifting Sands modes are single-fight only; "all fights" is only
  allowed in `fixed` window mode.
- WCL server cache (in `src/wcl/client.ts`) is scoped by client id/token and
  bounded; browser cache lives in `localStorage` with a versioned prefix.

## Auto-commit & push to GitHub

- After completing any task or change in this repo, automatically commit your work and push it to GitHub (`origin`, current branch, normally `main`).
- Before committing, run the relevant tests/build/lint checks (see above) and make sure they pass.
- Stage only the files you changed. Never commit ignored/generated output, `.env*` or secrets.
- Use a clear, concise commit message describing the change.
- If the push fails (credentials, network, rejected branch), leave the commit in place and report the failure so the user can resolve it.
