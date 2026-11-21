# PORTFOLIO-001 — Sable & Wick

Sable & Wick is a completely fictional premium home-fragrance brand, made as a portfolio project. Palette: ink, warm paper, tarnished brass.

## Review order

1. `brand/BRAND.md` — palette, fonts, voice, tagline, story.
2. `brand/wordmark.svg`, `brand/monogram.svg` (and the `.png` exports).
3. `products.csv` — 9 draft products in the current Shopify header format.
4. `images/PROMPTS.md` — image prompts (text only).

## Paths

```
sable-and-wick/
├── README.md
├── products.csv
├── brand/
│   ├── BRAND.md
│   ├── wordmark.svg  wordmark.png
│   └── monogram.svg  monogram.png
└── images/
    └── PROMPTS.md
```

## What exists

- Brand guide with 5 hex colours, a Google Fonts pairing, voice rules, tagline and story.
- Standalone, accessible SVG logos (outlined paths, no external fonts) and transparent PNG exports.
- `products.csv`: 4 candles, 2 reed diffusers, 2 room sprays, 1 gift set. All draft and unpublished, single-variant (Option1 name `Title`, value `Default Title`), image URLs blank, alt text drafted for future white-background renders.
- Image prompts: a shared continuity key plus one `## <URL handle>` section per product with a white-background and a lifestyle prompt.

## Gift set components

`the-ledger-trio-gift-set` (SKU `SW-GFT-LT1`) is a standalone SKU for a fixed physical set. It has no native bundle linkage to its components, which are documented here only:

| Component | SKU |
|---|---|
| No. 01 Cedar Ledger Candle | `SW-CDL-001` |
| No. 01 Cedar Ledger Reed Diffuser | `SW-CDL-RD1` |
| No. 03 Salt Vellum Room Spray | `SW-SLT-RS3` |

## Attribution

Claude Code drafted the brand guide, logo artwork and PNG exports, product catalog, shot prompts and this README. Hermes specified and reviewed the work, refined the alt text, normalized the CSV publication flag and independently verified the deliverables. Codex did not contribute files.

## Constraints

- Nothing has been imported anywhere; `products.csv` is a local file only.
- No native component linkage for the gift set.
- No images exist beyond the logo exports in `brand/`. Image URLs are blank and prompts are text only.
- No claims about health, burn time or sustainability.
