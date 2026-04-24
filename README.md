# Peng DAO Assets

Official brand assets and token metadata for **Peng DAO** — `$KUN` (鲲) and `$PENG` (鹏) on BNB Chain.

This repository is the single source of truth for:

- Token logos (PNG, multiple resolutions)
- Trust Wallet `assets/` entries (`blockchains/smartchain/assets/<checksummed_address>/`)
- Uniswap-compatible token list (`tokenlist.json`)
- CoinGecko / CoinMarketCap submission material

All files are immutable at a given commit — you can pin an external reference to a specific tag or commit hash via jsdelivr for stable CDN delivery.

---

## Permalinks

All assets are served via [jsDelivr](https://www.jsdelivr.com/github), a free global CDN with automatic cache and no rate limits on open-source GitHub repos.

**Base URL**:
```
https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/<path>
```

Replace `@main` with `@v1.0.0` (or any tag / commit SHA) to pin an immutable version.

### Token list (Uniswap format)

| File | URL |
|---|---|
| `tokenlist.json` | https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/tokenlist.json |

### $PENG — Governance token (Trust Wallet format)

| File | URL |
|---|---|
| `logo.png` (256×256, ≤100KB) | https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/blockchains/smartchain/assets/0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348/logo.png |
| `info.json` | https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/blockchains/smartchain/assets/0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348/info.json |

### Brand logos (high fidelity, for CMC / CoinGecko / press / site embeds)

| Size | $PENG | $KUN | KunPeng (combined) |
|---:|---|---|---|
| 128 | [peng-128.png](logos/peng/peng-128.png) | [kun-128.png](logos/kun/kun-128.png) | [kunpeng-128.png](logos/kunpeng/kunpeng-128.png) |
| 200 | [peng-200.png](logos/peng/peng-200.png) | [kun-200.png](logos/kun/kun-200.png) | — |
| 256 | [peng-256.png](logos/peng/peng-256.png) | [kun-256.png](logos/kun/kun-256.png) | [kunpeng-256.png](logos/kunpeng/kunpeng-256.png) |
| 512 | [peng-512.png](logos/peng/peng-512.png) | [kun-512.png](logos/kun/kun-512.png) | [kunpeng-512.png](logos/kunpeng/kunpeng-512.png) |
| 1024 | [peng-1024.png](logos/peng/peng-1024.png) | [kun-1024.png](logos/kun/kun-1024.png) | — |
| transparent (2000²) | [peng-transparent.png](logos/peng/peng-transparent.png) | [kun-transparent.png](logos/kun/kun-transparent.png) | — |
| primary (original) | — | — | [kunpeng-primary.png](logos/kunpeng/kunpeng-primary.png) (1169×1144) |

All 128–1024 PNG files and `*-transparent.png` have transparent backgrounds. `kunpeng-primary.png` keeps its original rendered background. The 6803² $KUN / $PENG originals are kept in the `peng-dao` monorepo at `docs/KUN.png` / `docs/PENG.png` — not mirrored here to keep this repo lightweight and CDN-friendly.

---

## Repository layout

```
peng-dao-assets/
├── tokenlist.json                   # Uniswap-format token list (top-level index)
├── blockchains/
│   └── smartchain/                  # BNB Chain (chain slug per Trust Wallet convention)
│       └── assets/
│           └── 0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348/   # $PENG
│               ├── logo.png         # 256×256, palette-optimized, <100KB
│               └── info.json        # Trust Wallet metadata
├── logos/
│   ├── kun/                         # 鲲 — meme token, launched via flap → PancakeSwap
│   ├── peng/                        # 鹏 — DAO governance token
│   └── kunpeng/                     # 鲲鹏 combined mark (project identity)
├── docs/
│   ├── BRAND.md                     # brand usage guidelines
│   └── SUBMISSIONS.md               # ready-to-paste CoinGecko / CMC material
└── LICENSE                          # CC-BY 4.0
```

---

## Token reference

### $PENG (governance)

| Field | Value |
|---|---|
| Name | Peng |
| Symbol | PENG |
| Chain | BNB Chain (chainId 56) |
| Address | `0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348` |
| Decimals | 18 |
| Max supply | 10,000,000,000 (hard cap, immutable) |
| Type | ERC20Votes (OpenZeppelin 5.x) |
| Owner | `0xF16953f706b20701d2fB5b2A9D4382Fd530d74Cb` (Timelock) |
| Explorer | [BscScan](https://bscscan.com/token/0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348) |

### $KUN (meme / sentiment)

`$KUN` will be launched via [flap](https://docs.flap.sh) after the FairLaunch Genesis closes on **2026-04-29 14:03 UTC**. Until the bonding curve is deployed there is no canonical on-chain address. This repo will be updated with a `blockchains/smartchain/assets/<KUN_ADDRESS>/` entry and a corresponding `tokenlist.json` row once launch completes.

---

## Usage

**Embed in a website or dApp** — reference the jsDelivr permalink directly:

```html
<img
  src="https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/logos/peng/peng-256.png"
  alt="PENG"
  width="64" height="64"
/>
```

**Pin to a stable version** — once a release tag is cut, swap `@main` for the tag:

```
https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@v1.0.0/logos/peng/peng-256.png
```

**Consume the token list** — any wallet or aggregator that supports Uniswap token lists can load:

```
https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/tokenlist.json
```

---

## Contributing

See [`docs/BRAND.md`](docs/BRAND.md) for usage guidelines. Content published here is licensed under [CC-BY 4.0](LICENSE) — you are free to share and adapt with attribution.

Official links:
- Website: https://pengdao.org
- Genesis: https://genesis.pengdao.org
- KUN site: https://kun.pengdao.org
- DAO app: https://app.pengdao.org
- Twitter / X: [@pengdao_org](https://x.com/pengdao_org)
- GitHub (protocol): https://github.com/ErenVance/peng-dao
