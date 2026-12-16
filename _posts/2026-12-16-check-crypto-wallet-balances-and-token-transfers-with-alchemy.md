---
published: true
layout: post
title: 'Check Crypto Wallet Balances And Token Transfers With Alchemy'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/check-crypto-wallet-balances-and-token-transfers-with-alchemy.png
date: 2026-12-16 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Alchemy
  - On-Chain Data & Indexing
  - Blockchain & Digital Assets
  - Web3
  - Blockchain
---

If your business accepts crypto, rewards customers with tokens, or just needs to know what is sitting in a company wallet, you quickly find that a blockchain is a terrible place to look things up. The information is all public, but reading it directly means running your own node and decoding raw data. What you want is to ask "what does this wallet hold?" or "what moved in and out of it last month?" and get a clean answer. [Alchemy](https://apis.io/providers/alchemy/) provides that through APIs, which means your accounting system, your app, or an AI assistant can ask those questions for you.

## What Alchemy does

[Alchemy](https://www.alchemy.com) is a Web3 developer platform. It offers blockchain access through JSON-RPC (the standard way software talks to a blockchain node), plus higher-level Data APIs for NFTs, tokens, transfers, portfolios, prices, webhooks and transaction simulation. It also offers Smart Wallets and account abstraction tools, and dedicated rollup infrastructure. Alchemy says it covers 50+ chains, including Ethereum, Polygon, Arbitrum, Optimism, Base and Solana.

On APIs.io we track the pieces separately: the [Node API](https://apis.io/apis/alchemy/node-rpc/), the [NFT API](https://apis.io/apis/alchemy/nft-api/), the [Transfers API](https://apis.io/apis/alchemy/transfers-api/), the [Portfolio API](https://apis.io/apis/alchemy/portfolio-api/) for multi-chain balances in one call, the [Prices API](https://apis.io/apis/alchemy/prices-api/), [Webhooks (Notify)](https://apis.io/apis/alchemy/webhooks-notify/) for getting told when a wallet moves, and the [Simulation API](https://apis.io/apis/alchemy/simulation-api/) for previewing a transaction before you send it.

## What you can get done

### [On-Chain Data & Indexing](https://apis.io/capabilities/on-chain-data-indexing/)

Indexing means Alchemy has already read the blockchain and organized it so you can query it like a database. For a business, this is the bookkeeping layer: balances, token details and the history of what moved where.

- `POST /getTokenBalances` returns the ERC-20 token balances a wallet holds (ERC-20 is the common standard for fungible tokens such as stablecoins), and can be narrowed to just the tokens you care about.
- `POST /getTokenMetadata` returns a token's name, symbol, decimals and logo, so your reports show "USDC" instead of a long contract address.
- `POST /` with the asset transfers method pulls a wallet's ETH, ERC-20, ERC-721 and ERC-1155 transfers, filtered by address and block range. That is the raw material for reconciling payments.

### [Blockchain & Digital Assets](https://apis.io/capabilities/blockchain-digital-assets/)

One of the biggest obstacles to customers using a blockchain app is that every action costs a small fee, called gas, paid in the chain's own currency. Alchemy's Gas Manager lets your business cover that fee, so customers never need to hold ETH just to use your product.

- `POST /sponsorUserOperation` sponsors the gas for a user's action, or lets them pay it in ERC-20 tokens instead.

Alchemy's [Policies API](https://apis.io/apis/alchemy/alchemy-policies-api/) is where you set the rules for what you are willing to sponsor.

## Ask for it in plain language

We publish 8 conversational overlays for Alchemy on APIs.io. They map everyday questions to the call that answers them, so an AI assistant knows which operation to use. These are the kinds of things you can ask:

- "What token balances does a wallet hold across all chains?"
- "What name, symbol and decimals does a token contract have?"
- "Can I filter transfers by address and block range?"
- "Can I cover gas fees so users never need ETH?"

The [Alchemy Paymaster API phrasing overlay](https://apis.io/overlays/alchemy/alchemy-paymaster-api-phrasing-overlay/) shows how the gas questions map to calls.

## Getting started

Alchemy is a hosted service you call, and you can sign yourself up and start without paying; our [pricing section](https://apis.io/providers/alchemy/#pricing) gathers what we know about costs as usage grows. Start with the [API overview](https://www.alchemy.com/docs/reference/api-overview), then the [NFT API quickstart](https://www.alchemy.com/docs/reference/nft-api-quickstart) and [Transfers API quickstart](https://www.alchemy.com/docs/reference/transfers-api-quickstart). On APIs.io, start with the [Alchemy profile](https://apis.io/providers/alchemy/), then the [Token Balances API](https://apis.io/apis/alchemy/alchemy-token-balances-api/), [Token Metadata API](https://apis.io/apis/alchemy/alchemy-token-metadata-api/) and [Transfers API](https://apis.io/apis/alchemy/transfers-api/).

If you just need to know what your company wallet holds, one balances call with your own address is the place to begin.
