---
published: true
layout: post
title: 'Can The Agent Take It Back?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/can-the-agent-take-it-back.png
date: '2026-12-16 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Agent Safety
  - OpenAPI
---
Agents make mistakes. So do the people who instruct them. That isn't a reason to keep agents away from writes. It is a reason to know, before acting, what happens if the action turns out to be wrong.

There are a few safety rails for this. A dry run lets an agent rehearse a write. An idempotency key stops it firing twice. Neither one answers a different question: once this is done, can it be undone? And for how long?

That is the question an agent, or the human approving it, needs answered before it deletes a record, charges a card or deploys a change.

## A way back, and a window

Most APIs that move money or change state already have an answer. There is a refund endpoint. A cancel endpoint. A restore. There is usually a window too: refunds within so many days, cancellation before shipment, a grace period on deletes.

The Documented Reversibility check on [APIs.io](https://apis.io) looks for both in your OpenAPI. A reversal path is an operation with a verb like `cancel`, `refund`, `void`, `reverse`, `undo`, `rollback` or `restore` in its ID, path or summary. A window is a phrase like "within 30 days" or a field like `grace_period`. Both earn full credit. A path with no window earns partial. A window on its own earns nothing, because it is a policy sentence, not a capability. Read-only APIs aren't counted. The rule is public in the [rubric](https://apis.io/rating/dimensions/reversibility-documented/).

## Where the market is

Of the 42,356 providers the check applies to, 42,049 don't get full credit (scored 2026-11-21, rubric 0.28.1). Only 307 do. Another 2,264 get partial credit.

That partial number is the story. Thousands of providers have a reversal operation in their contract. What they leave out is the window. The refund policy is on a web page, and the agent never sees it.

## What good looks like

[Stripe](https://apis.io/providers/stripe/), [Plaid](https://apis.io/providers/plaid/), [Mastercard](https://apis.io/providers/mastercard/), [Visa](https://apis.io/providers/visa/), [Cloudflare](https://apis.io/providers/cloudflare/), [HubSpot](https://apis.io/providers/hubspot/) and [QuickBooks](https://apis.io/providers/quickbooks/) all show reversibility as verified on their APIs.io agent readiness pages, scored 2026-12-05.

Payments dominate that list for an obvious reason. When a mistake costs money, the refund and its deadline get written into the contract. The same discipline works for anyone whose API changes something a customer cares about.

## About a day

This one is mostly naming and writing. Find the operations that undo things. Make sure their names say so. Put the window where the agent will read it, next to the operation, instead of on a policy page.

The [Documented Reversibility fix kit](https://kits.apievangelist.com/kits/reversibility/) gives you the exact scoring rule, a way to list your write operations and see which ones already have a way back, a step-by-step fix with starter files, an OpenAPI Overlay that adds the window language without touching a generated contract, a check script that grades your files the way the scorer does, and variants by operation type.

A kit doesn't move your score. Publishing the change does, once the public pipeline reads it.

Tell the agent what it can take back before it acts. [Get the kit here](https://kits.apievangelist.com/kits/reversibility/).
