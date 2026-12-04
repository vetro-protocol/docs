---
description: All deployed contract addresses. Source of truth is GitHub Issue #111.
---

# Deployed Addresses

> Source of truth: [GitHub Issue #111](https://github.com/vetro-protocol/vetro-contracts/issues/111)
>
> Implementation and proxy admin addresses come from the [`releases/` folder](https://github.com/vetro-protocol/vetro-contracts/tree/main/releases) of the contracts repo (release 1.1.1).
>
> DEX pool, gauge, and Stake DAO vault addresses are on the pages of the Liquidity & Integrations section, starting with [Curve Pools](../liquidity/curve-pools.md).

Last updated: December 4, 2026.

## VUSD — Ethereum Mainnet

| Contract | Address |
|----------|---------|
| VUSD (PeggedToken) | [0xCa83DDE9c22254f58e771bE5E157773212AcBAc3](https://etherscan.io/address/0xCa83DDE9c22254f58e771bE5E157773212AcBAc3) |
| sVUSD (StakingVault) | [0x476310E34D2810f7d79C43A74E4D79405bd7a925](https://etherscan.io/address/0x476310E34D2810f7d79C43A74E4D79405bd7a925) |
| Gateway | [0xDaD503f8B9d42bb7af3AfC588358D30163e4416F](https://etherscan.io/address/0xDaD503f8B9d42bb7af3AfC588358D30163e4416F) |
| Treasury | [0xC8317A10385BE07901A4c9ee3d06E1D83AE378c9](https://etherscan.io/address/0xC8317A10385BE07901A4c9ee3d06E1D83AE378c9) |
| YieldDistributor | [0x55745265Ba172378cf45d224F09F0673cB470cef](https://etherscan.io/address/0x55745265Ba172378cf45d224F09F0673cB470cef) |
| YieldManager | [0x964d0E0C1fc7eCB2061A4e7e011e3F2406daC33e](https://etherscan.io/address/0x964d0E0C1fc7eCB2061A4e7e011e3F2406daC33e) |
| Deployer | [0xE173b056eF552c7322040703dDfC1e0638A575d3](https://etherscan.io/address/0xE173b056eF552c7322040703dDfC1e0638A575d3) |
| Multisig (Safe) | [0x6649Ddb5c7e52348b73c8bBdD2A1cbA630b7AaEA](https://app.safe.global/home?safe=eth:0x6649Ddb5c7e52348b73c8bBdD2A1cbA630b7AaEA) |

The Multisig (Safe) is the owner of both the VUSD contracts and the vetBTC contracts.

### Gateway Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0xDaD503f8B9d42bb7af3AfC588358D30163e4416F` |
| Implementation | `0x07Ee70DFd5a74d4a038Ff6AAE1d31Ca2C71F4DF1` |
| Proxy Admin | `0x83B2435d9A30b7463B3Ba997ba47a14B73149e2A` |

### StakingVault Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0x476310E34D2810f7d79C43A74E4D79405bd7a925` |
| Implementation | `0x91EDc1F7b0ab6357A85b4D228A00CA68fd2B0661` |
| Proxy Admin | `0x3912505880b9b8F0Ac2531cde9428994a7728aa3` |

### YieldDistributor Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0x55745265Ba172378cf45d224F09F0673cB470cef` |
| Implementation | `0x25282D8ADf54a8a37c02017E73797f17AfDd132d` |
| Proxy Admin | `0xDd751f2B4FA3445C7befa39cf981b6bEc1FeB1B1` |

## vetBTC — Ethereum Mainnet

| Contract | Address |
|----------|---------|
| vetBTC (VetBTC) | [0xf196C68233464A16CFDa319a47c21f4cECa62001](https://etherscan.io/address/0xf196C68233464A16CFDa319a47c21f4cECa62001) |
| svetBTC (SVetBTC) | [0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e](https://etherscan.io/address/0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e) |
| VetBTCGateway | [0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB](https://etherscan.io/address/0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB) |
| VetBTCTreasury | [0xd25a7b0b817fD816d0995eC67fb70e75EE65Bd7F](https://etherscan.io/address/0xd25a7b0b817fD816d0995eC67fb70e75EE65Bd7F) |
| VetBTCYieldDistributor | [0xd74bcf1299176E98899bA2e86dD2C9aE089F5276](https://etherscan.io/address/0xd74bcf1299176E98899bA2e86dD2C9aE089F5276) |
| VetBTCYieldManager | [0x7E8Ca0594457C944C7b07dF7b9ba1C06360994ba](https://etherscan.io/address/0x7E8Ca0594457C944C7b07dF7b9ba1C06360994ba) |

### VetBTCGateway Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0xCBA2Ffa0AC52d7871a4221a871793Eb788013faB` |
| Implementation | `0x07Ee70DFd5a74d4a038Ff6AAE1d31Ca2C71F4DF1` |
| Proxy Admin | `0xb93D985Ad99b4a161C55AAe00d913e7c7C7324b3` |

### svetBTC (StakingVault) Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0x0cB9D84d4bcEc8d3D5B2d99a6F07f4605325987e` |
| Implementation | `0x91EDc1F7b0ab6357A85b4D228A00CA68fd2B0661` |
| Proxy Admin | `0x6b22df8Ec4d674e7B439833b7828b45A2aaAb25B` |

### VetBTCYieldDistributor Proxy Details
| Field | Address |
|-------|---------|
| Proxy | `0xd74bcf1299176E98899bA2e86dD2C9aE089F5276` |
| Implementation | `0x25282D8ADf54a8a37c02017E73797f17AfDd132d` |
| Proxy Admin | `0xe419724cd740E6033AE3f69f027dfFC70eEf6f5e` |

## VUSD OFT — Multichain

| Network | Address |
|---------|---------|
| Ethereum (OFT Adapter) | [0xFc8Acf5ef1E8839Ec94151740CfEd95D7E579Afb](https://etherscan.io/address/0xFc8Acf5ef1E8839Ec94151740CfEd95D7E579Afb) |
| Hemi | `0xD3599AE62EE280709A22268a46d23164214e345B` |
| Arbitrum | `0xCE2c108fB49551f6d27BBb529Ad1938835ac3574` |
| Base | `0x8a654093e21703afc8d038FF253A3c974C5C2957` |
| Optimism | `0xb591169E6508983CC6618738cC73c9F09c38dE14` |
| BNB | `0x10061d0593441Ff74536158592e1Be3F4C7B180C` |

## sVUSD OFT — Multichain

| Network | Address |
|---------|---------|
| Ethereum (OFT Adapter) | [0x968563eeD04e0289ccC79d7029bFc79F040605f0](https://etherscan.io/address/0x968563eeD04e0289ccC79d7029bFc79F040605f0) |
| Hemi | `0xfe875CC86cC6BC2E93ab330D6b2c408C3Cd79710` |
| Arbitrum | `0x50c580227764b621c0433bB6Ab756C781c495ce7` |
| Base | `0xb174750002068862Dfe7DF38F974a950F189386a` |
| Optimism | `0x92273Ca3356379C2fe870FE3805cc5e7aB6d19c6` |
| BNB | `0xC141B66eE4262Ba46Ea29578955C274fD4A96515` |

## vetBTC OFT — Multichain

| Network | Address |
|---------|---------|
| Ethereum (OFT Adapter) | [0x63413dA01EE7E1cec9d51EE27B3FAf81d786821c](https://etherscan.io/address/0x63413dA01EE7E1cec9d51EE27B3FAf81d786821c) |
| Hemi | `0xfF16E26B7fFCf24c378D57DF536dC5eC104a7dE4` |
| Arbitrum | `0x0b874b240eF6D9d9543dBDEB224CDDC4BA71FD0f` |
| Base | `0x605EDFDA1EA02cE9d2d2702e31064867F67aF043` |
| Optimism | `0x974af4a481895FB9A29829F87980088f6B93E1DF` |
| BNB | `0xD46ac62F9C145B64146AFadB848476B209b6b420` |

## svetBTC OFT — Multichain

| Network | Address |
|---------|---------|
| Ethereum (OFT Adapter) | [0x010F0Bd6576949e6ac6eEa11Ed8C535388340e94](https://etherscan.io/address/0x010F0Bd6576949e6ac6eEa11Ed8C535388340e94) |
| Hemi | `0xD8D63De3b64bd06d99F8F5AD8B78Ed2fE7525eC0` |
| Arbitrum | `0x54181404A037757eb5271Ee4a02CA51844f25eaA` |
| Base | `0x781aea37b81F3CF3Fb9a97E9568BdAF36d2DEF3d` |
| Optimism | `0x62D2A7D31e8a61a7aCD472c98c657E053EB01b96` |
| BNB | `0x37D8C0AFeeF48AA9D925475CF6c73E4D8c74d931` |

## Whitelisted Collateral Tokens

### VUSD Gateway
| Token | Address | Vault | Oracle |
|-------|---------|-------|--------|
| USDC | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` | `0xe3DA4B83C9dd4c4D185ecE42077462b3F35c454a` | `0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6` |
| USDT | `0xdAC17F958D2ee523a2206206994597C13D831ec7` | `0x6d134cAAD0CA29Cd6ea145f6C0DC766076690547` | `0x3E7d1eAB13ad0104d2750B8863b489D65364e32D` |
| frxUSD | `0xCAcd6fd266aF91b8AeD52aCCc382b4e165586E29` | `0xBd44B65cE2b7c736724E0AE7e008CE3Fb00697d8` | `0x9B4a96210bc8D9D55b1908B465D8B0de68B7fF83` |


### vetBTC Gateway
| Token | Address | Vault | Oracle |
|-------|---------|-------|--------|
| WBTC | `0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599` | `0x30c410D92e54B2b492D725D6CEBed98891817C91` | `0xfdFD9C85aD200c506Cf9e21F1FD8dd01932FBB23` |
| cbBTC | `0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf` | `0xD954d72D885f8409bCBe3f15ad2fc3EcA4a5Ba33` | `0x33F1E44DB47400C9BD6221962712D882Adb8fFA6` |
| hemiBTC | `0x06ea695B91700071B161A434fED42D1DcbAD9f00` | `0x54b8a87c9f85Dd2515CaAE1fad2dd85199900076` | `0x7Ff41654D1551F01E622e2b1050EA027a3A6C9dc` |
