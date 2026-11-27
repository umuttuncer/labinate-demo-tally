# REVIVE.md — umuttuncer/labinate-demo-tally (night2/M87, 2026-11-27)

## What it is
A public demo made from `labinate-app-template` to check that the factory works: "Initial commit" `929dd57` plus `f5b496d`
"Customize template for Tally demo app" (2026-07-04 02:56, before the template's LAB-5 PostHog commit).
The app is the template counter retitled "Tally". It has the older analytics (raw JSON POST to
`VITE_ANALYTICS_ENDPOINT`). `.env.production` sets only `VITE_APP_ID`, so **production events are dropped**.
The paywall stub is the same as the template's (see the template's REVIVE.md, items 4 and 5; the workflow is identical).
It is deployed to `https://umuttuncer.github.io/labinate-demo-tally/` (Pages deployment `f5b496d`, 2026-07-03T23:57Z).
It is not in `Labinate/labinate-apps` (M74).

## Commands run (Node 24.22.1, npm 11.21.1)
| Command | Before | After (`night2/M87`) |
|---|---|---|
| `npm ci` / `npx tsc --noEmit` / `npm run build` | 0 / 0 / 0 | 0 / 0 / 0 |
| `npm audit` | 7 (5 high, 2 moderate) | 2 (vite high, esbuild moderate; dev server only, needs a vite major) |
| `npm audit --omit=dev` | 0 | 0 |

`npm audit fix` (no `--force`): lockfile only, commit `31ad70c`.

Secrets: none in the 2 commits and 23 blobs.

## Env vars (names)
`VITE_APP_ID` (set), `VITE_ANALYTICS_ENDPOINT` (unset).

## Options (no decision made here)
| Option | What is lost |
|---|---|
| **Keep** | Nothing. It has no unique value: it is the template plus a title change. |
| **Archive** | Nothing. Pages keeps serving the demo. |
| **Delete** | A 2-commit demo with no unique code, and its Pages URL. Nothing links to it as far as the local clones show. |
