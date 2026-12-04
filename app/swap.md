---
description: Mint VUSD or vetBTC by swapping supported assets through the Swap tab.
---

# Swap

The Swap tab lets you swap supported input assets and receive Vetro protocol assets (VUSD or vetBTC) at a targeted 1:1 rate. Minting has no fee. Redeeming has a fee. See [Fees](../mechanics/fees.md) for the current numbers.

## Supported Swap Inputs (Live)

| You Swap | You receive | Status |
|-------------|-------------|--------|
| USDC | VUSD | ✅ Live |
| USDT | VUSD | ✅ Live |
| frxUSD | VUSD | ✅ Live |
| hemiBTC | vetBTC | ✅ Live |
| cbBTC | vetBTC | ✅ Live |
| WBTC | vetBTC | ✅ Live |

> vetETH is **not yet live**. WETH cannot currently be swapped for vetETH.

## How to Swap

1. Open [app.vetro.org](https://app.vetro.org) and connect your wallet
2. Click the **Swap** tab in the top navigation
3. Select the asset you want to swap in (e.g. USDC)
4. Enter the amount you want to convert
5. Confirm the estimated output shown (e.g. VUSD)
6. Click **Swap** and approve the transaction in your wallet
7. Your VUSD or vetBTC will appear in your wallet once the transaction confirms

## Redeeming (Swap Out)

To convert VUSD back to USDC, USDT, or frxUSD:

1. In the Swap tab, toggle to **Redeem** mode
2. Enter the amount of VUSD to redeem
3. Click **Start** — your VUSD goes into the **Redeem Queue**
4. A ~10-block security cooldown begins (120 seconds)
5. Once the cooldown ends, return, select your preferred output stablecoin, and click **Complete your redemption** to receive it

> Whitelisted market makers receive instant single-transaction redemptions with no cooldown.

## Want to Add Your Asset?

If you represent a project and want to discuss integration with Vetro Protocol:
[Speak to the team →](https://vetro.org/speak-to-the-team)
