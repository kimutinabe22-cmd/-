# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

工場搬入受付管理 (Factory Delivery Reception Management) — a Japanese-language demo/prototype web app for managing waste-delivery bookings at a factory. Transport vendors book delivery time slots; factory staff approve/reject bookings, assign pits, and monitor daily operations.

The entire application is a single file: `index.html`. There is no build system, no package manager, no dependencies, no tests, and no framework — just vanilla HTML/CSS/JavaScript. UI text is in Japanese; keep it that way.

## Running

Open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

There is no lint/test/build step.

## Architecture

`index.html` is internally organized as if it were three files, marked by `// ===== ... =====` comment banners inside the single `<script>` block (starts at line ~722):

1. **`dateUtils.js` section — `DateUtils`** (IIFE module): JST-aware date string helpers (`todayStr`, `addDays`, `daysAgo`, `formatJa`, `currentMonthStr`, …). All dates are `"YYYY-MM-DD"` strings.

2. **`store.js` section — data layer**: constants + `Store` (IIFE module).
   - Constants: `STATUS` (pending/approved/rejected/cancelled), `PIT_DEFAULTS` (5 pits with capacities), `TIMES` (9 hourly slots, 8:00–17:00), `DEFAULT_SLOT_CAP` (3 per slot).
   - `Store` holds all state privately (bookings, vendors, per-date pit/slot-cap overrides) and exposes a public API at its `return` block (~line 1028): booking getters, mutations (`addBooking`, `approveBooking`, `rejectBooking`, `cancelBooking`, `updateBooking`), pit/slot helpers, and vendor CRUD.
   - **Data is in-memory only** — no localStorage, no server. Seed/demo data is generated relative to today's date so the demo always has fresh-looking bookings. A header comment states the design intent: to connect a server later, only this section should be swapped for fetch-based API calls.

3. **`app.js` section — UI layer** (from ~line 1042): rendering and event handling only. **All data access must go through `Store` / `DateUtils`** — never touch `Store`'s internal arrays directly. Organized by feature, each with its own `render*()` function:
   - Transport side (運搬側): new booking form with slot picker, my-bookings list with edit/cancel.
   - Factory side (工場側): dashboard, booking approval list (incl. bulk approve), monthly/daily summary, monitor screen (auto-updating clock), settings (per-date pit remaining capacity & slot caps), vendor master, dispatch CSV export (`exportDispatch`).

### UI structure

Two top-level screens toggled by `switchMode()`: `#screen-transport` and `#screen-factory`. Transport has tabs (`t-panel-new`, `t-panel-mybookings` via `switchTTab`); factory has a sidebar (`f-panel-dashboard`, `-bookings`, `-summary`, `-monitor`, `-settings`, `-vendors` via `switchFTab`). Panels are shown/hidden with the `.active` class, and switching re-runs the relevant `render*()` functions — after any `Store` mutation, call the affected renderers to refresh the view.

All CSS lives in the `<style>` block at the top, using CSS custom properties defined on `:root` (colors, shadows, radii) and grouped by `/* ===== SECTION ===== */` banners. Follow the existing compact single-line CSS style and reuse the variables.

## Conventions

- Status values, times, and pit names are referenced via the frozen constants (`STATUS`, `TIMES`, `PIT_DEFAULTS`) — never hardcode the magic strings.
- Store mutation functions that can fail return `{ ok: boolean, error?: string }` result objects rather than throwing.
- Comments and UI labels are written in Japanese; match this in new code.
- Keep everything in `index.html` — do not split into separate files unless explicitly asked.
