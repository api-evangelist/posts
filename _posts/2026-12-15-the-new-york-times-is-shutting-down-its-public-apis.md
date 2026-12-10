---
published: true
layout: post
title: 'The New York Times Is Shutting Down Its Public APIs'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-new-york-times-is-shutting-down-its-public-apis.png
date: 2026-12-15 16:00:00 +0000
author: Kin Lane
tags:
  - New York Times
  - Media
  - Deprecation
  - AI
  - Content Licensing
  - Platforms
---

The New York Times is reportedly shutting down its public APIs. According to [PYMNTS](https://www.pymnts.com/api/2026/new-york-times-shuts-down-apis-after-content-scraping-suits/), citing Seeking Alpha and an email shared on Hacker News, the Times is no longer accepting new registrations through its developer portal, and accounts with existing keys will be deleted starting January 4. The message reads: "Unfortunately, we have decided to sunset our APIs as part of our commitment to protecting our intellectual property from unauthorized and unlicensed use."

I want to be careful here, because this is reported secondhand from an email, not from a published announcement I could find. But if it holds, it is a big moment for the API space, and it fits a pattern I have been writing about all month.

## What is going away

The Times has been one of the better-known media APIs for most of my career. Article search, top stories, most popular, books and more, available with a key to anyone building a news app, a research project, a classroom tool or a data journalism experiment. Our record on APIs.io for [The New York Times Company](https://apis.io/providers/new-york-times-company/) lists 15 APIs, with a Kin Score of 40.1 and an agent readiness score of 24.0. Those are APIs a lot of developers learned on.

Per the report, the practical effect is that anyone who wants the Times' content will have to negotiate a commercial licensing agreement.

## Why it is happening

The context is the Times' lawsuits against OpenAI and Microsoft, alleging "unauthorized scraping of copyrighted journalism and bypass of paywalls and blocklists," and seeking billions in damages and the destruction of models and datasets built on its work. From the Times' point of view, a free, keyed API that hands out headlines, abstracts and article metadata is one more pipe its journalism can leak through.

I understand that. Journalism is expensive, the Times' content is its business, and it is reasonable for a publisher to decide that the terms of access need to change when the economics of reuse have changed this much.

## What it costs

But here is what bothers me. The API was never the main way AI companies got news content. The lawsuits are about scraping, which is to say about access that ignored the front door entirely. Shutting down the front door doesn't stop scraping. What it does stop is the developers, students, researchers and small businesses who used the API the way it was meant to be used: with a key, within the terms, in the open.

It also removes the one place where the rules of access could be stated clearly. An API comes with terms, rate limits and a key that can be revoked. That is a governance mechanism. Without it, the only remaining paths are a license negotiated by lawyers or the scraping the Times is trying to prevent.

## The pattern

This is the fourth story this month in the same direction. Google is [requiring agents to use MCP and putting a price on scale](https://apievangelist.com/2026/11/26/google-workspace-now-requires-agents-to-use-mcp-and-puts-a-price-on-scale/). I wrote about how [the walled gardens are getting a separate gate for agents](https://apievangelist.com/2026/11/30/the-walled-gardens-are-getting-a-separate-gate-for-agents/). Spotify [redrew its developer platform](https://apievangelist.com/2026/12/14/spotify-redraws-its-developer-platform-as-personal-business-and-partner-tiers/) and put AI agents and assistants on its prohibited list. Now the Times may be turning the API off altogether.

Each response is different: a governed lane, a verification gate, a prohibition, a shutdown. All of them are content and data owners reacting to AI by narrowing who can get in, and all of them make the open API economy I have spent sixteen years writing about a little smaller.

## What I'd rather see

There is a middle path, and I think it is better for publishers too. Keep the API, and use it to make the terms machine readable: what you can display, what you can store and for how long, whether content can be used for training or retrieval, what it costs, and who is allowed in. Standards for this are emerging, AI preferences, licensing signals, and payment at the point of request, as Brave just showed with [x402](https://apievangelist.com/2026/11/27/when-payment-is-your-api-key/). An API with clear terms and a price is a licensing channel. A shutdown is just a wall.

If you depend on the Times' APIs, the reported date to plan around is January 4. I'll update this if the Times publishes something official.
