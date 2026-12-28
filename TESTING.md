# Task 4: Embeddable Departures Widget — testing notes

## Implementation checks

The project includes the supplied 27-check browser bench unchanged at `bench/`. Run it from a local HTTP server (not `file://`):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/bench/`. The bench fixtures cover filtering, ordering, both feed schemas, Hindi, stale/empty/error states, hostile feed text, attribute changes, timers, responsive layout, accessibility hooks and safe double-loading.

## Demo scenario matrix

| Fixture | Expected demonstration |
|---|---|
| `BHG.json` | Bhuvanghat normal morning, ready state |
| `CHC.json` | Chandrachar departures, ready state |
| `CHC-empty.json` | Empty state and next-day first departure |
| `KTG-v2.json` | Version 2 UTC data rendered in IST |
| `MJT-stale.json` | Stale state with rows retained |
| `NYB.json` | Nayabazar feed in Hindi |
| `NYB-xss.json` | Hostile-looking alert displayed as literal text |
| `PPT-broken.json` | Invalid/broken feed error state |
| `SSC-v3.json` | Unsupported schema error state |
| `missing.json` | Missing feed error state |

## Hand-worked Bhuvanghat board

Reference clock: 15 January 2027, 07:42 IST. The Bhuvanghat fixture is sorted by expected departure time, not source order. The first five rows at `limit="5"` are:

| Trip | Expected | Scheduled (if delayed) | Destination | Status | Countdown |
|---|---:|---:|---|---|---|
| `R1-BHG-0730-WKD` | 07:42 | 07:30 | Pipaltola | Delayed 12 min | Due |
| `R2-BHG-0740-WKD` | 07:43 | — | Sarson Char | Boarding | in 1 min |
| `R1-BHG-0800-WKD` | 08:00 | — | Pipaltola | On time | in 18 min |
| `R1-BHG-0830-WKD` | 08:30 | — | Pipaltola | On time | in 48 min |
| `R1-BHG-0900-WKD` | 09:00 | — | Pipaltola | On time | in 78 min |

With `limit="8"`, `R2-BHG-0840-WKD` appears after the 09:00 boat because its expected time (09:05) is later; the board sorts by expected time.

## Manual verification record

The files are prepared for browser testing, but no browser/version or screen-reader test is claimed as completed here. Before submitting, run the bench in current Chromium and Firefox, and record the actual versions and outcomes below.

| Test | To verify / record actual result |
|---|---|
| Browser engines | Chromium version: ______; Firefox version: ______; bench result: ______ |
| Time zone | Set browser time zone to `America/New_York`; reload `scenarios.html`; confirm displayed times remain IST. Result: ______ |
| Narrow layout | Check school sidebar at 220 px and widget at 640 px; confirm no horizontal overflow. Result: ______ |
| Keyboard and screen reader | Tab through page; confirm no unnecessary focus stops, named region is announced, and countdown changes are not announced every 30 seconds. Result: ______ |
| Live lifecycle | Remove `now` from a widget, observe countdown/feed refresh, remove the element and confirm requests/timers stop. Result: ______ |

Do not mark these manual tests passed until you have personally performed them in the target browsers.
