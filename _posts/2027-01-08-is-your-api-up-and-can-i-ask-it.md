---
published: true
layout: post
title: 'Is Your API Up, and Can I Ask It?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/is-your-api-up-and-can-i-ask-it.png
date: 2027-01-08 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Health
  - Status
  - Monitoring
  - APIs.io
---

When an integration breaks, the first question is always the same. Is it me or is it them? This is the most common of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/) I found in the APIs.io catalog, and 3,573 providers, 22%, have at least one endpoint that helps answer it.

| Endpoint | Providers | Share |
|---|---|---|
| Health, ping or readiness | 2,921 | 18.2% |
| Service status | 727 | 4.5% |
| Version or build | 375 | 2.3% |
| Prometheus-style metrics | 83 | 0.5% |
| Incidents or maintenance | 17 | 0.1% |

## Everyone agrees on /health

The naming here is about as settled as anything in APIs gets. `/health` is the path for nearly 2,000 providers, followed a long way back by `/healthz` and `/ping`. If you're adding one, there's no reason to be creative.

What comes back is less settled. Some return a 200 and nothing else. Some separate being alive from being ready, which is how 371 providers do it, with a `/ready` or `/readyz` endpoint. That split comes from container orchestration, and it's useful to consumers too. A service can be running and still not be able to take your request.

## Health is for machines, status is for me

A health check answers for one service at this moment. A status endpoint should tell me about the whole platform. [Kraken](https://apis.io/providers/kraken/) has a system status operation in its public API, which makes sense for an exchange, where whether you can trade right now is the most important fact there is. [WP Engine](https://apis.io/providers/wpengine/) has a `/status` that reports on the API itself. A few smaller providers go further. MapSource, for example, describes its status endpoint as reading "per-subsystem availability and dataset freshness."

I like that last one a lot. For a data API, up isn't enough. I want to know how old the data is.

## Which version am I talking to?

Only 375 providers have an endpoint for this. [GitLab](https://apis.io/providers/gitlab/) has one because people run their own GitLab, and a client needs to know what it is dealing with. [GitHub](https://apis.io/providers/github/) has `GET /versions`, which lists the API versions you can ask for. If you version your API, that list should be something I can fetch.

## Incidents are almost nowhere

Seventeen providers document their own incidents or maintenance windows as an API. Most run a status page instead, often on a hosted service that has an API of its own. So the data usually exists, but it isn't in the contract, and nothing in the OpenAPI tells you where to look.

If you have a status page, link to it from your health response. It's one extra field, and it connects the two.

## What good looks like

- `GET /health` works without a key, and doesn't count against my limits.
- It says something about the dependencies that matter, without leaking how you're built.
- It tells me the version that is running.
- It links to the status page.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
