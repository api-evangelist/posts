---
published: true
layout: post
title: 'Add Market Charts And Chart-Based Order Entry With TradingView'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/add-market-charts-and-chart-based-order-entry-with-tradingview.png
date: 2026-12-15 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - TradingView
  - Trading Order Management
  - Capital Markets Trading Management
  - Market Data
  - Fintech
---

If you run a brokerage, a trading app or a financial content site, your customers expect the charts they already know, and more and more they expect to trade right from the chart. Building a charting engine from scratch is years of work. [TradingView](https://apis.io/providers/tradingview/) offers the charts as components you embed, and publishes an API your brokerage implements so traders can place orders and see their positions from inside a TradingView chart. An API is a way for software, or an AI assistant acting for you, to do this work without anyone re-typing orders between screens.

## What TradingView does

TradingView is a charting, social and market-data platform for traders and investors. Its developer offering is mostly ready-made pieces you add to your own product rather than a hosted market-data API: the open-source Lightweight Charts library, the free self-hosted Advanced Charts library with its own Datafeed API for feeding in your prices, the Trading Platform library, and a catalog of copy-paste widgets such as tickers, heatmaps, screeners and economic calendars. For brokerages, it publishes a Broker Integration REST API contract that the broker builds so that order entry and account management work directly from the chart. It also runs an official remote MCP server, in beta, so AI assistants can work with a TradingView account. The site is at [tradingview.com](https://www.tradingview.com/).

One thing is different here from most providers: in the broker integration, you are the one serving the API, and TradingView's chart is the one calling it. The operations below are the contract you implement.

## What you can get done

### [Trading Order Management](https://apis.io/capabilities/trading-order-management/)

This is the order ticket on the chart. A trader drags a line or clicks buy, and the chart sends the order to your brokerage through these calls.

- `POST /accounts/{accountId}/orders` places an order.
- `POST /accounts/{accountId}/previewOrder` previews an order before it is placed, so the trader sees costs first.
- `PUT /accounts/{accountId}/orders/{orderId}` modifies an open order.
- `DELETE /accounts/{accountId}/orders/{orderId}` cancels an order.
- `POST /accounts/{accountId}/orders/cancelAll` cancels every open order at once.
- `POST /accounts/{accountId}/previewClosePosition` previews closing a position.

### [Capital Markets Trading Management](https://apis.io/capabilities/capital-markets-trading-management/)

This is everything the chart shows about the trader's account: which accounts they have, what they can trade, and where their balances and positions stand, kept current as the market moves.

- `GET /accounts` lists the trader's accounts.
- `GET /userInfo` returns who the signed-in trader is.
- `GET /accounts/{accountId}/instruments` lists the instruments an account can trade.
- `GET /accounts/{accountId}/state` returns the account's current state, such as balance.
- `GET /accounts/{accountId}/stream/state` streams account state as it changes.

## Getting started

TradingView is open core: open-source charting plus a commercial hosted product, with self-serve signup. On cost, the [pricing section of the TradingView profile](https://apis.io/providers/tradingview/#pricing) lists a Free plan at $0 forever. Where you start depends on what you are building: the [Lightweight Charts docs](https://tradingview.github.io/lightweight-charts/) if you just need charts in your app, the [Charting Library docs](https://www.tradingview.com/charting-library-docs/) for Advanced Charts and the broker integration, and the [MCP docs](https://www.tradingview.com/mcp/docs) if you want an AI assistant working with TradingView. On the [APIs.io profile](https://apis.io/providers/tradingview/) you can open the individual pieces, such as [Lightweight Charts](https://apis.io/apis/tradingview/tradingview-lightweight-charts/), the [Advanced Charts & Broker API](https://apis.io/apis/tradingview/tradingview-advanced-charts-broker-api/), the [Trading API](https://apis.io/apis/tradingview/tradingview-trading-api/) and the [MCP Server](https://apis.io/apis/tradingview/tradingview-mcp-server/).

If you are a brokerage, read the broker integration contract end to end before writing code, because the order and account calls above are what you will be answering.
