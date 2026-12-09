---
published: true
layout: post
title: 'The Retry That Charged The Card Twice'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-retry-that-charged-the-card-twice.png
date: '2026-12-10 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Idempotency
  - OpenAPI
---
Agents retry. It is one of the most predictable things about them.

A request times out. A gateway returns a 502. The connection drops halfway through a response. In every one of those cases the agent doesn't know whether its request landed. So it sends it again, which is the right call most of the time.

On a read, a retry costs nothing. On a write, it can cost a lot. The second request charges the card a second time. It sends the same text message twice. It opens a duplicate support ticket. Nobody did anything wrong, and the customer still sees two charges.

## A key that makes a retry safe

The pattern that solves this has been around for years. The client attaches a unique key to a write. If the same key arrives again, the API hands back the original result instead of acting twice. A retry becomes harmless.

The problem for an agent isn't whether you support this. It is whether you say so where it can read it. If the idempotency key lives in a docs paragraph, the agent probably never sends it.

The Idempotency check on [APIs.io](https://apis.io) gives full credit when at least one POST, PUT, PATCH or DELETE in your OpenAPI declares an idempotency header or body field. Docs that describe idempotency earn half. The rule is public in the [rubric](https://apis.io/rating/dimensions/idempotency/).

## Where the market is

This is one of the widest gaps in the whole agent readiness layer. Of the 42,356 providers the check applies to, 41,070 don't get full credit (scored 2026-11-21, rubric 0.28.1). Only 1,286 do, and 1,097 more get partial credit.

That gap is mostly a description problem. Plenty of APIs de-duplicate writes already. Their contracts just don't carry the key.

## What good looks like

[Twilio](https://apis.io/providers/twilio/) is a good one to look at. Its Transcriptions contract declares an `Idempotency-Key` header right on the operation, so an agent generating a request sees it without reading a single page of prose. On APIs.io, scored 2026-12-05, Twilio shows Idempotency as verified.

It isn't alone. [Plaid](https://apis.io/providers/plaid/), [Mastercard](https://apis.io/providers/mastercard/), [Revolut](https://apis.io/providers/revolut/), [PagoPA](https://apis.io/providers/pagopa/) and [Cloudflare](https://apis.io/providers/cloudflare/) all show the verified grade too. It is no accident that so many of those move money. When a duplicate write is a duplicate payment, the key ends up in the contract.

## What the kit gives you

The first question is whether your API already de-duplicates. If it does, this is a contract change. If it doesn't, declaring a key you don't honour is worse than declaring nothing, because an agent will trust it.

The [Idempotency fix kit](https://kits.apievangelist.com/kits/idempotency/) starts with that question. It gives you the exact scoring rule, a way to test what your API does today, a step-by-step fix with starter files, an OpenAPI Overlay that adds the key across your writes without editing your source, a check script that scores your contract the way the scorer does, and notes for the main docs platforms.

Buying a kit doesn't move a score. Publishing the change does, once the public pipeline reads it.

If an agent's retry could cost your customer money, this is the one to do first. [Get the kit here](https://kits.apievangelist.com/kits/idempotency/).
