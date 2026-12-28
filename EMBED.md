# Embedding the Nadipaar Departures Widget

## Copy-and-paste

Place the script once on the partner page (the path below assumes the JS file is at the site root), then place one element wherever the board should appear:

```html
<script src="/nadipaar-departures.js" defer></script>
<nadipaar-departures src="/feeds/BHG.json" limit="5" lang="en"></nadipaar-departures>
```

The feed must be a JSON file hosted on the same site/repository. The widget supports feed schema versions 1 and 2 and displays all times in Indian Standard Time.

## Attributes

| Attribute | Default | Allowed values / behaviour |
|---|---|---|
| `src` | required | URL of the JSON feed. A missing or unavailable feed displays the error state. |
| `limit` | `5` | Integer 1–10. Invalid values use 5; values below/above the range are clamped. |
| `lang` | `en` | `en` or `hi`; other values fall back to English. |
| `now` | current time | ISO date-time with timezone offset. Freezes the clock, loads once and disables timers. Use only for demos/tests, not production. |
| `refresh` | `60` | Seconds between reloads, clamped to 30–600. Ignored when valid `now` is set. |

Changing `src` or `now` reloads the feed. Changing `limit` or `lang` redraws the existing data without another request.

## Theme properties

Set these properties on the element or an ancestor:

| Property | Default | Purpose |
|---|---|---|
| `--nadipaar-accent` | `#3b1f4a` | Header background |
| `--nadipaar-accent-text` | `#ffffff` | Header text |
| `--nadipaar-bg` | `#ffffff` | Card background |
| `--nadipaar-text` | `#1f1630` | Main text |
| `--nadipaar-muted` | `#5d5468` | Secondary text |
| `--nadipaar-radius` | `12px` | Card corner radius |
| `--nadipaar-font` | `system-ui, "Segoe UI", Roboto, "Noto Sans", "Noto Sans Devanagari", sans-serif` | Font stack |
| `--nadipaar-font-size` | `16px` | Base font size |

Example:

```css
nadipaar-departures {
  --nadipaar-accent: #0b5d3b;
  --nadipaar-accent-text: #fff;
  --nadipaar-radius: 0;
}
```

## Styling hooks

The shadow DOM exposes `::part(header)`, `::part(clock)`, `::part(alert)`, `::part(row)`, `::part(time)`, `::part(status)`, and `::part(message)`.

```css
nadipaar-departures::part(row) { padding-block: 18px; }
nadipaar-departures::part(status) { letter-spacing: .02em; }
```

## States

- `loading`: feed is being requested.
- `ready`: current feed has departures; alerts appear above the rows.
- `stale`: departures remain visible, with a last-updated warning when the feed is over ten minutes old.
- `empty`: no upcoming departures remain; the next day's first departure is shown when supplied.
- `error`: feed is missing, invalid, unsupported or unavailable.

Status is always written in text (on time, delayed, boarding or cancelled), not conveyed by colour alone. The widget uses a named region and a separate polite live region.

**Demo/test warning:** `now` deliberately freezes the clock and suppresses refresh/countdown timers. Remove it for a live production board.
