---
published: true
layout: post
title: 'Give AI Agents Single-Use Virtual Cards With Spending Limits Using Agentcard'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/give-ai-agents-single-use-virtual-cards-with-spending-limits-using-agentcard.png
date: 2026-12-27 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Agentcard
  - Agent Payments
  - Card Issuance Management
  - Agentic Commerce
  - Payments
---
More businesses are letting AI assistants do real work: booking travel, ordering supplies, renewing a subscription. The moment that work involves paying for something, a hard question shows up. How do you let software spend money without handing it your company card? [Agentcard](https://apis.io/providers/agentcard/) answers that with virtual cards built for AI agents, each funded with a fixed amount and closed after use. And it is all available through an API, so your platform, or the agent itself, can issue a card, use it and close it.

An API is a way for one piece of software to ask another to do a job. You do not need to build one to see what it makes possible.

## What Agentcard does

Agentcard is a Y Combinator startup building card-issuing infrastructure for AI agents. It issues virtual Visa cards funded with a fixed USD amount that close after their first charge, which gives an agent scoped, single-use spending power with a hard budget and no overdraft risk. It offers a REST API, a hosted Model Context Protocol (MCP) server, which is a standard way for AI assistants to discover and use tools, and command-line tools. There is a Personal product for an individual's own agent and a Companies product for platforms issuing cards to many users. More on the [Agentcard website](https://www.agentcard.sh).

## What you can get done

### [Agent Payments](https://apis.io/capabilities/agent-payments/)

This is money moved by an agent on someone's behalf. You issue a card with a limit, the agent spends within it, and you can see and change what it is allowed to do.

- `POST /api/v2/cards` issues a virtual card, with a cap on what it can spend.
- `GET /api/v2/cards` lists the cards you have issued.
- `PATCH /api/v2/cards/{card_id}` changes a card's limits or controls.
- `POST /api/v2/cards/{card_id}/reveal_sessions` creates a link a person can open to view their card number.

### [Card Issuance Management](https://apis.io/capabilities/card-issuance-management/)

Card issuance is the lifecycle of a card: create it, read it, close it. For a single-use card, closing it after checkout is the safety net.

- `GET /api/v2/flow_status` tells you what should happen next for a member.
- `POST /api/v2/cards` creates a one-time card with an amount and currency.
- `POST /api/v2/cards/{card_id}/close` closes a card after checkout.

### [Identity Verification](https://apis.io/capabilities/identity-verification/)

Issuing cards to people means confirming who they are, a requirement known as KYC (know your customer), also covered under [KYC & Customer Due Diligence Management](https://apis.io/capabilities/kyc-customer-due-diligence-management/).

- `POST /api/v2/kyc/documents/front` uploads the front of an ID.
- `POST /api/v2/kyc/information` submits any extra details the check asks for.
- `GET /api/v2/kyc` checks whether a verification has been approved.
- `POST /api/v2/kyc/simulate` simulates an outcome in test mode.

### [Agentic Commerce](https://apis.io/capabilities/agentic-commerce/)

Agentic commerce is shopping done by software for a person. Agentcard can take a plain request, place a real order at a supported merchant, and follow it through delivery.

- `POST /buy` places a real order from a user's plain-language request.
- `GET /buy/merchants` lists the merchants orders can be placed at.
- `GET /buy/orders/{order_id}` checks where a placed order is.

## Workflows that put it together

A workflow is a recipe of several API calls made in order. We describe these in Arazzo, an open format for writing those recipes down.

- [Connect a user and verify identity](https://apis.io/arazzos/agentcard/agentcard-connect-and-verify.arazzo/) connects an end user, records consent and runs KYC end to end.
- [Verify phone and fund wallet](https://apis.io/arazzos/agentcard/agentcard-fund-wallet.arazzo/) verifies a phone, opens an Apple or Google Pay funding session and waits for it to finish.

## Ask for it in plain language

Our conversational phrasing overlays map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they connect to Agentcard's API:

- "How do I issue a virtual card to a connected user?"
- "How do I close a card after checkout?"
- "Has a user's ID verification been approved yet?"
- "Which retailers can I place orders at with /buy?"
- "Has my placed order been delivered yet?"

See one in the [Cards phrasing overlay](https://apis.io/overlays/agentcard/agentcard-cards-api-phrasing-overlay/).

## Getting started

Agentcard is freemium with self-serve signup and a sandbox kept separate from live by credential. The [pricing section of the APIs.io profile](https://apis.io/providers/agentcard/#pricing) shows what we found. Browse the [Agentcard profile on APIs.io](https://apis.io/providers/agentcard/), starting with the [Cards API](https://apis.io/apis/agentcard/agentcard-cards-api/), the [Connect API](https://apis.io/apis/agentcard/agentcard-connect-api/) and the [Purchase API](https://apis.io/apis/agentcard/agentcard-purchase-api/).

If you are about to let an agent spend money, start in the sandbox with a small single-use card and watch it close.
