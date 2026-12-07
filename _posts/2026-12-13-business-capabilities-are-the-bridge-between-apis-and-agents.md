---
published: true
layout: post
title: 'Business Capabilities Are the Bridge Between APIs and Agents'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/business-capabilities-are-the-bridge-between-apis-and-agents.png
date: '2026-12-13 15:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - Business Capabilities
  - Enterprise Architecture
  - AI Agents
  - API Discovery
  - Governance
---
One of the talks I was most looking forward to at apidays Paris was from Vincent Verdet, an enterprise architect based in Zurich and the builder of [Turbo EA](https://turbo-ea-org.pages.dev/), a free, self-hosted enterprise architecture platform. I am biased here, and I will say that up front. Vincent's work is a big part of how [APIs.io](https://apis.io) now organizes the APIs it catalogs, so I was in the room as a user as much as an evangelist. But the talk stands on its own, and I think it matters to anyone trying to make an API estate legible to the business and to agents.

## The blank page problem

Vincent started where a lot of enterprise architects start: with a blank page. Setting up an enterprise architecture function is fairly well understood, he said. The hard part is the business capability model. A capability model is a list of everything a business must be able to do to sell, pay people and plan production, and you need hundreds of them, with no overlaps and no holes. In a consensus culture like the one he works in, every one of those entries becomes a decision, and every decision becomes a discussion. Starting from a good template removes a lot of that.

He was careful with the definition. A business capability is what the business does. Not how it does it, and not who does it. His model runs from a top-level category down three levels of capabilities, and the level below that is where business processes live. The point he made that stuck with me is that org charts and systems change quickly, while business capabilities are stable and tend to move only with long-term market trends. That stability is exactly what you want to anchor an API inventory to.

When he went looking for an open model to start from, he found the usual landscape. Large vendor models that are not exposed for reuse, tool-bundled models tied to a vendor's products, paid models from professional bodies that you cannot preview or reuse in open source work, and one real exception in banking, which has a good open model but only covers one industry.

## What he built

So he built one. The [Turbo EA reference catalog](https://turbo-ea-capabilities.pages.dev/about) is an open business capability model, plus a library of business processes and value streams that fit together with it. He presented it as covering 27 industries, in eight languages, free to use, change and share. You can browse and filter it by industry online, export all or part of it, call it as a JSON API, or install it as a Python package.

He walked through three jobs it does. The classic enterprise architecture one is cleaning up an application landscape, where mapping tools to capabilities shows you five pricing tools across business units where you probably need fewer, and also shows you gaps. The second is mergers and acquisitions, where two companies arrive with their own systems and a shared capability map shows the overlaps, the gaps on both sides, and where the acquired company is more mature. The third is APIs.

## APIs are organized by supply, business looks by need

This is the part of the talk I care about most. APIs are usually organized by whoever supplies them, by team or by product. The business looks by need. They ask what they have in house to get something done. Vincent argued that a capability map is a bridge between business and IT, and also a bridge between AI agents and the systems behind them. Map your APIs to capabilities and you get a capability catalog that business analysts, product managers and agents can browse to find out whether something already exists, while developers still get down to the technical implementation underneath.

He was clear that this only works if the model is stable, and stability needs rules, structure and governance. A name has one meaning for everybody. Every capability has exactly one place. An ID is for life: it can be retired, but never reused. That is a contract, and anyone who has spent time on API governance will recognize the shape of it.

## How AI built it without making it up

The other half of the talk was how he used AI to generate the model, and he did not pretend it was one clever prompt. He described three controls. First, grounded data, so the agent works from long-standing public industry standards rather than its own memory, with HL7 in healthcare as one example. Second, a controlled format, meaning a written rulebook for naming, depth and structure, and a schema so nothing drifts. Third, systematic checks in a CI/CD workflow that test every new capability for numbering, structure and duplicates.

His rulebook includes things like naming capabilities as noun phrases, and he made a point I want to repeat to everyone writing rules for agents: document the counterexamples, not just the examples. His workflow reads the rulebook and the relevant standards, proposes top-level capabilities for a human to approve, then fans out the lower levels in parallel, and finally connects the result to value streams. He said a single industry took about 25 minutes, and the whole thing about two weeks.

## Where this lands for me

Vincent mentioned that APIs.io is using the catalog, and he is right. We mapped tens of thousands of links between public APIs and his capabilities, across thousands of providers, and it is now how you can browse [capabilities on APIs.io](https://apis.io/capabilities/business-capability-modeling/). I came to his work through Daniel Kocot, and it was what I had been looking for. I have the API inventory. What I did not have was an open, cross-industry vocabulary that business leadership actually speaks.

That matters more now because AI budgets have shifted power toward the business side. Business people are going to ask an agent what they can do, and the agent needs context grounded in something more stable than an OpenAPI tag. In the Q&A, Vincent told the story of a private bank with lots of legacy APIs, some doing the same thing, and no way to categorize them, and a CTO who wanted the mapping to drive decisions about what to keep and migrate. He also said, fairly, that this does not replace the human work of standing in both the business and IT's shoes.

For me this is governance doing what it should: a stable, versioned contract that makes an API estate findable by people and agents alike. It is open, so go take a look.
