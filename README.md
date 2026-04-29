<div align="center">

# ClickMakers Dashboard

### A premium paid-media performance dashboard built for [ClickMakers](https://clickmakers.com) — eight reports, five ad channels, zero backend, ~94 KB gzipped.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-▶%20Open-2EA44F?style=for-the-badge)](https://miraculous-cooperation-production.up.railway.app)

[![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-No%20framework-F7DF1E?logo=javascript&logoColor=black)](#)
[![Vite](https://img.shields.io/badge/Vite-Build%20%26%20dev-646CFF?logo=vite&logoColor=white)](#)
[![Chart.js](https://img.shields.io/badge/Chart.js-Visualisations-FF6384?logo=chart.js&logoColor=white)](#)
[![Google Sheets API](https://img.shields.io/badge/Google%20Sheets%20API%20v4-Data%20layer-0F9D58?logo=googlesheets&logoColor=white)](#)
[![OAuth 2.0](https://img.shields.io/badge/Google%20OAuth%202.0-Auth-4285F4?logo=google&logoColor=white)](#)
[![Railway](https://img.shields.io/badge/Railway-Hosting-0B0D0E?logo=railway&logoColor=white)](#)
[![Bundle](https://img.shields.io/badge/Bundle-~94%20KB%20gzipped-success)](#)
[![Status](https://img.shields.io/badge/Status-Live%20in%20production-success)](#)

</div>

---

> An eight-page paid-media command center used by media buyers and clients in weekly review meetings — replacing fragmented spreadsheet reports with a single, real-time, multi-channel surface.

**Client:** [ClickMakers](https://clickmakers.com) — digital advertising agency
**Role:** Sole frontend & systems developer
**Stack philosophy:** Vanilla JS, no backend. Lean by design, premium in feel.

---

## What it does

Surfaces paid-search and paid-social performance across **Google Ads, Microsoft Ads, YouTube, Demand Gen, and Meta** — pulling raw data from Google Sheets (refreshed daily by Supermetrics) and computing every KPI client-side in real time.

Eight dedicated report pages, each with sortable tables, conditional formatting, period-over-period comparison, drill-down filtering, and color-coded ROAS / CPA / CTR diagnostics.

Built to answer three questions in thirty seconds:
**Where is the money going? What changed? What needs attention?**

---

## The problem

Agency media buyers were stitching together the Google Ads UI, the Microsoft Ads UI, manual spreadsheets, and Looker Studio dashboards just to run a weekly client review. Numbers diverged between tools, half the day was lost reformatting, and clients couldn't self-serve.

The dashboard consolidates everything into one branded interface that matches how buyers actually think — campaign-type breakdowns, brand-vs-non-brand splits, daily pacing against budget, year-over-year context, keyword-level triage, and conversion-by-conversion-action diagnostics.

---

## Architecture

```text
   Google Ads · Microsoft Ads · YouTube · Demand Gen · Meta
                            │
            Supermetrics  (Sheets sidebar, daily 1:00 AM ET refresh)
                            │
            Per-client Google Sheet  (template-cloned)
                            │
            Google Sheets API v4  (OAuth 2.0, read-only)
                            │
            Vanilla JS dashboard  (per-client, browser-rendered)
```

**Zero backend.** No database, no API server, no auth service. The browser fetches sheet data over OAuth, aggregates it client-side, and renders. Each client gets their own sheet — sharing the sheet with a user *is* the access control.

This decision was deliberate: it cuts hosting cost to near-zero, eliminates a security surface, and lets the agency's existing Google Workspace handle access without provisioning.

---

## Tech stack

### Frontend
- **Vanilla JavaScript** (ES modules) — no React, no Vue, no Svelte. Bundle is ~94 KB gzipped *including the chart library*
- **Vite** as dev server and build tool
- **Chart.js** for line, bar, donut, stacked, combo, and dual-axis charts
- **CSS custom properties** for the entire theme system (no preprocessor)
- **Inter** font via Google Fonts

### Auth & data
- **Google Identity Services (GIS)** for OAuth 2.0 with implicit token flow
- **Google Sheets API v4** (`spreadsheets.values.batchGet`) for reading data
- **Google OAuth userinfo endpoint** for profile data
- **Silent token refresh** five minutes before expiry — sessions persist seamlessly

### Hosting & deploy
- **Railway** for hosting
- **Express** static file server (Node 20)
- Single-command deploy via Railway CLI
- HTTPS auto-provisioned, custom domain ready

### State & caching
- In-memory tab cache keyed by sheet ID (cleared on sheet switch)
- localStorage for theme preference, user profile, sheet ID
- All filtering and aggregation happens against cached data — no re-fetching on filter change

---

## The eight pages

| # | Page | What it shows |
|:-:|------|---------------|
| 1 | **What Matters Most** | Account-level scorecards · cost-by-camp-type · by-campaign and by-ad-group tables with row-click drill-down |
| 2 | **Executive Summary** | Blended totals · revenue/cost donuts · ROAS-by-channel bars · per-channel blocks (Google, YouTube + Demand Gen, Microsoft, Meta) with daily detail and rolling 7D / Prev 7D / 30D ROAS panels |
| 3 | **Budget Pacing** | Live forecast against monthly target · daily spend trend with weekend shading · color-coded over/under indicators |
| 4 | **Longer-Term Trends** | Last 8 weeks vs same period last year · stacked area charts · cost / conversions / ROAS sparklines with linear-regression trendlines |
| 5 | **Month over Month** | Per-camp-type 12-month tables and combo charts (cost bars + ROAS line) |
| 6 | **Keywords** | Campaign and ad-group tables · six top/bottom-5 tables (7D / 30D / 90D windows) · Quality Score distribution · match-type trends |
| 7 | **Conversions** | Per-conversion-action time-series charts · 365-day stacked bars for *Conversions* vs *All Conversions* |
| 8 | **Final URLs** | Landing-page performance with clickable URLs · conditional formatting · PMax caveat banner |

All eight share one universal shell: topbar with logo and nav, filter bar with chip-style multi-select, live date picker, and a per-channel freshness footer.

---

## Premium UX details

These are the things hiring managers and clients notice without being able to articulate why the dashboard *feels* better than another one.

- **Dual theme system.** Dark default, light optional, no flash on load — theme is set via a blocking script in `<head>` *before* first paint. Switches instantly with no page reload; charts re-render with theme-aware colors.
- **Brand-consistent.** Colors, logo, and typography pulled directly from the ClickMakers brand identity.
- **Click-to-filter rows.** Any row in any table can become a global filter. A clear-filter banner with a reset button surfaces immediately.
- **Conditional color scales** on cost (orange ramp), conversions (blue ramp), and CPA (green-red diverging). Readable at a glance.
- **Period-over-period deltas** on every scorecard, color-coded by whether the *direction* is good — conversions up = green, CPA up = red, etc.
- **Considered animations.** Staggered scorecard fade-in (30 ms each), 250 ms theme transitions, 500 ms bar-fill animations, 0.7 s loading spinners.
- **Defensive empty-state handling.** No NaN, no Infinity, no rogue 0.0%. Every divide-by-zero renders as `—` with the right UI fallback.
- **Tabular figures** on every numeric column for vertical alignment.
- **Smart truncation** on long URLs and campaign names with full-text tooltips on hover.

---

## Engineering rigor

### The math-correctness audit

A media buyer flagged a display bug: **ROAS displayed as `1.0×` when the actual value was `0.98×`** — a sign-flip across the break-even threshold that would have systematically misrepresented break-even campaigns as profitable.

Conducted a full-codebase mathematical audit. The diagnosis: **all aggregation pipelines were correct.** Every ratio computed `SUM(numerator) / SUM(denominator)` from raw row values, with no avg-of-avgs anywhere. The defect lived strictly at the formatter layer.

Five surgical, individually-revertible commits fixed it:

1. **ROAS precision** (1 dp → 2 dp) — closed the sign-flip risk across every page.
2. **ROAS delta precision** (inline `.toFixed(1)` → `.toFixed(2)`).
3. **Chart tooltip and tick-label precision.**
4. **CPA precision** in the affected page (matched the rest of the codebase).
5. **CTR precision and empty-state rendering** (was returning `"0.0%"` instead of `—` on null data).

Documented in a five-phase report: data-flow map, defect inventory, fix list, verification table, deferred items.

### Refactor discipline
- One defect class per commit; descriptive commit messages
- Smallest-possible-diff philosophy
- No new dependencies introduced during fixes
- Behaviour preservation as the top constraint
- Deferred items (CPA conditional precision, %-sum reconciliation, CVR display) flagged for triage rather than scope-creeped into the same PR

---

## Performance

| Metric | Value |
|--------|-------|
| Initial JS bundle | **~94 KB gzipped** (incl. Chart.js) |
| Initial HTML | **< 1.8 KB** |
| Initial CSS | **~6 KB** |
| First page render after auth | **< 500 ms** |
| Page switches | **Instant** (cached data, no re-fetch) |
| Filter changes | **Instant** (client-side filter against cached data) |
| Theme toggle | **Instant** (CSS-variable swap, no reload) |
| Chart re-render on theme switch | **~100 ms** |

---

## Deployment

```bash
git init && git commit ... && railway init && railway up
```

End-to-end deploy from local change to live in **under sixty seconds.** Hosted on Railway with auto-HTTPS and a generated public domain. OAuth client configured with both `localhost:5173` (dev) and the Railway origin (production) as authorised origins.

---

## What I'm proud of

- **Shipped the entire eight-page application** in a focused build sprint — including OAuth, routing, state management, and a full design system — in vanilla JavaScript without React / Vue / Svelte overhead.
- **Caught and fixed a financial-display bug** that would have systematically misrepresented break-even campaigns as profitable across the agency's full client base. The audit report itself is a small portfolio piece.
- **Designed for agency reality** — the dual-sheet pattern (main data + Quality Score companion), brand-vs-non-brand splitting via config, the YouTube + Demand Gen combined block. These reflect how media buyers actually segment work, not how a generic dashboard tutorial would.
- **Premium UI without a UI library.** Every component — scorecards, sortable tables, filter chips, dropdowns, donuts, slopegraphs, sparklines — was custom-built to match the brand and the dual-theme system cleanly.
- **Zero-flash theme switching.** A 7-line blocking script in `<head>` reads localStorage and sets `data-theme` *before* the browser paints. No FOUC, no jank.

---

## Live demo

**[▶ Open the dashboard](https://miraculous-cooperation-production.up.railway.app)**

Sign-in is restricted to authorised Google accounts (test mode) for client-data privacy. For an access invite or a guided walk-through, contact me at [shannaqvi.com](https://shannaqvi.com).

---

<div align="center">

**Shan Naqvi** · automation engineer
[shannaqvi.com](https://shannaqvi.com) · [@shannaqviworld](https://github.com/shannaqviworld)

</div>
