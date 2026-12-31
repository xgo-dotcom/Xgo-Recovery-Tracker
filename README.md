# Xgo Recovery Tracker — v1000.0

A simple, private diary for recovery: log exercises, pain levels, notes and appointments, and see your progress over time.

## What's new in v100.0 — grouped by milestone

This is a single jump from v1.1.3 to v100.0. The version number is a milestone marker, not 99 separate releases — every group below is a real, working change in `index.html`, tested in this release.

### Milestone A — Diary depth (v2–v10)
- Edit a log entry: load it back into the form, change it, save or cancel — no more delete-and-retype.
- Duplicate warning: saving the same date + exercise shows an inline hint (still allowed — some days genuinely repeat).
- Notes capped at 500 characters and exercise at 120, with a clear error if date or exercise is missing.
- Pain slider now shows a plain-language label as well as the number: 0 None, 1–3 Mild, 4–6 Moderate, 7–8 High, 9–10 Severe, with a matching colour dot in the log table.

### Milestone B — Seeing the trend (v11–v25)
- Stats strip under the days-logged card: current streak (consecutive days), lowest and highest pain, entries logged this month, appointments listed, and last logged date.
- Trend line: average pain over the last 7 days vs the previous 7 days (up / down / about the same) — labelled as a diary trend only, not medical advice.
- Search the log (exercise or notes) and sort by newest, oldest, highest pain or lowest pain, with a "Showing X of Y entries" line.

### Milestone C — Pain-over-time chart (v26–v40)
- Canvas line chart of pain scores for the last 30 days, drawn on this device only from diary entries — no library, no network.
- Accessible text fallback under the chart listing the same recent entries, so the trend is readable even where canvas is unavailable.

### Milestone D — Taking it to your clinician (v41–v55)
- Print summary button: a print stylesheet hides the forms, buttons and demo log and prints a one-page summary (stats, weekly summary, trend, recent entries, appointments) with the not-medical-advice wording.
- Appointments CSV export, alongside the existing log CSV export.

### Milestone E — Data safety (v56–v70)
- Undo delete: deleting a log entry or an appointment shows an Undo bar to restore it.
- JSON backup export (log + appointments, stamped v100.0) and JSON restore that merges and skips exact duplicates instead of wiping the diary.
- Storage migrated to `xgo_recovery_v100` / `xgo_recovery_appts_v100`; old v1 entries are read once and moved over automatically, so nothing is lost in the upgrade.
- Exports no longer crash where `URL.createObjectURL` is unavailable — the file content is still produced and recorded for download.

### Milestone F — Gentle reminder, accessibility, phone layout (v71–v85)
- "Log today?" card (from the original plan): shows only if nothing is logged today, dismissible for today only. Browser-only, no server, no notifications.
- Tables now sit in horizontal-scroll wrappers so nothing overflows at 375px; stats reflow to two columns at 375px, buttons go full-width; canvas is 100% wide; desktop keeps the 720px centred column.
- Table headers use `scope="col"`, stats use `aria-live`, the chart has a text alternative, and the confirm dialog is guarded so Clear log still works where `confirm()` is unavailable.

### Milestone G — Polish and performance (v86–v100)
- Single-pass render kept from v1.1.3 (cached DOM refs, one table write per table, storage written only on change), plus the chart redrawn only as part of render.
- `scrollIntoView` calls guarded so edit / "Log today" never throw in environments without it.
- Version bumped to v100.0 everywhere (page title and footer). No features removed, no prices changed.

## Earlier versions (for reference)
- **v1.1.3 — Peak Performance upgrade:** faster rendering (single pass over the log, cached DOM refs, one table write per table); storage writes moved out of render(); pain slider only updates its own label; demo log built with textContent; `touch-action: manipulation`, `content-visibility: auto` on below-fold cards.
- **v1.1.2:** 2027-spec polish — glassy cards, tabular numbers, 44px touch targets, focus-visible outlines, responsive phone + desktop layout, on-screen demo log (timestamped, capped at 8, with Clear); privacy note added.
- **v1.1.1:** saving no longer throws when browser storage is unavailable (e.g. private mode) — tracker keeps working in memory.
- **v1.1:** weekly summary — last 7 days logged, most common exercise, average pain.

## What it does
- Log a day: date, exercise / activity, pain 0–10, and a short note; edit or delete entries, search and sort the log
- See days logged, average pain, a 7-day summary, a streak, lowest/highest pain, a 7-day trend, and a pain-over-time chart (last 30 days)
- Keep an appointments list (physio, doctor, MRI) with date, time and place, sorted soonest first
- Delete single entries (with Undo), clear the log, download the log or appointments as CSV, back up / restore as JSON, and print a one-page summary to show your clinician
- Everything is saved in your browser only (localStorage) — nothing is sent anywhere, no account needed

## What it is NOT
- Not medical advice, not a diagnosis tool, and not a replacement for your physio or doctor.
- It does not track you, share your health notes, or connect to any health service.
- It does not book, sync or remind you about real appointments — the appointments list is a manual list only, and the "Log today?" card is a browser-only nudge, not a notification.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`medication-reminder` is about medicines; `dementia-care-tracker` and `family-carer-dashboard` are about caring for someone else. This one is for the person's own recovery diary — exercises, pain and appointments in one place. It is kept separate and single-purpose: no merging with other apps.

## Plan
1. Ship as a single-file HTML app (done — `index.html`).
2. Add a simple pain-over-time chart and a weekly summary (done — chart in v100.0, weekly summary in v1.1).
3. Add a printable one-page summary to take to appointments (done — v100.0).
4. Subscription-only through Xgo Premium (A$20/month, official Stripe checkout) — no one-off sale.

## Status
Status (30 Dec 2026): part of the Xgo catalogue on GitHub (ask-first, permission-only; only moelzy merges). Subscription-only via Xgo Premium A$20/month at the official Stripe checkout in this package — no one-off sale. Local upgrades batch for moelzy's approval before pushing. No real personal appointments or health details are included in this template — the user adds their own.

## Testing

v100.0 re-test, 13 Dec 2026: `node --check` pass (script extracted to `/tmp/recovery.js`); jsdom 39/39 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", version v100.0 in title and footer with no v1.1.3 strings left, log add / edit / search / sort / delete / undo, pain slider with Mild/Moderate labels, chart text fallback, streak and trend stats, appointment add, log CSV + appointments CSV + JSON backup exports, print summary, Clear log, and v1 → v100 localStorage migration (old entry loads). Phone alignment checked by CSS: 375px media query, table scroll wrappers, 100%-wide canvas, two-column stats at 375px — no layout engine was run, so a real-phone visual check is still worthwhile before any listing.

v1.1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 9/9 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", log/appointment add, delete, pain slider and weekly summary work and are logged, Clear log works.

v1.1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 8/8 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", core actions work and are logged, Clear log works.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.


## New specifications (28 Dec 2026) — v1000.0

Local upgrade to the Xgo new specifications; not published/pushed in this run. Separate and single-purpose.

- **Version:** v1000.0, shown in the app and page title.
- **Navigation:** left-hand scrolling icon rail; every rail button works (Top, the main sections, and Help/limits).
- **Phone-first:** responsive layout checked for no horizontal overflow at 390px wide; everything stays in line.
- **Honest demo limits:** Private diary/demo only — not medical advice, diagnosis or treatment, and not connected to WorkCover or any clinician; talk to your own clinician about your recovery.
- **Local / privacy:** Entries stay in this browser on this device (localStorage); no network calls — export only if you choose to share a summary.
- **How to use:** open `index.html` in a browser, use the left icon rail to jump between sections, and read the Help/limits note at the top. Run `node test.js` for the test suite.
- **Guide/promo:** step-by-step guide (`guide.png`) and promo video (`promo.mp4`) are referenced where they exist in the GitHub package; they are not added locally in this run.
- **Licence / permission rules:** All Rights Reserved © Joel Garland / Xgo (see `LICENSE`). Ask first / open an issue before coding, pull request only, at least 1 approval, and moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (18 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `CONTRIBUTING.md` · `index.html` · `LICENSE` · `PLAN.md` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Recovery Tracker uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Demo/starter package with honest limits — check the package page for exactly what is included.
