# Website replicas

A growing set of pixel-faithful rebuilds of real websites, each one reconstructed
from a screenshot. They exist to be read later as design reference: real
proportions, real type scales, real colour choices — measured off working sites
rather than invented.

## Layout

```
replicas/
  001-get-hyped/        one self-contained page per replica
    index.html          markup + all CSS inline
    fonts/              self-hosted woff2 (no CDN, renders identically offline)
    img/                photography, cropped to the card ratio the design uses
    NOTES.md            what was measured, and what the design is doing
archive/
  portfolio/            the previous contents of this repo, untouched
```

Each replica is a single directory with no build step and no dependencies —
open `index.html` and it renders.

## Conventions

- **Numbered by capture order.** `001-`, `002-`, … prefix keeps them in sequence.
- **One file, inline CSS.** A replica should be readable top to bottom as a
  single artefact.
- **Fonts are vendored.** Google Fonts `woff2` files live next to the page, so
  metrics never shift and nothing depends on the network.
- **Photography is substituted.** Exact source images can't be reproduced, so
  each uses a CC0 stand-in matched on subject, crop and colour. Everything else
  — spacing, type, colour, rotation, radii — is matched to measurement.
- **Proportional scaling.** Pages set `html { font-size: <vw> }` so `1rem` tracks
  the viewport. The layout stays locked to the reference framing at any window
  size, with re-flowed fallbacks below 900px.

## Index

| # | Site | Captured | Notes |
|---|------|----------|-------|
| 001 | Get Hyped — short-form content agency (NL) | hero / above the fold | [NOTES](replicas/001-get-hyped/NOTES.md) |

## Running

```bash
python3 -m http.server 8777     # or: npx serve .
# http://127.0.0.1:8777/replicas/001-get-hyped/
```
