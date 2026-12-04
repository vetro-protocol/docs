---
description: Monitor protocol reserves, supply, staking, and yield in the Analytics tab.
---

# Analytics

The Analytics tab is a read only dashboard of protocol health. It shows reserves, supply, staking, and yield data. The page shows amounts in USD. No wallet connection is required to view analytics.

## Page Layout

1. **Token selector.** Choose VUSD or vetBTC. Each token has its own Gateway and Treasury, so each has its own numbers.
2. **Two tabs.** The **Overview** tab opens by default and is described on this page. The **Accounting** tab is described on the [Accounting](accounting.md) page.

When you select vetBTC, the card titles show vetBTC and svetBTC in place of VUSD and sVUSD.

## Overview Cards

| Card | What it shows |
|------|--------------|
| **Total Value Locked (TVL)** | The circulating supply of the selected token. The breakdown shows the collateral tokens that back it, at their value in the Treasury. This value includes idle funds and funds in yield strategies. |
| **Balance Sheet** | The collateralization ratio, the reserves, the supply, and the surplus. See the next section. |
| **Historic TVL** | The TVL breakdown over time, with one point per day |
| **VUSD staked** | The amount of VUSD deposited in the sVUSD vault |
| **VUSD on exit cooldown** | The value of the open exit tickets. These are unstake requests that are still in cooldown. |
| **sVUSD / VUSD ratio** | The value of one sVUSD in VUSD, over time. The ratio rises when yield is distributed to the vault. |
| **sVUSD APY** | The current APY of the sVUSD vault, with its history |

The charts have four time ranges: 1 week, 1 month, 3 months, and 1 year.

## How to Read the Balance Sheet

| Row | Meaning |
|-----|---------|
| **Total reserves** | Liquid reserves plus strategic reserves. This is the backing of the token. |
| **Liquid reserves** | The collateral that the Treasury holds, including funds in yield strategies |
| **Strategic reserves** | Shares of the VUSD Meta Vault that the protocol holds. Only VUSD has this row. |
| **VUSD supply** | The circulating supply of VUSD |
| **Surplus** | Total reserves minus supply. If the result is negative, the card shows a deficit. |

The percentage at the top of the card is the **collateralization ratio**: total reserves divided by supply. A value above 100% means that reserves are larger than supply. The card shows one of three labels: Overcollateralized, Fully collateralized, or Undercollateralized.

## APY and APR

The Overview tab shows the sVUSD **APY**. The Accounting tab shows the sVUSD **APR**. Both describe the same rate.

1. The APR is the simple yearly rate.
2. The APY is the same rate with continuous compounding, so it is a little higher.

Example: a 9.99% APR equals a 10.51% APY.

The rate is calculated from the current reward rate of the YieldDistributor contract and the amount staked. It is variable. It is a current estimate, not a promised return.

## Reserve Verification

Reserve data in Analytics is sourced directly from on-chain state. For independent verification, view the core contracts on Etherscan:

| Contract | Address |
|----------|---------|
| VUSD Treasury | [0xC8317A10385BE07901A4c9ee3d06E1D83AE378c9](https://etherscan.io/address/0xC8317A10385BE07901A4c9ee3d06E1D83AE378c9) |
| VUSD | [0xCa83DDE9c22254f58e771bE5E157773212AcBAc3](https://etherscan.io/address/0xCa83DDE9c22254f58e771bE5E157773212AcBAc3) |
| sVUSD | [0x476310E34D2810f7d79C43A74E4D79405bd7a925](https://etherscan.io/address/0x476310E34D2810f7d79C43A74E4D79405bd7a925) |
| vetBTC Treasury | [0xd25a7b0b817fD816d0995eC67fb70e75EE65Bd7F](https://etherscan.io/address/0xd25a7b0b817fD816d0995eC67fb70e75EE65Bd7F) |
| vetBTC | [0xf196C68233464A16CFDa319a47c21f4cECa62001](https://etherscan.io/address/0xf196C68233464A16CFDa319a47c21f4cECa62001) |
| svetBTC | [0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e](https://etherscan.io/address/0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e) |

## Data Source

The cards on this tab read from the public [Vetro API](../developers/api.md). You can read the same numbers with a script or an AI agent.
