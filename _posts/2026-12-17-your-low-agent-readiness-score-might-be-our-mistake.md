---
published: true
layout: post
title: 'Your Low Agent Readiness Score Might Be Our Mistake'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-low-agent-readiness-score-might-be-our-mistake.png
date: 2026-12-17 15:00:00 +0000
author: Kin Lane
tags:
  - Agent Readiness
  - Kin Score
  - API Ratings
  - APIs.io
---
The first thing I check when a provider tells me their agent readiness score is low is whether the score is wrong.

APIs.io profiles more than 40,000 API providers from public sources. It doesn't always find everything. Specs sit in a GitHub organization nobody links to. An MCP server launched last month. SDKs live under a different brand. A trust center sits behind a JavaScript-only page. When we miss something, the score is lower than it should be, and that is our miss, not yours.

So the first step on the [Agent Readiness path](https://agent-readiness.apievangelist.com/path/) is correction. If something is missing, tell us where it lives and we re-profile you, for free, before we give you any number in a conversation. You can also open an issue or a pull request on your profile repository at `github.com/api-evangelist/<your-slug>`, and the next scoring run picks it up.

## Which kind of provider are you?

Once the number is right, most providers fall into one of two shapes:

- **Solid foundation, agent gaps.** A strong Kin Score and lower Agent Readiness. The basics a human evaluator checks are there: docs, SDKs, status, plans. What an agent needs isn't yet: safe retries, stable errors, sign-in without a person.
- **Agent-first, thin foundation.** The reverse. The MCP server and agent identity are ahead, but status pages, SDKs, plans and changelogs are behind. Those still decide who gets shortlisted, because a person still signs the contract.

The fixes are different for each, and so is the order you do them in. A provider with a strong foundation should start at the band gate: no provider reaches Agent-Native without both idempotency and stable error semantics. A provider that is agent-first should go back and do the boring things a buyer checks.

## Name one competitor

The question I hear most is not "what's our score." It's "why does our competitor score higher?" Name one competitor and you get a free check-by-check comparison: where they lead and where you lead. If you need the whole field, there is an industry comparison that re-profiles every peer first so the numbers are current.

Start by looking yourself up on [APIs.io](https://apis.io/providers/), then [see the path](https://agent-readiness.apievangelist.com/path/).
