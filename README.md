# Gators roster build 2027

A live tracker for Florida Gators football offseason roster building: transfer portal exits and additions, Florida Victorious re-signings, the 2027 signing class, a position-needs board and a starting lineup builder.

## Files

- `index.html` — the whole site (no build step).
- `moves.json` — every logged roster move. The page reads this file and refreshes it every 5 minutes.
- `thumb.png` — link-preview image.

## How it updates

A scheduled scan runs twice a day (6:38 AM and 6:38 PM Eastern). It searches news coverage of On3 Transfer Portal, On3, Hayes Fawcett and Florida Victorious, adds new moves to `moves.json`, and pushes to `main`. GitHub Pages republishes the site a minute or two later.

To add a move by hand, edit `moves.json` and append an entry to `moves`:

```json
{"name": "Player Name", "type": "portal_out", "pos": "WR", "date": "2026-12-17", "school": "", "detail": "Short note", "url": "https://source-article", "by": "Owner", "ts": 0, "id": "manual-lastname-portal_out-20261217"}
```

`type` is one of `resign`, `portal_out`, `nfl`, `exhausted`, `portal_in`, `commit`, `decommit`, `other`. `pos` is one of `QB RB WR TE OL DL EDGE LB CB S SP`.
