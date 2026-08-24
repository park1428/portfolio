# 001 — Get Hyped

Hero / above-the-fold of a Dutch short-form content agency. Reference frame was
2001 × 1117, which reads as a **1920 × 1072 viewport** (scale 1.0422) — every
measurement below is in CSS pixels at 1920.

## How it was measured

The type gave the scale away. `Noticed. Get Results.` is 10.06 em of Helvetica-class
metrics and renders 1161px wide, so the `h1` is ~115px; cap height cross-checks at
83px (0.72 em), and line one lands at exactly the predicted 7.22 em. From there
everything else was derived against the same 1.0422 factor and verified by
re-rendering at 1920 × 1072 and diffing against the reference frame.

## The measured spec

| | value |
|---|---|
| Page gutter | 34px |
| `h1` | 115px / 1.025 / weight 700, tracking −0.005em |
| Sub | 30.5px / 1.26 / weight 700 |
| Nav pill | 415 × 50px, radius full, 19px links, 30px gaps |
| CTA pill | 184 × 46px, 33px flame badge |
| Logo | 192 × 43px, Archivo 900 at 87% width |
| Cards | 402.75px wide, 100:128, 25px gaps, radius 26px |
| Card rotations | −2°, +0.9°, +2.5°, +2° |
| Cream | `#f6efe4` · Blue `#0f80f2` · Green `#33ce8e` |

## What the design is actually doing

**The tracking is looser than it looks.** The instinct with a 115px headline is to
crush it to −0.03em or tighter. This one sits at roughly −0.005em, and that is why
it reads as confident rather than cramped. Measuring beat assuming here by 6% of
the line width.

**The line break is deliberately wrong.** `Get Hyped. Get / Noticed. Get Results.`
breaks mid-phrase. A balanced break would be tidier and much more forgettable — the
awkward one makes you read it as three separate claims.

**One accent, one temperature.** Warm cream ground, near-black type, and colour
used only where it is doing a job: two stat cards and one CTA. Nothing is tinted
"to match".

**The card row is a fan, not a grid.** Four equal cards, each rotated 1–3° in
alternating directions with 5–30px of vertical stagger. The rotations are small
enough to read as intentional rather than decorative, and they run off the bottom
of the viewport, so the fold cuts the labels mid-letter — which is what makes the
page feel like it continues.

**Nothing floats.** No shadows, no blur, no gradient on any card. The only gradient
on the page is a barely-there one across the CTA pill.

## Substituted assets

Photography is CC0 from [StockSnap.io](https://stocksnap.io), re-cropped to the
card ratio — a warm-interior creator shot and a black sports car on a country road,
matched on subject and palette. The burned-in `HIGH PERFORMANCE` caption is live
text (`-webkit-text-stroke` + `paint-order: stroke fill`), not part of the JPEG.
The flame badge is inline SVG rather than an emoji glyph, so it renders the same
on every platform.
