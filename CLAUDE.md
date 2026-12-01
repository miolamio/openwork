# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The repo rules live in AGENTS.md and are imported here; this file adds only the commands and the
architecture map. Process guides are OpenCode skills in `.opencode/skills/<name>/SKILL.md`
(`add-a-feature`, `verify-openwork`, `write-a-spec`, `run-tests`, `drive-desktop-cdp`, `open-a-pr`,
`dry-run-a-risky-change`, `fake-model-faults`). Read the skill file when AGENTS.md names one.
CI changes have their own rules in `.github/AGENTS.md`.

@AGENTS.md

## Commands

Toolchain: Node 24.22.1 (`.nvmrc`; TypeScript files run natively with `node`), pnpm 11.4.0.
There is no root `lint` or `test` script and no ESLint; the guardrails are the scripts behind
`pnpm check`.

| Task | Command |
| --- | --- |
| Required PR checks (all, in parallel) | `pnpm check` |
| List the checks / run one | `node scripts/check.mjs --list` / `node scripts/check.mjs <name>` |
| Desktop app (Electron, CDP on 9823) | `pnpm dev` |
| Desktop app from a git worktree (free ports, mock keychain) | `pnpm dev:worktree` |
| UI only (Vite) | `pnpm dev:ui` |
| Den locally (den-api + gateway + den-web) | `pnpm dev:den:mysql`, then `pnpm dev:den` |
| Headless UI on your working tree | `pnpm world up dev-app-web --detach -- --browser` |
| Tear a world down | `pnpm world down <name>` (`pnpm world list` shows held ones) |
| Build the desktop app | `pnpm build` |
| Regenerate the flag registry after adding a flag | `pnpm features:sync` |
| Regenerate OpenAPI + SDK (needs local MySQL) | `pnpm den:contract` |
| New Drizzle migration | `pnpm --filter @openwork-ee/den-db db:generate` |
| E2E journey | `pnpm evals:e2e <slug>` (`--local` or `--daytona`) |

Tests use `node --test`, not vitest (vitest exists only inside `evals/`):

```sh
# one file (Den and gateway packages need the two extra flags)
node --conditions=development --import tsx --test path/to/x.test.ts
# one test by name
node --conditions=development --import tsx --test --test-name-pattern "<name>" path/to/x.test.ts
# one eval spec
pnpm --dir evals exec vitest run --config vitest.config.ts --project pr <file> -t "<name>"
```

Things that are easy to get wrong:

- `pnpm typecheck` covers `@openwork/app` only. The full typecheck is the `typecheck` check inside
  `pnpm check`.
- `pnpm world` takes `--place local|daytona|freestyle`. `--daytona` and `--local` are flags of
  `pnpm evals:e2e`. Arguments after `--` go to the world's own script (`--browser` is one).
- `pnpm evals:e2e --daytona` tests `OPENWORK_EVAL_REF` (default `dev`), not your working tree.
- In `pnpm check`, `api-contract` is skipped without local MySQL and `features` needs `helm`.
- The `code-habits` check rejects new comments, `useEffect`, `any`, `as` casts, non-null `!`,
  suppressions and `console.log`. Each `*-baseline.json` may only shrink; never raise one.
- `db:push` is for disposable databases. Migrations are generated only in `ee/packages/den-db`.
- pnpm refuses packages published less than 3 days ago (`minimumReleaseAge` in
  `pnpm-workspace.yaml`).

## Architecture

Workspaces: `apps/*`, `packages/*`, `ee/apps/*`, `ee/packages/*`. `evals/` is a separate pnpm
workspace. Packages are named `@openwork/<folder>`, or `@openwork-ee/<folder>` under `ee/`
(checked). Everything outside `ee/` is MIT; `ee/` has its own license, and the renderer must not
import into `ee/` by relative path.

### Desktop app

```
Electron main (apps/desktop/electron/main.mjs)
 ├─ renderer: apps/app (React 19 + Vite + Tailwind), IPC via window.__OPENWORK_ELECTRON__
 └─ openwork-server (apps/server), imported in-process from dist/embedded.js, 127.0.0.1
     └─ OpenCode engine: child process per engine-pool, version pinned in constants.json
```

- `apps/server` is plain `node:http` with a fetch-style handler, no framework. It spawns and
  supervises OpenCode (`managed-opencode.ts` for v1, `managed-opencode-v2.ts` for v2) and
  reverse-proxies it per workspace at `/workspace/:id/opencode/*` and `/workspace/:id/opencode2/*`.
- The UI never talks to OpenCode directly. It uses `@opencode-ai/sdk` through the wrapper in
  `apps/app/src/app/lib/opencode.ts`, pointed at the server's proxy, over HTTP and SSE. Loopback
  requests use `fetch`; non-loopback requests go through Electron main over IPC.
- The same `apps/app` bundle is the UI for every deployment (desktop, web, hosted), so it must not
  import Node or Electron APIs; the `app-structure` check enforces this, along with no cross-domain
  imports and no new files in legacy folders.
- UI state: the OpenCode event stream (`react-app/domains/session/sync/session-sync.ts`) feeds a
  Zustand store; server data goes through TanStack Query; workspace and session identity live in
  the URL. Read `apps/app/src/react-app/ARCHITECTURE.md` before structural UI work.
- `@/` is `apps/app/src`. `@/components/ui/*` are the shared primitives; `packages/ui` is shared
  with den-web, landing and workbot.

### Den (`ee/`)

- `den-api` (Hono) is the control plane: Better Auth (organizations, JWT, email OTP, OAuth
  provider) on Drizzle + MySQL, with Redis. It also serves the MCP gateway: OAuth-protected
  streamable-HTTP MCP servers at `/mcp`, `/mcp/agent`, `/mcp/admin` and `/mcp/agent-chat`.
- `den-web` (Next.js) is the org frontend and proxies to den-api. `gateway` is the AI gateway that
  routes provider requests with server-held credentials. `den-gateway` fronts hosted instances.
- `ee/packages/den-db` owns the schema and every migration.
- The desktop app reaches Den through `apps/app/src/app/lib/den.ts` and signs in with a
  desktop-handoff / device-login flow.

### Generated contract

`pnpm den:contract` creates a disposable MySQL database, pushes the schema, snapshots den-api's
OpenAPI to `packages/docs/openapi.json`, and generates `packages/sdk/src/gen/**` from it. Both
outputs are gitignored. The SDK covers the Den API only.

### Feature flags

One file per flag in `packages/features/src/flags/<key>.ts` (the file name is the key);
`pnpm features:sync` regenerates `all-flags.ts`. Resolution order: deployment availability, kill
switch, operator lock (`DEN_FEATURE_*`), member override, org override, everyone. Readers:
`requireFeature()` in den-api, `orgFeatureEnabled` in den-web, `useOrgFeature(name)` in the app
(it fetches from Den; the app does not import `@openwork/features`). Retiring a flag to GA means
deleting its file and every check and adding the key to `RETIRED_FEATURE_KEYS`.

### Worlds

A world is a disposable, reproducible environment described by a recipe in `worlds/*.ts` and run
by `packages/world`. `dev-*` worlds run your working tree, `preview-*` worlds are disposable builds of a commit, and
`live-*` worlds run source against your installed production state.
`worlds/README.md` lists them with their seeds and stages.
