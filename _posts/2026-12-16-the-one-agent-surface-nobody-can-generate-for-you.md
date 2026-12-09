---
published: true
layout: post
title: 'The One Agent Surface Nobody Can Generate For You'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-one-agent-surface-nobody-can-generate-for-you.png
date: '2026-12-16 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - A2A
  - Agent Cards
---
A lot of what makes an API agent-ready can be produced by someone else.

A catalog can generate an MCP descriptor from your OpenAPI. It can write an llms.txt. It can derive capabilities and skills. We do a lot of that at APIs.io, and it is useful. But it always carries a discount, because it is our description of you, not yours.

An agent card is different. It is a JSON file, defined by the A2A (Agent2Agent) protocol, that tells another agent what your agent is, where to reach it, how it talks and what it can do. It is served from your own host. Nobody can serve it for you. Either it is on your domain or it doesn't exist.

That is why the A2A Agent Card check on [APIs.io](https://apis.io) is weighted at 8 points.

## What a card has to say

The check fetches `/.well-known/agent-card.json`, and the older `/.well-known/agent.json`, and reads the body against A2A 1.0.0. A conformant card has a `capabilities` object, a protocol version, and a `skills` array. Transport and default input and output modes are optional extras. A 200 that returns your homepage earns nothing, and that catch-all route is the most common reason a provider who thinks they have a card scores zero. The rule is public in the [rubric](https://apis.io/rating/dimensions/agent-card/).

## Where the market is

Of the 43,745 providers the check applies to, 42,680 don't get full credit (scored 2026-11-21, rubric 0.28.1). 1,065 do, and 558 more get partial credit, usually a card that is close but missing one of the required fields.

The partial group is the easy win. A card that is almost conformant is often one field away.

## What good looks like

[Anthropic](https://apis.io/providers/anthropic/), [SAP](https://apis.io/providers/sap/) and [SAP Business Technology Platform](https://apis.io/providers/sap-btp/) all show a conformant agent card on their APIs.io agent readiness pages, scored 2026-12-05.

I like that pairing. A model provider and one of the largest enterprise software vendors in the world, both serving a standard card from their own domain. If the agent web is going to work across companies, this is the handshake it runs on.

## A morning for the file

The file itself is small. The thinking is in the skills list: what your agent can actually do, described so another agent can decide whether to hand it work. And in making sure your host serves JSON at that path, not your homepage.

The [A2A Agent Card fix kit](https://kits.apievangelist.com/kits/agent-card/) gives you the exact grading in plain language, a way to check what your hosts answer at both paths today, a step-by-step fix with a starter card in the 1.0 shape, guidance on writing skills another agent can route on, a check script that grades your card the way the scorer does, and notes for the common hosting platforms.

A kit doesn't move your score. Serving the card does, once the public pipeline fetches it.

This is the one only you can publish. [Get the kit here](https://kits.apievangelist.com/kits/agent-card/).
