---
description: How to use the Vetro app to mint, earn, borrow, bridge, and monitor positions.
---

# Using the App

The Vetro app at [app.vetro.org](https://app.vetro.org) is the main interface for interacting with protocol contracts. It organizes user actions into six tabs in the top navigation bar: **Swap**, **Bridge**, **Earn**, **Borrow**, **Liquidity**, and **Analytics**.

## Workflow Summary

| Tab | What you do | Protocol action behind it |
|-----|-------------|--------------------------|
| **Swap** | Swap supported assets, receive VUSD or vetBTC | Gateway mint / swap-in |
| **Bridge** | Move assets across connected chains | LayerZero OFT transfer |
| **Earn** | Stake VUSD into sVUSD for variable yield | ERC-4626 StakingVault deposit |
| **Borrow** | Add collateral, borrow VUSD | AMO CDP via Morpho Blue |
| **Liquidity** | Find DEX pools that hold Vetro tokens | Read only pool data, with links to each DEX |
| **Analytics** | Monitor reserves, supply, staking, and projected revenue | Read only protocol state |

> **Connect your wallet first.** All transactions require a connected wallet. Click **Connect Wallet** in the top-right corner of the app before attempting any transaction. You can view the Liquidity and Analytics tabs without a wallet.
