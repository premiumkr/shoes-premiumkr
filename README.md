# shoes.premiumkr.com — Wholesale Shoes (1688-style specialist shop)

STOCKLOTKOREA / Premium Korea Export · Trading since 1996
Wholesale shoes from Korea — sneakers, running shoes, soccer cleats, slides & slippers, bulk lots.
1 pair sample to container bulk.

- Live: https://shoes.premiumkr.com/  (GitHub Pages, CNAME `shoes.premiumkr.com`)
- Repo: https://github.com/premiumkr/shoes-premiumkr
- Preview before DNS: https://premiumkr.github.io/shoes-premiumkr/

## What is here

| Path | What |
| --- | --- |
| `index.html` | Single-page 1688-style catalog: sticky category/brand tabs, 2-col (mobile) – 5-col (desktop) card grid, order-sheet modal, PI generator, partner 10% link generator, shoe photo gallery |
| `order/<id>/index.html` | One share/SEO page per SKU — redirects to `/?order=<id>` (keeps `?ref=` partner code) |
| `photos/<id>/…` | Model photos (615×820 white plate) — 42 copied from the retail catalog data set, 27 plated from KREAM official product cuts |
| `assets/bulk/…` | Bulk-lot posters and stock photos (from live premiumkr.com assets) |
| `assets/og-shoes.jpg` | Open Graph image (1200×630) |
| `CNAME` | `shoes.premiumkr.com` |
| `sitemap.xml`, `robots.txt` | Home + 74 order URLs |

## SKUs — 74 cards, 13 filter tabs

Tabs: **All · Sneakers · Soccer Cleats · Slides & Slippers · Bulk Lots · Nike · adidas · New Balance · HOKA · Salomon · ASICS · Arc'teryx · PUMA**

- **Sneakers / running (52)** — Nike 15 · adidas 9 · New Balance 9 · HOKA 11 (Clifton 9/10, Clifton 9 GTX, Bondi 8/9, Mach 6, Skyward X, Kawana 2, Arahi 8, Speedgoat 6, Project Transport) · Salomon 2 · ASICS 2 · Arc'teryx 4
- **Soccer Cleats (10)** — Nike 5 (Zoom Mercurial Superfly 10 Elite, Mercurial Vapor 17 Pro AG, Phantom GX 2 Elite LV8 / FG, Tiempo Legend 10 Elite) · adidas 4 (Predator Elite FT FG, Predator Elite Foldover AG, F50 Elite FG, Copa Pure 2 Elite FG) · PUMA 1 (Future 8 Pro MG)
- **Slides & Slippers (7)** — Nike Mind 001, Nike x MMW 005 Slide, Nike Offline 3.0, Nike Offline Pack, HOKA Ora Recovery Mule, adidas Yeezy Slide (Onyx / Bone)
- **Bulk Lots (5)** — Nike & adidas Shoes mixed lot (50–10,000+ pairs) · Nike Air Force 1 All White 500 pairs · HOKA Marathon Running Shoes 200 pairs · Nike & Adidas Football Shoes 1,000 pairs (also in Soccer Cleats) · Brand Slippers Nike & adidas 50–500+ pairs (also in Slides & Slippers)

## Pricing basis (2026-12-29)

- **FX**: USD/KRW 1,336.70 — 2026-12-29 매매기준율 (서울외국환중개 SMBS; 하나은행 고시 1,332.5–1,332.7, er-api 1,338.6).
- **Individual models**:
  - `1–9 pairs` (1 pair sample) = `round((KRW retail ÷ 2) ÷ 1,336.70)`
  - `10–49 pairs` = 5 % off the sample price — **floor USD 45** wherever the sample price is USD 45 or more; for sub-USD-45 slide/slipper prices (e.g. USD 37) the 5 % is applied without forcing above the sample price (→ USD 35)
  - `50+ pairs` = **Ask / quote** — WhatsApp quote only; PI / Pay buttons are disabled on this tier
- **KRW retail references** (checked 2026-12-29):
  - KREAM 발매가 (KREAM product pages) for Nike / adidas / New Balance / Salomon / ASICS / PUMA / Arc'teryx models
  - Nike Korea (nike.com/kr) for Zoom Vomero 5 199,000 · Air Force 1 GORE-TEX 219,000 · Shox R4 189,000
  - HOKA Korea retail (Shoemarker / Rexmonde / FleetRunner / Danawa 출시가): Clifton 9 189,000 · Clifton 10 199,000 · Bondi 8 219,000 · Bondi 9 229,000 · Mach 6 185,000 · Skyward X 279,000 · Kawana 2 179,000 · Arahi 8 199,000 · Speedgoat 6 205,000 · Project Transport 219,000 · Clifton 9 GTX 209,000
  - Arc'teryx Korea: Norvan LD 4 290,000 · Norvan LD 4 GTX 350,000 · Konseal GTX 370,000 · Vertex Alpine GTX 399,000
  - adidas AE 1 'With Love' ₩129,000 발매가 · Air Jordan 1 Low OG Obsidian/University Blue ₩169,000 발매가
  - KREAM USD/GBP approximations used where KREAM lists the 발매가 in USD (Tiempo Legend 10 Elite $230 ≈ ₩307,400 · NB 998 Core Grey $195 ≈ ₩260,600 · ASICS Gel-1130 $95 ≈ ₩126,900)
- **Bulk lots** — live `premiumkr.com` item data (2026-12-29), recorded unchanged:
  - `sneakers` — 50+ USD 18 · 100+ 17 · 200+ 16 · 500+ 14 · 1,000+ 10 · 5,000+ 9 · 10,000+ USD 8 /pair · MOQ 50 pairs · CIF any seaport
  - `air-force-1` — 50 USD 30 · 100 USD 28 · 200 USD 26 · 300 USD 25 · 400 USD 24 · 500 USD 23 /pair · 500 pairs · CIF
  - `hoka-running` — 100 USD 35 · 200 USD 30 /pair · 200 pairs · CIF
  - `football-shoes` — 100 USD 15 · 500 USD 13 · 1,000 USD 12 /pair · 1,000 pairs · CIF
  - `slippers` — 50 USD 17 · 100 USD 15 · 200 USD 13 · 500 USD 10 /pair · CIF

## Shipping rule shown in the order sheet

- Individual models (`shipMode: intl`): **FREE Worldwide Air Delivery on USD 500+** — under USD 500 the sheet shows `Add USD XXX more for FREE Worldwide Shipping (Min. $500 for Free Air Delivery)` with a progress bar; at USD 500+ it shows `✓ FREE Worldwide Air Delivery unlocked!`.
- Bulk lots (`shipMode: cif`): **📦 CIF any seaport — bulk wholesale lot** — the sheet shows a CIF note instead of the USD 500 bar so the two terms are not confused.

## EU size selection in the order sheet

- Individual models (`sizeMode: select`, 69 SKUs): **EU 36–46 multi-select chips** (US approximation shown under each EU size) above the quantity tier block. Selected sizes show as `Selected: EU 40, 41, 42` and are carried into the WhatsApp order / quote message and the Proforma Invoice item line as `Sizes: EU 40, 41, 42`; with none selected they read `Sizes: TBD / confirm on WhatsApp`.
- Bulk lots (`sizeMode: assorted`, 5 SKUs): `Assorted sizes (as listed)` plus that lot's own EU size range note (e.g. `EU 37 – 45, all sizes`).

## Contacts / links

- WhatsApp: +82 10-9469-7255 · +82 10-9245-7255 (T/T bank details: HANA BANK, account name KY INTERNATIONAL — shown only in the bank fields)
- Cross-links (header & footer): premiumkr.com · watch.premiumkr.com · mobile.premiumkr.com · jumper.premiumkr.com · retail.premiumkr.com · premiumkr.com/warehouse/
- Partner tracking: `?ref=CODE` on every page, partner link generator in `#partner`.

## Rebuild

Built with `work/_shoes_build_src/build_shoes_site.py` (generated by `gen_builder.py` from the watch builder, reusing the `mobile.premiumkr.com` 1688-style template). Re-run the builder to regenerate this folder.

## DNS (Porkbun) — for @mrworldwide6

| Type | Host | Answer |
| --- | --- | --- |
| CNAME | `shoes` | `premiumkr.github.io.` |

GitHub Pages: Source = `main` branch / root; Custom domain `shoes.premiumkr.com`; Enforce HTTPS on after DNS resolves.
