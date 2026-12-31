---
published: true
layout: post
title: 'Pull Stock, Options, Forex And Crypto Market Data Into Your Apps With Massive'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-stock-options-forex-and-crypto-market-data-into-your-apps-with-massive.png
date: 2026-12-31 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Massive
  - Market & Financial Data
  - Market Data
  - Finance
  - Fintech
---

If your business runs on prices, you need them in your own software, not in a browser tab someone keeps refreshing. Maybe you are building a trading dashboard, pricing a portfolio at the end of each day, converting currencies for invoices, or watching a crypto pair for a client. Copying numbers out of a charting site does not scale and it is easy to get wrong. [Massive](https://apis.io/providers/massive-com/), the company formerly known as Polygon.io, sells market data through an API, which is a way for your software, or an AI assistant working for you, to ask for the exact prices and history you need and get them back in a form a program can use.

## What Massive does

Massive provides real-time and historical market data across US stocks, options, indices, forex, cryptocurrencies and futures. Polygon.io rebranded as Massive in early 2026, so you will still see the Polygon name on many of its APIs and docs. The data comes through REST endpoints, where you ask a question and get an answer, and WebSocket streams, where prices are pushed to you as they change, plus an S3 flat files product for bulk downloads. Plans are tiered subscriptions for retail developers, with Business contracts for companies that redistribute the data or need exchange-licensed feeds. You can learn more on the [Massive website](https://massive.com).

## What you can get done

### Get market and financial data into your own tools

The heart of Massive is [market and financial data](https://apis.io/capabilities/market-financial-data/): published prices, reference data and history that other applications consume. There are no trading or brokerage operations here; it is the data your own systems make decisions with. As one example of how specific the calls get, futures price history is a single request:

- `GET /futures/v1/aggs/{ticker}` gets price bars for a futures contract. An aggregate, or "bar," is the open, high, low and close price over a window of time, like one minute or one day.

The same pattern of aggregates, trades, quotes and snapshots repeats across each asset class, and Massive organizes them into separate APIs so you only pick up what you need:

- The [Stocks API](https://apis.io/apis/massive-com/polygonio-stocks-api/) covers US equities, with minute, hour and day bars, trades, NBBO quotes (the best bid and offer across exchanges), snapshots, splits, dividends and financials.
- The [Options API](https://apis.io/apis/massive-com/polygonio-options-api/) covers OPRA-licensed options data, including contract reference and option chains.
- The [Forex API](https://apis.io/apis/massive-com/polygonio-forex-api/) covers real-time and historical prices for 1,000+ currency pairs.
- The [Crypto API](https://apis.io/apis/massive-com/polygonio-crypto-api/) covers crypto pairs across major exchanges, including level-2 order books, which show the stack of buy and sell orders waiting at each price.
- The [Indices API](https://apis.io/apis/massive-com/polygonio-indices-api/) and [Futures API](https://apis.io/apis/massive-com/polygonio-futures-api/) round out the asset classes.

### Watch prices as they move

When a delayed answer is not good enough, the [WebSocket API](https://apis.io/apis/massive-com/websocket-api/) streams trades, quotes and aggregates per asset class. You connect once with your API key, subscribe to the channels you care about, and the updates arrive on their own.

### Add context: markets, news and tickers

Prices alone rarely tell the whole story. The [Markets API](https://apis.io/apis/massive-com/massive-com-markets-api/) tells you about exchanges, holidays and whether markets are open, the [News API](https://apis.io/apis/massive-com/massive-com-news-api/) returns news by ticker, and the [Tickers API](https://apis.io/apis/massive-com/massive-com-tickers-api/) handles ticker reference and metadata, so your software knows what a symbol actually is.

## Workflows that put it together

A workflow is a recipe of several API calls run in order to finish one job. Massive's are written in Arazzo, an open format for describing those recipes:

- [Polygon Corporate Actions Review](https://apis.io/arazzos/massive-com/polygon-corporate-actions-workflow/) resolves a ticker, then lists its stock splits and dividend history.
- [Polygon Market-Gated Stock Daily Snapshot](https://apis.io/arazzos/massive-com/polygon-market-gated-stock-daily-workflow/) checks whether the US market is open, then pulls a stock's daily open and close and its previous close.
- [Polygon Options Chain Scan](https://apis.io/arazzos/massive-com/polygon-options-chain-scan-workflow/) resolves an underlying stock's details, scans its options chain and reads its previous close.
- [Polygon Forex Pair Analysis](https://apis.io/arazzos/massive-com/polygon-forex-pair-analysis-workflow/) reads a currency pair's last quote, converts an amount and pulls its price bars.
- [Polygon Crypto Pair Analysis](https://apis.io/arazzos/massive-com/polygon-crypto-pair-analysis-workflow/) snapshots a crypto pair, pulls its price bars and reads its level-2 order book.
- [Polygon Grouped Market Scan](https://apis.io/arazzos/massive-com/polygon-grouped-market-scan-workflow/) checks market status, pulls daily bars for all US stocks at once and profiles one symbol.
- [Polygon Index Analysis](https://apis.io/arazzos/massive-com/polygon-index-analysis-workflow/) snapshots an index, pulls its bars and reads its previous close.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to Massive's operations, so an assistant knows which call answers which question:

- Can I get OHLC bars for a futures contract over a time window?
- What resolutions are available for futures aggregate bars?

There are overlays across Massive's APIs, from stock corporate actions to crypto bars. You can see how the mapping works in the [Massive Crypto Aggregates API phrasing overlay](https://apis.io/overlays/massive-com/massive-com-crypto-aggregates-api-phrasing-overlay/) and the [Corporate Actions API phrasing overlay](https://apis.io/overlays/massive-com/massive-com-corporate-actions-api-phrasing-overlay/).

## Getting started

Massive is a paid, hosted service you call with an API key. Plans start from what you need, and the [pricing section of the Massive profile](https://apis.io/providers/massive-com/#pricing) lays them out; Stocks Advanced, for example, is $199/month. The [getting started guide](https://polygon.io/docs/getting-started) covers authentication, and the [stocks documentation](https://polygon.io/docs/stocks), [options documentation](https://polygon.io/docs/options) and [WebSocket getting started guide](https://polygon.io/docs/stocks/ws_getting-started) take it from there. On APIs.io, start with the [Massive profile](https://apis.io/providers/massive-com/), then the [Stocks API](https://apis.io/apis/massive-com/polygonio-stocks-api/) and the [Forex API](https://apis.io/apis/massive-com/polygonio-forex-api/). If end-of-day pricing is the job eating your team's time, start with the daily snapshot workflow and build out from there.
