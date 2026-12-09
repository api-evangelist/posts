---
published: true
layout: post
title: 'Can an Agent Find Your Checkout?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/can-an-agent-find-your-checkout.png
date: '2026-12-19 13:00:00 +0000'
author: Kin Lane
tags:
  - Agent Readiness
  - Agentic Commerce
  - Payments
  - Fix Kits
---
A buyer's agent has been told to purchase something. It lands on your domain. It now has to answer three questions without a person: do you sell to agents at all, which protocol do you speak, and where are your checkout endpoints?

If the answers are only on a marketing page, the agent has to scrape and guess. Most agents won't. They'll move on to a seller that answers in a form they can read.

## A file at a known address

Two protocols answer those questions with a document at a well-known path on your domain. UCP, the Universal Commerce Protocol, lives at `/.well-known/ucp`. ACP, the Agentic Commerce Protocol, lives at `/.well-known/acp.json`. They describe the same capability in different shapes, and you can serve both. A live x402 or Machine Payments Protocol payment challenge on your own API counts too.

The Agentic Commerce check on APIs.io asks whether you serve one of these, whether it parses with a version and at least one service, and whether the endpoints it names are yours. A document that points entirely at a commerce platform's domain earns a quarter of the credit. One that points at your own domain earns all of it.

## Where the market is

This is still very early. Of the 43,745 providers the check applies to, 43,625 don't get full credit. 120 do. Another 445 get partial credit, mostly through a platform's document rather than their own.

That isn't a criticism of anyone. The protocols are new. It does mean that a provider who ships this now is one of very few an agent can buy from without a person in the middle.

## What good looks like

[Shopify](https://apis.io/providers/shopify/) and [Telnyx](https://apis.io/providers/telnyx/) both earn full credit on APIs.io. Each serves a commerce document an agent can parse, with endpoints on its own domain. An agent arriving at either one can find the checkout from the document alone.

## What the kit gives you

The [Agentic Commerce fix kit](https://kits.apievangelist.com/kits/agentic-commerce/) covers this one check. It explains exactly how each document shape is recognised and graded, how "your domain" is decided, and how the payment-challenge probes work. It helps you work out which protocol fits what you already sell, gives you starter documents for both, and includes a check script that parses your document the way the scorer does.

If you sell online today, it's a few days of work. Buying the kit doesn't move your score. Serving the document does, when the public probe reads it.

Agents are starting to shop. Make your checkout something they can find. [Get the kit](https://kits.apievangelist.com/kits/agentic-commerce/).
