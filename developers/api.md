---
description: The public Vetro API. Read protocol data over HTTP, for integrators, dashboards, and AI agents.
---

# Vetro API

The Vetro API serves the data that the Vetro app shows. It is public. Outside developers, dashboards, and AI agents can use it to read Vetro data.

| Item | Value |
|------|-------|
| **Base URL** | `https://api.vetro.org` |
| **Method** | `GET` |
| **Response format** | JSON |
| **API key** | Not needed |
| **Full reference** | [API README on GitHub](https://github.com/vetro-protocol/vetro-monorepo/blob/master/api/README.md) |

This page is a summary. The API README is the source of truth. It has every endpoint, every field, and a sample response for each one.

> The pages at app.vetro.org are built in the browser. A script or an AI agent that fetches the HTML of an app page gets no data. Use the API to read the same numbers.

## Quick Start

Read the current staking APY of each staking vault:

```sh
curl https://api.vetro.org/variable-stake/apy
```

Sample response:

```json
{
  "0x476310E34D2810f7d79C43A74E4D79405bd7a925": { "apy": 9.95 },
  "0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e": { "apy": 5.12 }
}
```

The keys are the staking vault addresses. The first is sVUSD. The second is svetBTC. An `apy` of `9.95` means 9.95%.

## Addresses for the URL Paths

Most endpoints take a Gateway address or a staking vault address in the path.

| Name | Type | Address |
|------|------|---------|
| VUSD Gateway | `:gatewayAddress` | `0xDaD503f8B9d42bb7af3AfC588358D30163e4416F` |
| vetBTC Gateway | `:gatewayAddress` | `0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB` |
| sVUSD | `:stakingVaultAddress` | `0x476310E34D2810f7d79C43A74E4D79405bd7a925` |
| svetBTC | `:stakingVaultAddress` | `0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e` |

The borrow endpoints take a Morpho Blue market ID.

| Market | `:marketId` |
|--------|-------------|
| hemiBTC / VUSD | `0x55609be688a4d96e715bfe39969133bd4e7f83db4f77bb06216109189a11f2e5` |
| WETH / VUSD | `0x7d1306d23f9f1e419697b8275001db9ea74b3c75190a7db8f5d81fed2fb94561` |

History endpoints take a `:period`. The valid values are `1w`, `1m`, `3m`, and `1y`.

## Units

1. **Token amounts are raw integers in a string.** VUSD, sVUSD, vetBTC, and svetBTC have 18 decimals. Divide by 10^18 to get the amount in tokens. Example: `"11425000000000000000000000"` is 11,425,000 VUSD.
2. **Collateral amounts use the decimals of the collateral token.** The `/analytics/treasury` endpoint returns `tokenDecimals` for each token. USDC and USDT have 6 decimals.
3. **APY and APR values are percentages.** A value of `4.87` means 4.87%. One exception: `/borrow/:marketId/apr-history` returns a fraction, so `0.0308` means 3.08%.
4. **Pool data is already scaled.** The `/liquidity/pools` endpoint returns coin amounts in token units and values in USD.
5. **Timestamps differ by endpoint.** History endpoints use milliseconds. Oracle and ticket fields use seconds. The README states the unit of each field.

## Endpoints

### Protocol Analytics

| Endpoint | Returns |
|----------|---------|
| `/analytics/balance-sheet/:gatewayAddress` | Reserves, supply, surplus, and collateralization ratio |
| `/analytics/tvl/:gatewayAddress` | Circulating supply of the token |
| `/analytics/staked/:gatewayAddress` | Amount in the staking vault |
| `/analytics/treasury/:gatewayAddress` | Treasury holdings per collateral token, with strategies and oracle prices |
| `/analytics/yield/:gatewayAddress` | Yield allocation: each strategy with its balance, APY, and projected yield |
| `/analytics/net-revenue/:gatewayAddress` | Projected reserve yield, staker yield, and net revenue |
| `/analytics/tvl-history/:gatewayAddress/:period` | TVL history, one record per day |

### Staking

| Endpoint | Returns |
|----------|---------|
| `/variable-stake/apy` | Current APY of each staking vault |
| `/variable-stake/apy-history/:stakingVaultAddress/:period` | APY history |
| `/variable-stake/share-value-history/:stakingVaultAddress/:period` | Value of one share in the underlying token, over time |
| `/variable-stake/total-deposits-history/:stakingVaultAddress/:period` | Total deposits in the vault, over time |
| `/variable-stake/composition/:stakingVaultAddress` | The reserves behind the vault deposits, by strategy and token |
| `/variable-stake/exit-queue/:gatewayAddress` | Number and value of open exit tickets |

### Liquidity

| Endpoint | Returns |
|----------|---------|
| `/liquidity/pools` | DEX pools that hold a Vetro token, with TVL, APR, volume, and rewards |

By default, this endpoint leaves out pools that have no rewards and a TVL below $500. It accepts two query parameters:

| Parameter | Effect when `true` |
|-----------|--------------------|
| `includeLowTvl` | Returns every pool |
| `includeRanges` | Adds one row for each tracked price range of a concentrated liquidity pool |

### Borrow

| Endpoint | Returns |
|----------|---------|
| `/borrow/:marketId/apr-history/:period` | Borrow APR history of a market |
| `/borrow/:marketId/collateral-assets` | Amount of collateral in a market |

### Wallet Data

These endpoints take a wallet address.

| Endpoint | Returns |
|----------|---------|
| `/variable-stake/cost-basis/:address` | Cost basis of the wallet in each staking vault |
| `/variable-stake/exit-tickets/:address` | Exit tickets of the wallet |
| `/variable-stake/rewards/:address` | Merkl rewards of the wallet, per staking vault |

The README also documents the Hemi Earn and veVETRO endpoints.

## App Pages and Their Endpoints

| App page | Card | Endpoint |
|----------|------|----------|
| Analytics, Overview | Total Value Locked (TVL) | `/analytics/tvl` and `/analytics/treasury` |
| Analytics, Overview | Balance Sheet | `/analytics/balance-sheet` |
| Analytics, Overview | Historic TVL | `/analytics/tvl-history` |
| Analytics, Overview | Staked | `/analytics/staked` |
| Analytics, Overview | Exit cooldown | `/variable-stake/exit-queue` |
| Analytics, Overview | Share ratio | `/variable-stake/share-value-history` |
| Analytics, Overview | APY | `/variable-stake/apy-history` |
| Analytics, Accounting | Projected protocol revenue and revenue sources | `/analytics/net-revenue` |
| Analytics, Accounting | Yield allocation | `/analytics/yield` |
| Liquidity | Pools table | `/liquidity/pools` |

## Examples

Read the VUSD balance sheet:

```sh
curl https://api.vetro.org/analytics/balance-sheet/0xDaD503f8B9d42bb7af3AfC588358D30163e4416F
```

Sample response:

```json
{
  "ratio": 100.04,
  "strategicReserves": "10000000000000000000",
  "supply": "11425000000000000000000000",
  "surplus": "4997580000000000000000",
  "total": "11429997580000000000000000",
  "treasuryTotal": "11429987580000000000000000"
}
```

In this sample, `ratio` is the collateralization ratio in percent. `supply` is 11,425,000 VUSD. `surplus` is about 4,997.58 VUSD.

Read every DEX pool, including small pools and price ranges:

```sh
curl "https://api.vetro.org/liquidity/pools?includeLowTvl=true&includeRanges=true"
```

## Errors

| Status | Meaning |
|--------|---------|
| `400` | The address, market ID, period, or query parameter is malformed |
| `404` | The address is not a known Gateway, staking vault, or market. Wallet endpoints also return `404` for a malformed address. |
| `500` | A data source failed and no cached value is available |

## Data Freshness

1. Most responses are cached for 1 to 5 minutes.
2. History endpoints have one point per UTC day, plus a live point for today.
3. The API reads on chain data and third party sources, such as Curve, Morpho, Merkl, and Stake DAO. If a source fails, the API can serve the last good value for up to 24 hours.
4. Revenue and yield figures are projections from current rates. They are not historical earnings.
5. The contracts on chain are the final source of truth. See [Deployed Addresses](deployed-addresses.md).

## For AI Agents

1. Read data with a plain `GET` request. No key, login, or browser is needed.
2. Do not fetch the app pages for data. Use the endpoints on this page.
3. These docs are available as Markdown. Add `.md` to the URL of any docs page. The index of all pages is at [docs.vetro.org/llms.txt](https://docs.vetro.org/llms.txt).
4. To read contract state or to build transactions, use the command line tool described in the next section.

## Command Line Tool

`vetro-cli` is a command line tool for agents and users. It is published on npm as [`@vetro-protocol/cli`](https://www.npmjs.com/package/@vetro-protocol/cli).

1. It reads Vetro contract state through an Ethereum RPC endpoint.
2. It builds transaction data for actions such as mint, redeem, stake, and borrow.
3. It prints JSON.
4. It does not hold keys. It does not sign or send transactions. The user or agent signs and sends the transaction data with their own wallet.

See the [CLI README on GitHub](https://github.com/vetro-protocol/vetro-monorepo/blob/master/packages/cli/README.md) for the list of commands.
