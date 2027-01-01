---
published: true
layout: post
title: 'Get Live Crypto Prices And Automate Trading With Kraken'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/get-live-crypto-prices-and-automate-trading-with-kraken.png
date: 2027-01-01 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Kraken
  - Market & Financial Data
  - Trading
  - Cryptocurrency
  - Exchange
---

Maybe you run a business that holds some crypto, reports on it, or wants to show customers what Bitcoin is worth right now. Maybe you just want your books to stop depending on someone copying prices out of a browser tab. You want live prices, historical charts, and eventually a way to place and check trades without a person clicking through an exchange website every time. [Kraken](https://apis.io/providers/kraken/) can do that through an API, which is a doorway software (or an AI assistant) can call on your behalf to fetch data or take an action.

## What Kraken does

Kraken describes itself as one of the world's largest and longest-running cryptocurrency exchanges, founded in 2011 and headquartered in San Francisco. It offers spot and futures trading, staking and yield through Kraken Earn, NFT marketplace access, over-the-counter (OTC) trading for large block trades, custody for institutions, prime brokerage, and an Embed product that lets partners put Kraken trading inside their own apps. You can find out more on the [Kraken website](https://www.kraken.com/).

What matters for a business reader is that almost all of this is reachable from software. Kraken offers REST APIs (the ordinary request-and-response kind), WebSocket APIs (a connection that stays open and streams updates as they happen), and FIX (the messaging standard banks and trading firms have used for decades).

## What you can get done

### [Market & Financial Data](https://apis.io/capabilities/market-financial-data/)

The first thing most businesses need is trustworthy numbers: what a coin costs right now, which trading pairs exist, and what the price did over the last day or month. Kraken publishes this as public market data, so you can pull prices into a spreadsheet, dashboard, pricing page or accounting system and have them refresh themselves. Before you act on those numbers, you can also ask whether the exchange is up and when maintenance is planned.

- `GET /public/Ticker` — gets the current price information for one or more trading pairs.
- `GET /public/AssetPairs` — lists the trading pairs you can actually trade, such as a coin against the US dollar.
- `GET /public/Assets` — describes the assets Kraken supports.
- `GET /charts/{tickSize}/{symbol}/{interval}` — returns candlestick chart data (open, high, low and close for each period) for a futures contract.
- `GET /public/SystemStatus` — tells you whether the exchange is operating normally.
- `GET /public/MaintenanceSchedule` — shows upcoming maintenance windows.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order, where the answer from one step decides the next. Kraken's workflows on APIs.io are written in Arazzo, an open format for describing these recipes so software and assistants can follow them reliably.

- [Preflight and Place Spot Order](https://apis.io/arazzos/kraken/kraken-preflight-place-spot-order-workflow/) — check system status and the live price, place a spot order, then confirm it.
- [Balance-Aware Spot Buy](https://apis.io/arazzos/kraken/kraken-balance-aware-buy-workflow/) — read your balance and the live price, and only buy if the account is funded.
- [Amend an Open Order](https://apis.io/arazzos/kraken/kraken-amend-open-order-workflow/) — list open orders, change one in place, then confirm the new terms.
- [Cancel and Replace a Spot Order](https://apis.io/arazzos/kraken/kraken-cancel-and-replace-order-workflow/) — inspect an order, cancel it, then place a replacement.
- [Allocate Earn Funds and Confirm](https://apis.io/arazzos/kraken/kraken-earn-allocate-and-confirm-workflow/) — pick an Earn strategy, put funds into it, and wait until the allocation settles.
- [Fund the Futures Wallet from Spot](https://apis.io/arazzos/kraken/kraken-fund-futures-wallet-workflow/) — check your spot balance, move money to the futures wallet, and confirm it arrived.
- [Futures Account Snapshot](https://apis.io/arazzos/kraken/kraken-futures-account-snapshot-workflow/) — pull balances, open positions and recent fills into one risk view.
- [Place a Futures Order](https://apis.io/arazzos/kraken/kraken-place-futures-order-workflow/) — check the contract's status and price, place the order, then confirm it is open.

## Ask for it in plain language

We also publish conversational overlays, which map everyday questions to the API operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions the overlay connects to Kraken's chart data:

- "How do I get candlestick data for a futures contract?"
- "Can I limit futures candles to a start and end time?"

The overlays reach across Kraken's account and authentication APIs too; the [Kraken Account API phrasing overlay](https://apis.io/overlays/kraken/kraken-account-api-phrasing-overlay/) is a good place to see how it works.

## Getting started

Kraken is a hosted service, so you call their endpoints rather than run anything yourself. Reading public prices is a good first step; trading and account data require authenticated keys tied to a Kraken account. For what it costs, see the [pricing section of the Kraken profile](https://apis.io/providers/kraken/#pricing).

- [Spot REST authentication guide](https://docs.kraken.com/api/docs/guides/spot-rest-auth)
- [Spot WebSocket authentication guide](https://docs.kraken.com/api/docs/guides/spot-ws-auth)

On APIs.io you can browse the [Kraken profile](https://apis.io/providers/kraken/), the [Spot WebSocket API v2](https://apis.io/apis/kraken/kraken-spot-websocket-api-v2/), the [Earn API](https://apis.io/apis/kraken/kraken-earn-api-2/) and the [Embed REST API](https://apis.io/apis/kraken/kraken-embed-rest-api/).

If all you need today is a live price in a spreadsheet, start with the ticker call and build toward trading once the numbers are flowing.
