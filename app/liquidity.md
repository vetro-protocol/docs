---
description: Find the DEX pools that hold Vetro tokens and see their TVL, APR, and rewards.
---

# Liquidity

The Liquidity tab lists the DEX pools that hold a Vetro token: VUSD, sVUSD, vetBTC, or svetBTC. The tab is read only. It shows pool data and links to each DEX. You add liquidity on the DEX itself, not in the Vetro app.

No wallet connection is required to view this tab.

## Summary Cards

| Card | What it shows |
|------|--------------|
| **Total DEX TVL** | The sum of the TVL of all listed pools |
| **24h volume** | The sum of the trading volume of all listed pools over the last 24 hours |

## Pools Table

The table lists pools from four venues: Curve, Uniswap, and Sushi on Ethereum, and BrownFi on Hemi. Pools are sorted by TVL, largest first.

| Column | What it shows |
|--------|--------------|
| **Pool** | The token pair and the venue |
| **Chain** | The network of the pool: Ethereum or Hemi |
| **TVL** | The value of the tokens in the pool, in USD |
| **Pool APR** | The APR from trading fees |
| **Rewards APR** | Extra rewards on top of trading fees, if the pool has any |
| **Add liquidity** | A link that opens the pool on its DEX |

Use the **Filters** menu to filter by chain, token, or venue. The **Only with campaigns** option shows only the pools that have rewards.

## Which Pools Are Listed

1. A pool with rewards is always listed.
2. A pool with no rewards is listed only if its TVL is $500 or more.

Pool addresses, including the pools that are not listed, are on these pages: [Curve Pools](../liquidity/curve-pools.md), [Uniswap](../liquidity/uniswap.md), [SushiSwap](../liquidity/sushi.md), and [BrownFi](../liquidity/brownfi.md).

## How Rewards Work

Rewards come from three sources.

| Source | How to receive it |
|--------|------------------|
| **Curve gauge** | Stake the LP token in the gauge on Curve. Rewards are paid in CRV. Your veCRV balance boosts the rate. |
| **Stake DAO** | Deposit the LP token in the Stake DAO vault of the pool. You receive a boosted CRV rate and do not need veCRV. |
| **Merkl** | No staking is needed. Each Merkl campaign sets which positions receive rewards. |

A Curve gauge reward shows as a range, for example "9% → 23% CRV". The first number is the base rate. The second number is the maximum rate with a full veCRV boost.

Receiving Curve gauge or Stake DAO rewards takes two steps:

1. Click **Add liquidity** and deposit into the pool on its DEX. You receive an LP token.
2. Stake the LP token in one place: the Curve gauge or the Stake DAO vault. You can stake an LP token in only one place at a time.

Click a reward rate in the table to open the page of that reward.

## Risks

Reward rates and APRs change over time. The numbers in the table are current estimates, not promised returns.

The pools run on third party protocols. Providing liquidity has risks, including impermanent loss and smart contract risk on the DEX. Review each pool on its DEX before you deposit.

## Data Source

The pools table reads from the `/liquidity/pools` endpoint of the public [Vetro API](../developers/api.md).
