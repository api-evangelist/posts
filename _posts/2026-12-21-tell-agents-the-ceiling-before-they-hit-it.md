---
published: true
layout: post
title: 'Tell Agents the Ceiling Before They Hit It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/tell-agents-the-ceiling-before-they-hit-it.png
date: '2026-12-21 21:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - Rate Limits
  - Operational Transparency
  - Fix Kits
---
An integration that works fine in development and falls over under load usually fell over on a limit nobody wrote down. The developer tested with ten calls. Production made ten thousand. The first they heard of a ceiling was a wall of 429s.

Agents make this worse. A person reads the docs, gets a feel for what's reasonable, and backs off when things look slow. An agent plans a batch job from whatever it can read, then runs it as fast as it's allowed. If your limits aren't published in a form it can read, it will find them the hard way, at your expense and your customer's.

## The ceiling, as data

The fix is to publish your limits as data. Each limit, its number and its window, in a file a developer, a capacity planner or an agent can read before the first call. Per plan, per endpoint group, per second versus per day. Then a page for the people who want to read it in prose.

The Rate Limits checks in the APIs.io Kin Score look for that file. One stated limit earns the first check. Three distinct limits earn the second. Together they're worth 12 check points, and they're scored by who wrote the file, so a file you claim as yours counts in full.

## Where the market is

Of the providers these checks apply to, 92% don't have their rate limits documented as data, and 96% don't have them detailed. Many of the ones with partial credit have a file we transcribed from their docs that nobody on their side has claimed.

## What good looks like

[Twilio](https://apis.io/providers/twilio/) and [HubSpot](https://apis.io/providers/hubspot/) both earn both checks in full on APIs.io. Their limits are stated per window and broken out in enough detail that an agent can plan a job against them before it starts. That's the whole goal: no surprises.

This pairs with a second question an agent asks, which is where it stands against the limit right now. That's answered by response headers, and it's covered by the [Rate-Limit Signaling kit](https://kits.apievangelist.com/kits/rate-limit-signaling/). An agent plans against the published ceiling and steers by the headers. Do both.

## What the kit gives you

The [Rate Limits Documented fix kit](https://kits.apievangelist.com/kits/rate-limits-documented/) covers both checks. It explains exactly how limits are counted, what counts as a distinct limit, and what doesn't count, like a line saying limits aren't disclosed. It helps you gather the limits you actually enforce, gives you a starter file and a page template, shows you how to mark the file as yours, and includes a check script that counts your limits the way the scorer does.

If you know your limits, it's a morning. Buying the kit doesn't move your score. Publishing the file does, when the public pipeline reads it.

Tell people where the ceiling is before they hit it. [Get the kit](https://kits.apievangelist.com/kits/rate-limits-documented/).
