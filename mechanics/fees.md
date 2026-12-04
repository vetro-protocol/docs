---
description: The current fee schedule for Vetro swap and earn products.
---

# Fees

This page lists the fees that the Vetro protocol charges on its swap and earn products. Fees can change. Any change will be published on this page.

Last updated: December 4, 2026.

## Fee Schedule

| Product | Action | Fee |
|---------|--------|-----|
| VUSD | Mint (swap in) from USDC, USDT, or frxUSD | 0% |
| VUSD | Redeem (swap out) to USDC, USDT, or frxUSD | 0.07% (7 bps) |
| vetBTC | Mint (swap in) from WBTC, cbBTC, or hemiBTC | 0% |
| vetBTC | Redeem (swap out) to WBTC, cbBTC, or hemiBTC | 0.15% (15 bps) |
| sVUSD | Stake and unstake | 0% |
| svetBTC | Stake and unstake | 0% |
| VUSDx (not yet live) | Deposit and withdraw | 0% |
| vetBTCx (not yet live) | Deposit and withdraw | 0% |

## How the Redeem Fee Works

The redeem fee is taken from the amount that you receive.

Example: you redeem 10,000 VUSD for USDC at a 1:1 rate. The fee is 7 VUSD. You receive 9,993 USDC.

The app shows the amount that you will receive before you confirm a transaction.

## Hemi Earn

Hemi Earn deposits and withdrawals use the same VUSD and vetBTC Gateways. The mint and redeem fees in the table above apply.

## Verify On Chain

Fees are stored in the Gateway contracts, per input or output token, in basis points (1 bps = 0.01%). Anyone can read the current values with `mintFee(token)` and `redeemFee(token)`.

| Gateway | Address |
|---------|---------|
| VUSD Gateway | [0xDaD503f8B9d42bb7af3AfC588358D30163e4416F](https://etherscan.io/address/0xDaD503f8B9d42bb7af3AfC588358D30163e4416F) |
| vetBTC Gateway | [0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB](https://etherscan.io/address/0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB) |
