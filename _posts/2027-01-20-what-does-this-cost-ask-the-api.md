---
published: true
layout: post
title: 'What Does This Cost? Ask the API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-does-this-cost-ask-the-api.png
date: 2027-01-20 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Pricing
  - Plans
  - Billing
  - APIs.io
---

Pricing pages are built for a person who is deciding whether to buy. They've got three columns, a toggle for annual billing, and a button that says contact sales. None of that helps software that needs to know what the next call will cost.

This is the fourth of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/). 975 providers in the APIs.io catalog, 6%, have an endpoint that helps with it.

| Endpoint | Providers | Share |
|---|---|---|
| Price list or plans | 614 | 3.8% |
| My plan or billing | 507 | 3.2% |

This is the family I trust least as a count. A `/plans` endpoint on a billing platform can be about the plans its customers sell, not what the platform charges. I took out what I could, but some of those are still in the first row. [Stripe](https://apis.io/providers/stripe/) is an example. Its `/v1/plans` is the product, and it's a good one, but it won't tell you what Stripe costs.

## Two different questions

What do you charge, and what am I paying? Only 146 providers have an endpoint for both.

The first should be public. AlterLab describes its pricing endpoint as a "machine-readable price list," and Voygr calls its own "the public credit rate card." Those descriptions say exactly what I'm looking for. They're small companies, and they're ahead of most of the big ones on this.

The second belongs to the account. [ElevenLabs](https://apis.io/providers/elevenlabs/) returns your subscription, and so does [Mistral](https://apis.io/providers/mistral/). With that, an integration can check whether a feature is in the plan before calling it, and tell somebody to upgrade in plain language, not with an error code.

## Why this is moving

Agents are starting to choose between services while they work, and some of them carry a budget. To compare two providers, an agent needs prices it can read. If yours are only on a web page, it will scrape the page and maybe get it wrong, or it will go with the provider that gave it a number.

It shows up in the data. Of the providers that publish something for agents, 15% have a price list in the API. For everybody else it's 3%.

## What good looks like

- `GET /pricing` is public and matches the pricing page, because both come from the same place.
- Prices are per unit, with the unit named, the currency stated and a date they took effect.
- `GET /billing` or `/subscription` says what plan this account is on and what it includes.
- Contact sales is a value in the data. If I need to talk to someone, tell me that in the response.

Put this next to [usage](/2027/01/15/what-have-i-used-and-what-do-i-have-left/) and you have the arithmetic. What I've used, times what it costs, is what I owe. 417 providers have an endpoint on both sides of that. Everyone else leaves it for the invoice.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
