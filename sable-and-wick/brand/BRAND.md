# Sable & Wick — Brand Guide

Sable & Wick is a fictional premium home-fragrance brand created for a portfolio project. Direction: **ink, warm paper, tarnished brass** — an architectural label system rather than a candle-icon aesthetic.

## Palette

| Name | Hex | Usage |
|---|---|---|
| Ink | `#15171C` | Primary text, wordmark, vessels, headings, buttons |
| Warm Paper | `#F2ECDF` | Page and label background, packaging stock |
| Tarnished Brass | `#9C7A3C` | Rules, ampersand, foil details, links on paper (large text/graphics only) |
| Ash | `#6E6A62` | Secondary text, captions, batch/label metadata |
| Verdigris | `#3F5A55` | Sparing accent for scent-family tags and sale/notice states |

Contrast notes: Ink on Warm Paper is high contrast and is the default pairing. Brass on Paper is for graphics and large type only, not body copy.

## Typography (Google Fonts)

- **Display / headings:** Cormorant Garamond, weights 400 and 500, with italic for scent names.
- **Body and label system:** IBM Plex Mono, weights 400 and 500, uppercase with wide tracking for numbers, notes and small labels. Use at body size for short copy; use a system serif or sans for long paragraphs if needed.

Pairing logic: a refined editorial serif for voice, a monospaced face for the ledger-like label system (No. 01, Top / Heart / Base).

## Voice

Three adjectives: **composed, exact, warm.**

Do:
- Name concrete materials, notes and objects (cedarwood, ceramic, brass-toned lid).
- Keep sentences short and ordered, like a catalogue entry with a pulse.
- Use "No. 01" style numbering and consistent note structure.
- Let one image or comparison carry a description.

Don't:
- Use health, wellness, relaxation or "clean" claims.
- State burn times or sustainability/eco claims.
- Use exclamation marks, hype words or "luxury" as an adjective.
- Lean on candle clichés (flames, sparkles, flowers as decoration).

## Tagline

**Scent, set in order.**

## Brand story (~120 words)

Sable & Wick began with a drawer. Cedar-lined, slightly warm, everything in it labelled and kept. We wanted rooms to smell that considered. So each fragrance is numbered, composed in three clear stages (top, heart and base) and poured into a plain ink-black vessel finished with brass and paper. Nothing decorative, nothing shouting. The labels borrow from archives and architectural drawings: a ruled line, a number, a name. Inside, the scents are specific. Smoked tea, sea salt on paper, fig leaf, cedar. We make a small range and keep it orderly, because a home that smells deliberate feels settled the moment you walk in. Every piece is made to sit on a shelf beside the others, so the collection reads as one quiet set. Scent, set in order.

## Logo files

- `wordmark.svg` / `wordmark.png` — squared, widely tracked capitals drawn as stroked paths (no font dependency), brass ampersand and rule.
- `monogram.svg` / `monogram.png` — a curved ink S interlocked with a pointed brass W inside a double square frame, each passing over and under the other.
- Both SVGs are standalone, carry `<title>` and `<desc>`, and use `role="img"` with `aria-labelledby`. PNGs are transparent (wordmark 2400 px wide, monogram 1200×1200). The PNGs were rendered with ImageMagick's built-in renderer, so stroke caps may differ very slightly from the SVG in browsers.
- Use Ink on paper or white backgrounds. On dark backgrounds a reversed version is not yet supplied.
