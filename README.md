# myfree.nyc — case study (production source remains private)

**Live product:** [myfree.nyc](https://myfree.nyc) (static Next.js on Cloudflare Pages, project `your-nyc` → `your-nyc.pages.dev`)
**Private source:** `myfree.nyc` (TypeScript 177k) — not public. This repo is the public legibility layer.

myfree.nyc turns “I vaguely know this exists” into “I know what to bring and where to go” — a directory of free NYC resources: museum access, family programs, and city benefits.

## How to verify

Live at https://myfree.nyc — static export, no login required.

## Architecture (excerpt from private `DESIGN.md` / `PRODUCT.md`)

```
site/   — Next.js static export
data/   — free-resource index
scripts/ — build / stitch handling
```

- **Hosting:** Cloudflare Pages static export (Pages project `your-nyc`)
- **Build:** Next.js static export from private `myfree.nyc`

See private `REDESIGN-SPEC.md` / `HANDOFF.md` for the product spec.

## Tests & Maintenance

Static site — verify via `npm run build` in private checkout and check live URL.

## Source boundaries

Private `myfree.nyc` remains private (editorial pipeline, Stitch exports). This docs repo is MIT and points at the live product.

## License

MIT

## Links

- Private: `myfree.nyc` (TypeScript 177k, pushed 2026-08-17)
- Live: https://myfree.nyc
