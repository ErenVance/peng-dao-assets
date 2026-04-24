# Brand Usage Guidelines

Peng DAO brand assets are licensed under [CC-BY 4.0](../LICENSE). You are free to use them for integrations, media coverage, derivative works, and community content — with attribution.

## Marks at a glance

| Mark | Meaning | Use for |
|---|---|---|
| **鲲 ($KUN)** | Sentiment gathering in the ocean (meme tier) | `$KUN`-specific content, meme community, flap-related posts |
| **鹏 ($PENG)** | Wings that span the sky (governance tier) | `$PENG` governance, DAO proposals, Treasury, voting UI |
| **鲲鹏 (combined)** | Project-level identity | Whole-project branding, site header, favicon, press kit |

The two marks reference the *Zhuangzi · Free and Easy Wandering* creation myth — Kun transforms into Peng. In product context: `$KUN` drives attention, `$PENG` captures the sediment into governance.

## Color

The primary marks are shipped on a deep navy ground (same hex used across `pengdao.org` / `genesis.pengdao.org` / `app.pengdao.org`). Transparent PNGs ship without a background so you can place them on any surface.

- Dark ground: keep the mark on a near-black or deep navy background whenever possible
- Light ground: use the transparent PNGs; do **not** invert the mark colors

## Do

- Use the unmodified PNG at a resolution ≥ intended display size (pick 128 / 200 / 256 / 512 / 1024 to match)
- Credit as "Peng DAO" with a link to https://pengdao.org when reasonable
- Pair `$KUN` with meme / community context; pair `$PENG` with governance / treasury context
- Use the `kunpeng-*` combined mark when referring to the project as a whole

## Don't

- Stretch or skew the marks (always preserve aspect ratio)
- Apply drop shadows, glows, or color filters that materially alter the design
- Re-color the marks (no tinting, no gradient overlays)
- Add additional text inside the mark glyph
- Imply official endorsement of a third-party product, exchange, or fund using the mark

## Which file do I pick?

| Scenario | Recommended file |
|---|---|
| Wallet token icon | `blockchains/smartchain/assets/<addr>/logo.png` (256, palette, ≤100KB) |
| Token list `logoURI` | `logos/peng/peng-256.png` (256, RGBA, high fidelity) |
| CoinGecko / CoinMarketCap submission | `logos/peng/peng-200.png` |
| Site / dApp header at 24–64px display | `logos/peng/peng-128.png` (retina-safe up to 64px) |
| Hero / marketing / press | `logos/peng/peng-1024.png` or `peng-transparent.png` (2000²) |
| Social avatar | `logos/kunpeng/kunpeng-256.png` (combined mark) |

For print or large-format work that needs the 6803² original, fetch `docs/KUN.png` / `docs/PENG.png` from the [`peng-dao`](https://github.com/ErenVance/peng-dao) monorepo — those masters are not mirrored into this assets repo.

## Questions

File an issue on this repo or reach out via the community links in the main [README](../README.md).
