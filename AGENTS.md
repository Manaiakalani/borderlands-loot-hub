# AGENTS.md

## What this is

Borderlands SHiFT Vault: React 19 + TypeScript + Vite 8 SPA aggregating SHiFT codes for all Borderlands games. Tailwind 3, shadcn/ui-style components, vitest unit tests + Playwright e2e. Node >= 18; CI uses Node 22.

## Commands

```bash
npm install
npm run dev              # Vite dev server (http://localhost:5173)
npm run build            # vite build (base path defaults to /borderlands-loot-hub/)
npm run lint             # eslint .
npx tsc -b --noEmit      # typecheck (no dedicated script; CI runs this)
npm test                 # vitest run (src/test/)
npm run test:e2e         # Playwright
npm run audit:ci         # fail on untriaged production npm audit advisories
```

## CI / Deploy

- `ci.yml` (PRs): `npx tsc -b --noEmit`, lint, vitest, `audit:ci`, build, Playwright.
- `deploy-pages.yml` (push to main): same checks, then deploy to **GitHub Pages** (`VITE_BASE_PATH=/borderlands-loot-hub/`).
- `fetch-reddit-codes.yml`: daily 09:00 UTC on main — `node scripts/fetch-reddit-codes.mjs` opens a **review PR** (codes are never pushed straight to main; only a merge publishes them).

## Architecture & pitfalls

- Code data lives in `src/data/shiftCodes.ts`; caching/fetch config in `src/config/dataConfig.ts`; main data hook `src/hooks/useShiftCodes.ts` (7-day cache). Reddit is the only automated source; MentalMars is a manual import (`scripts/import-from-mentalmars.mjs`), expiry pruning via `scripts/prune-expired-codes.mjs`.
- Codes are **discovered, never redemption-tested** — nothing may claim to be "verified"; always point users at the official SHiFT site.
- `src/test/` has content-accuracy and theme tests (`shiftCodesData.test.ts`, `tailwind-colors.test.ts`, `contrast.test.ts`) — run `npm test` after touching data or theme.
- `restore-route.js` / `deepLinkRestore` back the middle-click / auto-fill redeem flow; e2e covers it.
- The Dockerfile/nginx path is a containerized host option, not the deploy target.
