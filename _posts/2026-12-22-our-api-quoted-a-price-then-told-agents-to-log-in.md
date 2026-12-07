---
published: true
layout: post
title: 'Our API Quoted A Price, Then Told Agents To Log In'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/our-api-quoted-a-price-then-told-agents-to-log-in.png
date: '2026-12-22 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - x402
  - Agent Payments
  - HTTP Status Codes
  - APIs.io
---
I have spent two weeks writing about what AI gateways need from the APIs behind them: prices a machine can read, rate limits in the unit you are actually metered in, and payment terms an agent can act on. Before the series wrapped I pointed the same questions at the one API I am responsible for, [APIs.io](https://apis.io). It was humbling, and I think it is a more useful story than another survey.

This continues my series on the economics of AI gateways, after [Gartner named the market before anyone standardized it](/2026/12/21/gartner-named-the-market-before-anyone-standardized-it/).

## What we were already doing right

APIs.io already sends a dollar meter. Paid responses carry `x-price-usd` and `x-price-band` headers, alongside headers for credit balance and spend cap. The complete price table is published as JSON at [`/api/v1/prices`](https://apis.io/api/v1/prices), with every band, the per-row export price and every one-off fee. And calls that fail are never charged, because the meter only records successful responses. By the standard I have been holding everyone else to in this series, that is most of the way there.

## What we were getting wrong

When an anonymous caller hits a paid endpoint, APIs.io answers with a `401 Unauthorized`. Attached to that 401 is a fully formed x402 payment offer: one cent in USDC on Base, ready to sign. So the API quotes a price and, in the same response, tells the caller it is not logged in.

That was a deliberate choice, and a reasonable one when we made it in September. OAuth and MCP clients discover how to authenticate from a 401 that carries a `WWW-Authenticate` challenge, and the [MCP authorization spec](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) requires exactly that. Nothing bootstraps a login from a 402. Callers who are logged in but on a plan that does not include the endpoint already get a 402.

The problem is on the other side. I read the official [x402 clients](https://github.com/coinbase/x402) from Coinbase, in TypeScript and Python, and every one of them checks for status 402 and nothing else. A 401 is handed back to the caller untouched, payment header and all. The [v2 HTTP transport spec](https://github.com/coinbase/x402/blob/main/specs/transports-v2/http.md) says payment required is a 402. So our offer was invisible to every client built to accept it.

## What the numbers say

Our usage ledger records no x402 payments in November and none so far in December. Over the same period the paywall turned away 4,728 priced calls in November and 1,964 in the first six days of December. In December, 557 distinct automated callers hit the `/security` endpoint alone and were refused 1,296 times. At list price that is pocket change, about $75 across both periods. What matters is the behavior: agents arrived, were told to log in, and left.

## What we are changing

The x402 project already has an answer for the case where a resource could accept a payment, an identity, or both. Its [auth hints extension](https://github.com/coinbase/x402/blob/main/specs/extensions/extension-auth-hints.md) sends a 402 carrying the payment terms and a `WWW-Authenticate` challenge together, so a client can choose to pay or to sign in. So:

- **REST API, anonymous caller, live x402 offer:** a 402 with `PAYMENT-REQUIRED` and the authentication challenge.
- **MCP:** stays on 401, because the MCP spec requires it. The payment offer stays in the error body.
- **Logged in, wrong plan:** already a 402, unchanged.

We are also logging the status code and whether a refused caller was anonymous, so I can tell you in a few weeks whether this moved anything. Today's numbers are frozen as the baseline.

## The other things we found

Our own catalog had APIs.io wrong. The probe that records agent payments only calls free endpoints, so it filed us under "no payment challenge" and "no machine-readable pricing" while both were live. That probe runs across the whole catalog, so the share of providers we report as accepting x402 is almost certainly too low. We are fixing the probe, then measuring again.

We also enforce two rate limits, a per-IP burst limit at the edge and the per-key daily quota on each plan, and we document only one of them. The undocumented one is the first limit an anonymous agent hits.

## Why I am telling you this

Every post in this series argued that providers should publish the economics of their APIs in a form a machine can use. It is easy to write that about other people's APIs. Run the same check on your own and you will probably find what I found. The pieces are mostly there, but each one was built for a different reader. The status code was built for one kind of client, the payment header for another, and the documentation for a person. An agent only gets the whole picture when they line up.
