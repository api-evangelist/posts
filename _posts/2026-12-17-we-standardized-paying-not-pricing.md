---
published: true
layout: post
title: 'We Standardized Paying, Not Pricing'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/we-standardized-paying-not-pricing.png
date: '2026-12-17 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Agentic Commerce
  - x402
  - Payments
  - API Standards
---
At apidays Paris, [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill) of Gartner said there are standards for payments, but not for price negotiation or returns. I wanted to check that against the specs themselves, because a lot of energy went into agent payments this year and I did not want to wave it away. So I reopened the specifications for x402, AP2, the Agentic Commerce Protocol, Visa's Trusted Agent Protocol and Mastercard Agent Pay. Mark is mostly right, and the places where he is not quite right are interesting.

This is part of a run of posts on the economics of AI gateways, following [who owns the price table](/2026/12/15/who-owns-the-price-table/).

## What the payment protocols actually do

**x402.** The [x402 repository](https://github.com/coinbase/x402), now a development fork of the x402 Foundation's repository, revives HTTP 402. A server answers with a `PAYMENT-REQUIRED` header describing what it will accept. The client picks one of those options, signs a payment, and retries with a `PAYMENT-SIGNATURE` header. The server verifies and settles, then returns the resource with a `PAYMENT-RESPONSE` header. There are schemes for an `exact` amount, for `upto`, where the client authorizes a maximum and the seller settles actual usage up to that cap, and for batch settlement. The `upto` scheme is the closest thing to a variable-cost model I found anywhere, and it fits inference well. But the client chooses from what the server offers. There is no counter-offer, and the repository does not mention refunds.

**AP2.** The [Agent Payments Protocol specification](https://ap2-protocol.org/ap2/specification/), v0.2, is about mandates: signed records of what the user authorized and what the merchant offered. The Checkout Mandate is a merchant-signed JWT containing the checkout. It has a dispute evidence section, where mandates and receipts combine into a record of the transaction, but it says the details of how that record is used for dispute resolution are out of scope. Refunds, returns and chargebacks do not appear. The merchant is described as responsible for "pricing, and any merchant discounts."

**ACP.** The [Agentic Commerce Protocol](https://docs.stripe.com/agentic-commerce/protocols/acp), from Stripe, OpenAI and Meta, goes furthest. In the [2026-04-17 specification](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/tree/main/spec/2026-04-17/openapi), an order carries `adjustments`, defined as "a post-order change such as refund, credit, return, or dispute," with defined types including `refund`, `return`, `exchange`, `price_adjustment`, `cancellation` and `dispute`, and an `amount_refunded` total. A checkout session can reference a `quote_id` with a `quote_expires_at`. There is even an abandonment trace with a `trace_summary` described as "a generated summary of the specific objection or negotiation gap." So returns are modeled in ACP, at least as a record of what happened after the order.

**Visa and Mastercard.** Visa's [Trusted Agent Protocol](https://developer.visa.com/capabilities/trusted-agent-protocol/overview) lets merchants verify an agent is Visa-approved using RFC 9421 HTTP Message Signatures. It is about agent identity, and it does not address price, refunds or disputes. [Mastercard Agent Pay](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay/insights/how-agentic-commerce-protocols-enable-secure-ai-payments.html) sits in the same identity and payment layer. I could not load Mastercard's page to check its details this week, so I am not going to characterize it further.

## What is still missing

Put side by side, these protocols cover identity, authorization and settlement, and in ACP's case, recording what happened to an order afterwards. What none of them gives you is a way to arrive at the price.

- **Quoting.** ACP can point at a quote by ID, and x402 can advertise what a server accepts. But there is no standard request for a quote, no standard shape for one, and nothing that says what a quote commits the seller to.
- **Negotiating.** In every spec I read, the seller states the price and the buyer takes it or leaves. ACP can record that a buyer walked away over price. Nothing lets an agent come back with an offer.
- **Returning inference.** ACP's adjustments make sense for a shirt. What does a return look like for a model call that produced a wrong answer, or a tool call that did the wrong thing? There is no definition of a bad unit of inference, no standard way to claim one, and no link between price and the quality or SLA you were promised. x402's `upto` scheme lets a seller charge less than the cap, but that is the seller's choice, not a buyer's remedy.

So I would put Mark's point slightly more precisely. We have standards for paying. We are starting to get standards for recording what happened to a purchase. We do not have standards for agreeing on a price before paying, or for getting money back for inference that did not deliver.

## Why this lands on the API provider

For an agent, a price is just more metadata. If an API publishes a machine-readable price, a quote endpoint and a refund policy, an agent or a gateway can reason about them. If it publishes an HTML pricing page and a support email, it cannot. ACP's feed spec already lets a merchant publish a `refund_policy` link next to its terms. That is a good start, and it is a link.

That is why I keep pushing on the provider side. The [pricing proposal for APIs.json](/2026/12/15/who-owns-the-price-table/) is about publishing the list price in a form a machine can read. Quotes, negotiated rates and returns are the next layer up, and they will need the same treatment: published terms, a defined shape, and something we can score.

On [APIs.io](https://apis.io), as of the December 5, 2026 scoring (rubric 0.30.0), 1.4% of the 52,321 scored providers satisfy the agentic commerce check. In September we found 7 of 32 x402-tagged providers actually serving a payment challenge. Payment for agents is barely deployed. Pricing for agents is not even specified yet. If we want agents spending money on APIs at any scale, the conversation has to move from how the money moves to how the number gets agreed, and what happens when the thing you paid for does not work.
