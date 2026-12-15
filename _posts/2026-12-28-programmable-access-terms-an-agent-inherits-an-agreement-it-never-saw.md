---
published: true
layout: post
title: 'Programmable Access: Terms, An Agent Inherits An Agreement It Never Saw'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-terms-an-agent-inherits-an-agreement-it-never-saw.png
date: 2026-12-28 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - Terms of Service
  - Privacy
  - Consent
  - AI Preferences
---

The seventh area on [Programmable Access](https://programmable-access.apievangelist.com/) is [terms](https://programmable-access.apievangelist.com/terms/): what an agent is agreeing to and what it may do with what it gets. Terms of service, data licenses, AI usage preferences, privacy and consent, all readable by machines.

## A checkbox, once

Every API has terms, and almost none of them can be read by a machine. Today a person ticks a box once, and every agent built on that account inherits an agreement it has never seen. When those terms change, as [Spotify's did this month](https://apievangelist.com/2026/12/14/spotify-redraws-its-developer-platform-as-personal-business-and-partner-tiers/) with acceptance by continued use, the agent has no way to know.

I have been writing about this since 2014, when I first argued for machine-readable terms of service referenced from APIs.json. The agent era makes it urgent.

## Three things need to be programmable

- **The terms themselves.** Versioned, machine-readable and accepted by API, so an agent knows what it agreed to and is told when that changes.
- **What you can do with the data.** Whether a response can be stored, shared or used to train models. The web is building this fast for content, with AI preferences, Content Signals, TDMRep, RSL and pay-per-crawl. APIs mostly haven't started.
- **Consent.** Whether a person's consent covers an agent acting on their data. Of 178 privacy providers on APIs.io, one tells agents what it consents to, and only 1.6% of data enrichment APIs document consent at all.

## What the vocabulary already offers

The W3C Open Digital Rights Language can express permissions, prohibitions and duties in a form machines can evaluate. robots.txt (RFC 9309) is the oldest machine-readable terms of automated access on the web, and the new AI preference extensions build on it. License identifiers like SPDX are comparable by machine. The pieces exist. Very few APIs use them.

## Explore the map

The [terms page](https://programmable-access.apievangelist.com/terms/) has 15 terms, the providers working on consent and licensing, the standards, and stories from APIs.io on privacy, data enrichment and customer data. The whole map is at [programmable-access.apievangelist.com](https://programmable-access.apievangelist.com/), with the [landscape](https://programmable-access.apievangelist.com/landscape/) and [vocabulary](https://programmable-access.apievangelist.com/vocabulary/).

The last area, coming next, is limits.
