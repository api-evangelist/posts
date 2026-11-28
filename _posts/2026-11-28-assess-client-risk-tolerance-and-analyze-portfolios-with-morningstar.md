---
published: true
layout: post
title: 'Assess Client Risk Tolerance And Analyze Portfolios With Morningstar'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/assess-client-risk-tolerance-and-analyze-portfolios-with-morningstar.png
date: 2026-11-28 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Morningstar
  - Suitability & Appropriateness Management
  - Performance Measurement Management
  - AI Model Services
  - Finance
  - Wealth Management
---

If you advise clients on their money, or build software for people who do, two questions come up constantly. Is this investment suitable for this particular client, given how much risk they can stomach? And how has this portfolio actually performed, and why? Answering both by hand means questionnaires on paper, spreadsheets, and a lot of copying numbers between systems. Morningstar, the investment research company, offers APIs for both. An API is a way for your own software, or an AI assistant working for you, to ask Morningstar for an answer directly and get it back in seconds. I keep a profile of Morningstar on [APIs.io](https://apis.io/providers/morningstar/), and this is what it lets you get done.

## What Morningstar does

Morningstar is a Chicago-based investment research and financial market data company. It sells fund and equity data, analyst research, ratings, indexes, and portfolio analytics to financial advisors, asset managers, and fintech companies. Its developer portal documents two large families of APIs, Direct Web Services and Dynamic Services, along with market data for real-time, delayed, and end-of-day prices, a streaming feed for live market data, account aggregation through ByAllAccounts, and a newer surface built for AI agents. You can read more on the [Morningstar website](https://www.morningstar.com/).

## What you can get done

### [Suitability and appropriateness management](https://apis.io/capabilities/suitability-appropriateness-management/)

Regulators expect advisors to show that what they recommend fits the client. "Risk tolerance" is how much ups and downs a client can live with, and a "suitability score" measures how well a proposed investment matches it. Morningstar lets your planning software run the questionnaire, record the result, and score a recommendation, all with a record you can show later.

- `POST /v2/clients/generate-id` creates an identifier for a new client.
- `POST /v2/clients/risks/questionnaires` submits a client's risk tolerance questionnaire answers.
- `GET /v2/clients/risks/questionnaires` returns the history of a client's questionnaire responses.
- `PATCH /v1/clients/risks/questionnaires/{id}/agreed-score` records the risk score the advisor and client agreed on.
- `POST /v2/clients/solutions/calculate-suitability-score` calculates how suitable a proposed solution is for that client.

### [Performance measurement management](https://apis.io/capabilities/performance-measurement-management/)

Clients want to know not just how a portfolio did, but why. "Performance attribution" breaks the return down into what came from which decisions, and a "hypothetical" shows how a portfolio would have performed if you had held it.

- `POST /attribution/calculate` calculates performance attribution for a portfolio over a chosen period.
- `POST /portfolioanalysis/v1/hypo` calculates hypothetical performance for a portfolio.

### [AI model services](https://apis.io/capabilities/ai-model-services/)

Morningstar also exposes an agent, software that takes a question and works out an answer using Morningstar's data, that your own applications can call.

- `POST /morningstar-agent/v1/run` sends the agent a request and gets the result.
- `POST /morningstar-agent/v1/run/stream` does the same, streaming the answer back as it is produced.
- `GET /morningstar-agent/v1/status` checks whether the agent is available.

## Getting started

Morningstar's documentation and API descriptions are public, but credentials come through Morningstar's onboarding process rather than a self-serve signup, so expect to talk to their team. The [market data overview](https://developer.morningstar.com/content/apis/market-data/overview/api-md-apis-overview.md) is a good place to start, along with the guides to [price quotes](https://developer.morningstar.com/content/apis/market-data/price-quote/api-md-price-quotes.md) and [time and sales](https://developer.morningstar.com/content/apis/market-data/time-sales/api-md-time-sales.md). Morningstar also publishes a [streaming client](https://github.com/Morningstar/morningstar-streaming-client) and a [snapshot client](https://github.com/Morningstar/morningstar-snapshot-client) on GitHub.

On APIs.io you can browse the [Morningstar profile](https://apis.io/providers/morningstar/) and individual APIs such as the [Risk Profiler API](https://apis.io/apis/morningstar/morningstar-risk-profiler-api/), the [Portfolio Analysis APIs](https://apis.io/apis/morningstar/morningstar-portfolio-analysis-api/), the [Financial Planning APIs](https://apis.io/apis/morningstar/morningstar-financial-planning-apis/) and the [AI Insights API](https://apis.io/apis/morningstar/morningstar-ai-insights-api/).

If your advisors still run risk questionnaires on paper, start with the questionnaire and suitability calls and put the answers where your planning software can see them.
