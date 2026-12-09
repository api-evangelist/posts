---
published: true
layout: post
title: 'Five Questions An Agent Asks Before Its First Call'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/five-questions-an-agent-asks-before-its-first-call.png
date: '2026-12-15 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Agent Onboarding
  - OAuth
---
When a developer meets your API, they read a getting-started page. When an agent meets your API, it has to work out five things on its own, with nobody at the keyboard.

How is this API protected? Which server issues its tokens? How do I get a client of my own? How do I get a token while my human is away? And how will the provider know which agent is calling?

Each of those questions has a published standard that answers it. The trouble is there are twelve of them, and most providers have never looked at the list as a whole.

## Twelve standards, one path

APIs.io now has a page for each of the twelve, under Agent Onboarding. Protected resource metadata. Authorization server metadata and OpenID Connect discovery. Dynamic client registration and client ID metadata documents. Device authorization and CIBA for getting a token without a browser. And newer ones for agent identity. Each page is a census of who serves that standard today.

The step after publishing the pieces is saying how they fit. An onboarding descriptor declares the whole path in one place, so an agent reads one document instead of probing twelve addresses. The Agent Onboarding check on [APIs.io](https://apis.io) looks for that descriptor. The rule is public in the [rubric](https://apis.io/rating/dimensions/onboarding-descriptor/).

## Where the market is

This is the newest check in the set, and the numbers show it. Of the 43,745 providers scored on 2026-11-22 (rubric 0.28.1), 43,704 don't publish an onboarding descriptor. 41 do.

That isn't a gap I'd hold against anyone. It is a frontier. The point of writing about it now is that the early movers get to show what good looks like.

## What good looks like

[SAP](https://apis.io/providers/sap/) and [Oracle](https://apis.io/providers/oracle/) both show the onboarding descriptor as present on their APIs.io agent readiness pages, scored 2026-12-05.

SAP is a nice example of the whole path coming together. On the same page it also shows protected resource metadata as verified, client registration as met, and a conformant A2A agent card. An agent arriving at SAP has a documented route from "who are you" to "here is my token".

## Half a day to map, longer to fill gaps

The first half of this work is an inventory. Which of the twelve do you already serve, often without knowing it because your identity provider does it for you? The second half is publishing the ones that fit and declaring the path.

The [Agent Onboarding fix kit](https://kits.apievangelist.com/kits/agent-onboarding/) walks the twelve standards in order. It gives you what each one is and which ones score today, a way to map your main site, API host and auth host, guidance on picking the grant profiles that fit how your users' agents run, a starter onboarding descriptor, a check script, and notes for the common identity providers. Mapping and publishing what you already run is about half a day. Each new grant type you add takes days.

A kit doesn't move your score. Publishing does, once the public pipeline reads it.

Answer the five questions before the agent has to ask. [Get the kit here](https://kits.apievangelist.com/kits/agent-onboarding/).
