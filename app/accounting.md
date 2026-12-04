---
description: How to read the Accounting tab, which compares the yield that reserves earn with the yield paid to stakers.
---

# Accounting

Accounting is the second tab of the [Analytics](analytics.md) page. It compares two numbers: the yield that the Treasury earns on its reserves, and the yield that the protocol pays to stakers. The difference is the projected net revenue of the protocol.

The tab shows one token at a time. Use the token selector to choose VUSD or vetBTC. The examples on this page use VUSD and sVUSD.

> All revenue numbers on this tab are annualized projections. They use the current reserve balances, the current strategy APYs, and the current staking APR. They are not historical earnings. Actual results will vary as rates, allocations, and staked amounts change.

## Projected Protocol Revenue

| Term | Meaning |
|------|---------|
| **Projected reserve yield** | The yield per year that the reserves would earn at current rates. It is the sum of balance times APY for each strategy. |
| **Reserves** | The funds in yield strategies plus the reserve buffer |
| **Blended APY** | The average APY of the reserves, weighted by balance |
| **Projected sVUSD staker yield** | The yield per year that sVUSD stakers would receive. It is the current sVUSD APR times the amount staked. |
| **Projected net revenue** | Reserve yield minus staker yield. The card also shows this number per month. |
| **Coverage ratio** | Reserve yield divided by staker yield. A value of 1.2 means that the reserve yield is 1.2 times the staker yield. |

The card shows one of three status labels:

1. **Net positive**: the reserve yield is larger than the staker yield.
2. **Net negative**: the reserve yield is smaller than the staker yield. The protocol covers the shortfall.
3. **Breakeven**: the two are equal.

## Projected Revenue Sources

This card splits the projected net revenue into two parts.

| Term | Meaning |
|------|---------|
| **Projected lazy yield** | The yield on reserves that back unstaked VUSD. Formula: (reserves minus staked) times blended APY. See Lazy Yield in [Key Terms](../overview/key-terms.md). |
| **Projected staking spread** | The difference between what the staked part of the reserves earns and what stakers are paid. Formula: staked times (blended APY minus staker APR). It is negative when the staker APR is higher than the blended APY. |

The two parts add up to the projected net revenue.

## Example with Round Numbers

Assume these values:

1. Reserves are $700,000.
2. The blended APY is 4.5%.
3. The amount staked is $250,000.
4. The sVUSD APR is 10%.

Then:

| Line | Calculation | Result |
|------|-------------|--------|
| Projected reserve yield | $700,000 × 4.5% | $31,500 per year |
| Projected staker yield | $250,000 × 10% | $25,000 per year |
| Projected net revenue | $31,500 minus $25,000 | $6,500 per year |
| Coverage ratio | $31,500 ÷ $25,000 | 1.26 |
| Projected lazy yield | ($700,000 minus $250,000) × 4.5% | $20,250 per year |
| Projected staking spread | $250,000 × (4.5% minus 10%) | minus $13,750 per year |

The lazy yield and the staking spread add up to $6,500, which is the projected net revenue.

## Balance Sheet

This is the same card as on the Overview tab. See [How to Read the Balance Sheet](analytics.md#how-to-read-the-balance-sheet).

## Yield Allocation

This card lists the active yield strategies of the Treasury. Strategies are positions in other protocols, such as Morpho vaults, Lagoon vaults, and Curve pools.

| Column | Meaning |
|--------|---------|
| **Strategy** | The name of the strategy |
| **Balance** | The amount of reserves in the strategy |
| **APY** | The current APY of the strategy. It is the native APY that the protocol of the strategy reports, plus the APR of any incentives on the position, such as Merkl campaigns or Stake DAO rewards. |
| **Projected yield / yr** | Balance times APY |

The **reserve buffer** is the part of the reserves that is not in a strategy. It has a 0% APY. It is the liquid part of the Treasury.

If the APY of a strategy is not available, the page shows "-" for that strategy. If that strategy has a balance, the totals that depend on it also show "-".

## Data Source

The cards on this tab read from the public [Vetro API](../developers/api.md). The revenue cards use the `/analytics/net-revenue` endpoint. The Yield allocation card uses the `/analytics/yield` endpoint.
