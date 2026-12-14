# Company 360

Company 360 module extracted from the TIDYROW audit engine: aggregation, contact verification, outreach lifecycle, messaging and decision logic, plus its web UI (`web/company360.*`).

## Scope
- `src/company360/` and every module it imports (its full dependency closure, copied as-is).
- `web/company360.html`, `web/company360.css`, `web/company360.js`, plus shared `app.css`, `intent-card.js`, `favicon.svg`.

The HTTP server and API routes stay in the TIDYROW repository (`src/server/http.ts`), which imports this module. This repository therefore builds and tests on its own, but it does not run the web UI standalone.

## Setup
1. `npm ci`
2. `npm test`
3. Copy `.env.example` to `.env` if you wire the module into a server.

Node.js 22.13 or newer is required (`node:sqlite`).
