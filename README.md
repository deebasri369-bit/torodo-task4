https://YOUR-GITHUB-USERNAME.github.io/torodo-web-development-task-4/
https://YOUR-GITHUB-USERNAME.github.io/torodo-web-development-task-4/bench/

# Task 4: Embeddable Departures Widget

This project implements `<nadipaar-departures>` as a plain JavaScript custom element with an open Shadow DOM, so partner-page styles do not leak into the board. It normalises the supplied version 1 and version 2 feeds, sorts upcoming departures by expected time, and formats every time in `Asia/Kolkata`. Feed content is inserted with DOM creation and `textContent`, with explicit loading, ready, stale, empty and error states. The supplied partner pages and ten fixture scenarios demonstrate embedding, Hindi labels, responsive layouts and safe text rendering. A useful next step is to run the full bench in Chromium and Firefox, complete the manual accessibility/time-zone checks, and record the actual browser versions in `TESTING.md`.

## Project files

- `nadipaar-departures.js` — standalone widget implementation
- `hosts/` — three partner embedding examples
- `scenarios.html` — ten feed-state demonstrations
- `bench/`, `feeds/`, `spec/`, `design/` — original supplied fixtures and test harness (unchanged)
- `EMBED.md` — partner integration guide
- `TESTING.md` — test matrix and manual verification record
