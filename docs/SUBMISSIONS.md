# Submission Material — CoinGecko / CoinMarketCap / Aggregators

Ready-to-paste metadata for listing `$PENG` on price trackers and aggregators. Update this file when contract state changes (e.g. Treasury balances, proposal count, circulating supply).

---

## $PENG

### Core identifiers

| Field | Value |
|---|---|
| Name | Peng |
| Symbol | PENG |
| Chain | BNB Chain (chainId 56) |
| Contract address | `0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348` |
| Decimals | 18 |
| Token standard | BEP20 / ERC20Votes |
| Max supply | 10,000,000,000 (hard cap, immutable) |
| Initial mint | 1,000,000,000 (10% of max, Genesis airdrop) |
| Launch date | 2026-04-22 |
| Block explorer | https://bscscan.com/token/0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348 |
| Contract verified | Yes |

### Logo

- 200×200 (CoinMarketCap / CoinGecko standard):
  https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/logos/peng/peng-200.png
- 256×256 (Trust Wallet / token list):
  https://cdn.jsdelivr.net/gh/ErenVance/peng-dao-assets@main/blockchains/smartchain/assets/0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348/logo.png

### One-line description

> Governance token of Peng DAO, an on-chain holding group on BNB Chain. ERC20Votes, hard-capped at 10B, fair-launched via a zero-PvP BNB pool.

### Long description (English)

> Peng DAO is a fair-launch on-chain holding group built on BNB Chain. `$PENG` is its governance token — an OpenZeppelin `ERC20Votes` implementation with a 10 billion immutable hard cap.
>
> At Genesis, 1 billion `$PENG` (10%) was minted as a one-shot airdrop to participants of the FairLaunchPool, a zero-PvP BNB raise with a 16 BNB soft cap and a 64 BNB hard cap. The remaining 9 billion is a DAO-controlled mint allowance; every further mint must pass through a Governor proposal with a 12-hour Timelock delay, bounded by the `MAX_SUPPLY` hard cap.
>
> Peng DAO treasury uses OpenZeppelin's standard Governor + TimelockController stack. A 2/3 Guardian multisig holds the Timelock's `CANCELLER` + `DEFAULT_ADMIN` roles as a break-glass. Voting weight derives from `ERC20Votes` delegation; quorum is 4%, voting period is ~12 hours.
>
> Naming references *Zhuangzi · Free and Easy Wandering*: Kun (`$KUN`, a meme tier launched via flap) gathers sentiment in the ocean; Peng (`$PENG`) takes flight and steers the DAO.

### Long description (Chinese)

> 鹏（Peng DAO）是 BNB Chain 上一个公平发射的链上控股集团。`$PENG` 是它的治理代币——基于 OpenZeppelin 的 `ERC20Votes` 实现，合约硬顶 100 亿，部署后不可变更。
>
> Genesis 阶段一次性铸造 10 亿 `$PENG`（10%）空投给 FairLaunchPool 募资参与者。FairLaunchPool 是一个零 PVP 的 BNB 募资合约，软顶 16 BNB、硬顶 64 BNB。剩下 90 亿为 DAO 可动用的 mint 额度，每一笔后续铸币必须经 Governor 提案 + 12 小时 Timelock 延时，受合约硬顶约束。
>
> 治理栈采用 OpenZeppelin 的标准 Governor + TimelockController。一个 2/3 的 Guardian 多签持有 Timelock 的 `CANCELLER` + `DEFAULT_ADMIN` 角色作为应急制动。投票权来自 `ERC20Votes` delegation，Quorum 4%，投票期约 12 小时。
>
> 命名取自《庄子·逍遥游》：鲲（`$KUN`，通过 flap 发射的 meme 层代币）汇聚海洋势能，鹏（`$PENG`）化鸟展翅，掌舵 DAO。

### Tags / categories

`Governance`, `DAO`, `BNB Chain`, `DeFi`

### Official links

| Platform | URL |
|---|---|
| Website | https://pengdao.org |
| Genesis page | https://genesis.pengdao.org |
| KUN site | https://kun.pengdao.org |
| DAO app | https://app.pengdao.org |
| Twitter / X | https://x.com/pengdao_org |
| Telegram | https://t.me/KUN518866 |
| GitHub (protocol) | https://github.com/ErenVance/peng-dao |
| GitHub (assets, this repo) | https://github.com/ErenVance/peng-dao-assets |

### Contract reference

| Contract | Address | Role |
|---|---|---|
| `DAOToken` ($PENG) | `0xF39A59E00Eb953BBa8C63A8b342efB7D3cfc8348` | Governance token |
| `DAOGovernor` | `0x197F788c84188A8D83f3bAa18eb15FC3558Ca0b5` | OZ Governor |
| `TimelockController` | `0xF16953f706b20701d2fB5b2A9D4382Fd530d74Cb` | Treasury + 12h delay |
| Guardian multisig | `0xa5aE137E25d48Ff015386187104877377B8151F7` | Gnosis Safe 1.4.1 (2/3) |
| `FairLaunchPool` | `0x090d771Db6bC5A0171D01ee66CC2B892d218E174` | Genesis BNB raise |

### Governance parameters

- Voting delay: 1 block (~0.75s, flash-loan guard)
- Voting period: 57,600 blocks (~12 hours)
- Proposal threshold: 0
- Quorum: 4% of total supply
- Timelock minimum delay: 12 hours

---

## $KUN

`$KUN` will be launched via [flap](https://docs.flap.sh) after the FairLaunch Genesis closes on **2026-04-29 14:03 UTC**. Once the bonding curve is deployed and (optionally) migrated to PancakeSwap, this file will be updated with the contract address, initial distribution, and launch timestamp.

For now, brand assets are available at `logos/kun/` but there is no canonical `blockchains/smartchain/assets/<KUN_ADDRESS>/` entry.
