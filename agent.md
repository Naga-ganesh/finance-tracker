# agent.md

Guidance for coding agents working in this repository.

## Overview

This repository hosts **Naga hub**, a zero-build static multi-app web portal (designed for GitHub Pages) backed by Google Apps Script Web Apps and Google Sheets.

### Repository Structure

- `index.html` — Root **Naga hub** shell. Handles Google Sign-In once, discovers apps under `apps/` via the GitHub Contents API, renders the sidebar, and embeds the active app in an `<iframe>` (`#/<app-id>`).
- `code.gs` — Google Apps Script backend for **Finance PA** (`apps/finance-tracker`). Must be pasted into the Google Sheet's Apps Script editor and redeployed (`Deploy > Manage deployments > New version`) after changes.
- `apps/finance-tracker/` — **Finance PA** (`app.json`, `index.html`): Bond portfolio, interest schedule, roadmap, and goals tracker.
- `apps/home-budget/` — **Home Budget** (`app.json`, `index.html`): Household budget and expense tracker (uses its own Apps Script deployment via `API_URL`).
- `apps/habit-tracker/` — **Day Ledger** (`app.json`, `index.html`): Daily habit and Google Calendar-synced event tracker (uses its own Apps Script deployment via `API`).

## Architecture & Conventions

- **No build step or package manager**: Every frontend (`index.html` and `apps/*/index.html`) is a self-contained single-file HTML/CSS/JS application. Keep edits in vanilla HTML/CSS/JS without introducing bundlers, frameworks, or `node_modules` unless explicitly requested.
- **Hub app registration (`app.json`)**:
  - `index.html` lists non-hidden subdirectories in `apps/` (ignoring names starting with `.` or `_`) and reads `<app>/app.json`.
  - `app.json` fields: `name`, `icon`, `order`, `auth` (global function name to receive `{ credential }`), `storageKeys` (cleared on hub sign-out), `hide` (CSS selectors hidden when embedded in the hub), and `hidden`.
- **Single Sign-On injection**:
  - The hub authenticates with Google Identity Services (`CLIENT_ID`) and stores the credential in `sessionStorage` (`hub.cred`).
  - When an app's `#login` element is visible inside the iframe, the hub invokes `window[app.auth]({ credential })` (e.g., `gLogin`). Keep `#login` and the `auth` function signature intact in sub-apps.
- **Apps Script API calls (CORS)**:
  - Frontend `fetch` calls to `script.google.com` use `POST` with `JSON.stringify(...)` body and **without** `Content-Type: application/json` (staying CORS-simple `text/plain`) because Apps Script Web Apps do not handle `OPTIONS` preflight requests.
- **Finance PA (`apps/finance-tracker/index.html`)**:
  - **Bonds Dashboard (`vOver`, `overData`)**: Displays both `Cash back at maturity (face + coupons)` and `Cash back at maturity (invested + ytm)` (respecting `S.net` Gross/Net TDS), and provides `Export CSV` (`exportBondsCSV`) and `Export PDF` (`exportBondsPDF`) for the Bonds Dashboard view alone.
  - **Goals (`vGoals`, `goalEnv`)**: Installment chips are struck from the **end** (`i > g.baseNeed - cleared`) so remaining installments reflect when the goal will finish. Displays both `Cash back at maturity (face + coupons)` and `Cash back at maturity (invested + ytm)` (goal allocation math uses `face + coupons`).
- **Home Budget (`apps/home-budget/index.html`)**:
  - **Save responsiveness**: Keep `syncing` separate from `loading` and `savingExpense`; background state refreshes must not disable the expense form's Save button. Keep the expense form mounted during submission and disable only its submit button to avoid losing the user's input/focus. `api('add')` intentionally sends an empty `ev` array; queued view events are kept for a later non-add request so telemetry does not sit on the expense-save request path.
  - **Savings Pool**: Aggregates unspent monthly budgets from **previous months only** starting from `SAVINGS_START_MONTH = '2026-11'`. Untouched savings are excluded from the regular monthly top bar (`totalDeclared` / `totalLeft`), while spending from the Savings Pool (`item: 'Savings Pool'`, `normKey` -> `'savings pool'`) is tracked via the clickable `Savings Pool` card and Dashboard's `Savings Pool Records`.
  - **Analyzer tab**: Analyzes `ANALYZER_START_MONTH = '2026-12'` through the current month using actual spend (including borrows, excluding lends) against a dynamic `monthlyCap` (sum of current month's non-savings budgets), flagging over-cap projections and computing cap-fit allocations.
- **Google Sheets data formatting (`code.gs`)**:
  - `put()` applies `@` (plain-text) number format before writing rows so Google Sheets does not auto-convert dates or IDs. Preserve this pattern when writing to sheets.

## Guardrails

- **Do not alter credentials or deployment endpoints** (`CLIENT_ID`, `ALLOWED_EMAILS`, `API`, `API_URL`) unless explicitly instructed.
- **Keep `code.gs` and `apps/finance-tracker/index.html` in sync** when changing request `action` names or payload shapes.
- **Verification**: There is no automated test suite in this repository. Validate any JS/HTML edits for syntax errors and verify behavior in a browser (and Apps Script deployment, if `code.gs` was modified).
