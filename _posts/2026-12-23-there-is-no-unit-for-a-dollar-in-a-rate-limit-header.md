---
published: true
layout: post
title: 'There Is No Unit For A Dollar In A Rate Limit Header'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/there-is-no-unit-for-a-dollar-in-a-rate-limit-header.png
date: '2026-12-23 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Rate Limits
  - HTTP Headers
  - API Standards
  - FinOps
---
In [rate limit headers count tokens, never dollars](/2026/12/19/rate-limit-headers-count-tokens-never-dollars/) I looked at what OpenAI and Anthropic send and at what the IETF RateLimit draft can express. In [our API quoted a price, then told agents to log in](/2026/12/22/our-api-quoted-a-price-then-told-agents-to-log-in/) I owned up to the dollar headers APIs.io sends today, all of them in our own dialect. I want to put those two together, because they make the same point from opposite ends.

## What the draft gives us

The [RateLimit header fields draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/), version 12, dated November 20, 2026, is a good design. `RateLimit-Policy` describes a policy with a quota `q`, a window `w`, a partition key `pk` and an optional quota unit `qu`. `RateLimit` reports what is available with `a`, and can report what this request cost with `c`. A per-request cost is exactly what a variable-cost API needs to send, and the draft already has a field for it.

The quota unit registry lists three values: `request`, `content-bytes` and `concurrent-requests`. That covers the APIs the draft was written for. It does not cover the two units AI gateways now meter on: tokens, usually split into input and output, and money.

## What we send today, and what it could look like

APIs.io answers paid calls with headers we made up: `x-price-usd`, `x-price-band`, `x-credit-balance`, `x-spend-cap-usd` and `x-spend-remaining-usd`. OpenAI sends `x-ratelimit-remaining-tokens`. Anthropic sends `anthropic-ratelimit-input-tokens-remaining` and an output twin. Three providers, three vocabularies, and every gateway in front of them translates.

Here is what our spend cap would look like in the draft's own syntax, if a currency unit existed:

```
RateLimit-Policy: "burst";q=3000;w=300, "spend";q=50;qu="usd";w=86400
RateLimit: "spend";a=37.20;c=0.01
```

And a model API's token budget, if input and output tokens existed as units:

```
RateLimit-Policy: "in";q=400000;qu="input-tokens";w=60, "out";q=80000;qu="output-tokens";w=60
RateLimit: "in";a=212000;c=1840, "out";a=61000
```

Neither unit is registered, so neither of these is conformant today. I am not sure the draft should carry them. There are real questions that I do not have the answer to:

- **Currency is not a quantity like the others.** It needs a currency code. Does a gateway in euros convert, and at whose rate?
- **Token counts are tokenizer-specific.** One provider's thousand tokens are not another's. A shared unit name could imply a comparability that is not there.
- **Cost is often unknown until the response ends.** Output tokens are counted after generation, so `c` on a streamed response is an estimate at best.
- **Is money a rate limit at all, or a budget?** Maybe it belongs in a different field, or a different document.

## Why it matters anyway

Every AI gateway I surveyed this month keeps a price table that its operator types in or its vendor maintains, and several say outright that their dollar figures are estimates. A provider that sends its own remaining budget and its own per-call cost, in a field every gateway already parses, would take the guessing out of that. The draft has the mechanism. What is missing is agreement on what to call the units.

The HTTPAPI working group is where that gets decided, and the people in it understand these trade-offs better than I do. I am going to keep sending our own headers, write down exactly what they mean, and keep measuring what other providers send across the catalog. If you are building a gateway or running an AI API and have an opinion about whether tokens and currency belong in that registry, the draft is open. It is worth reading before it is finished.
