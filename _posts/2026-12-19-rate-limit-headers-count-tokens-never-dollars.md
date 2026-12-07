---
published: true
layout: post
title: 'Rate Limit Headers Count Tokens, Never Dollars'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/rate-limit-headers-count-tokens-never-dollars.png
date: '2026-12-19 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Rate Limits
  - HTTP Headers
  - Agent Readiness
  - API Standards
---
Rate limit headers are one of the oldest bits of API plumbing I know of, and one of the most useful for an agent. A response that says how much you have left and when it resets lets a client slow down before it gets a 429, instead of after. When the cost of a call varies, that signal matters even more. So I wanted to look at what the two biggest model APIs actually send, what the standard on the table can express, and how many providers in the catalog send anything at all.

This continues my series on the economics of AI gateways, after [we standardized paying, not pricing](/2026/12/17/we-standardized-paying-not-pricing/).

## What OpenAI sends

OpenAI's [rate limits guide](https://developers.openai.com/api/docs/guides/rate-limits) lists `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests` and `x-ratelimit-reset-requests`, the same three for tokens, and project-level token variants: `x-ratelimit-limit-project-tokens`, `x-ratelimit-remaining-project-tokens` and `x-ratelimit-reset-project-tokens`. Limits are measured in requests and tokens per minute and per day, with images and audio for some models. There are no dollar headers. Monthly usage and spend limits are configured separately in the dashboard.

## What Anthropic sends

Anthropic's [rate limits documentation](https://platform.claude.com/docs/en/api/rate-limits) lists `anthropic-ratelimit-requests-*`, `anthropic-ratelimit-tokens-*`, and separate `anthropic-ratelimit-input-tokens-*` and `anthropic-ratelimit-output-tokens-*` headers, each with `-limit`, `-remaining` and `-reset`. Remaining token counts are rounded to the nearest thousand, and reset times are RFC 3339 timestamps rather than seconds. Limits are expressed as requests, input tokens and output tokens per minute, and cached input reads do not count toward the input limit.

Anthropic also has dollar limits. Each usage tier carries a monthly spend cap, and you can set your own lower limit. But no header reports how much of that budget is left. When you reach the tier cap, the API returns a 429 with an `enforced_spend_limit_reached` error code and, as the documentation points out, no `retry-after` header, because retrying will not help until the next month. A spend limit you set yourself returns a 400 instead.

## Two vendors, two vocabularies

Put those side by side and you can see the problem a gateway has. Both providers count tokens. They name the headers differently, they split tokens differently (OpenAI has one token bucket per window plus project tokens, Anthropic splits input and output), and they format the reset time differently. Neither reports money in a header, even though Anthropic enforces a dollar budget. Every gateway and SDK that sits in front of both has to translate one into the other, and some do. That is work that only exists because there is no shared shape.

## What the IETF draft can express

The [RateLimit header fields draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) in the HTTPAPI working group is at version 12, dated November 20, 2026. It defines two fields. `RateLimit-Policy` describes the policies a server enforces, with a quota `q`, an optional quota unit `qu`, a window `w` and a partition key `pk`. `RateLimit` reports what is available under each policy, with `a` for available quota and an optional `c` for the cost of this request in quota units.

That design is general enough for tokens. A per-request cost in quota units is exactly what a variable-cost API needs to send. But the quota unit registry in the draft lists three values: `request`, `content-bytes` and `concurrent-requests`. Tokens are not in it, input and output are not distinguished, and there is no currency. So today, an AI provider that adopted the draft as written would still have to step outside the registry to describe the thing it actually limits.

I am not writing this to tell the working group what to do. It is a draft, and the mechanism is there. I just want people building and buying AI gateways to understand that the standard header you might expect to rely on does not yet name the unit you are being metered in.

## How many providers send anything

On [APIs.io](https://apis.io) we score whether a provider gives agents a rate-limit signal as part of Agent Readiness. As of the December 5, 2026 scoring, on rubric 0.30.0:

- Across all 52,321 scored providers, 13,396 satisfy the rate-limit signaling check, which is 25.6%.
- In the artificial intelligence industry cohort, 12,861 of 13,494 scored providers fail it, which is 95.3%. Another 2,941 get partial credit, meaning there is some evidence but not enough to count.

Those are the providers whose calls vary most in cost, and fewer than one in twenty of them is giving a client a signal it can use to pace itself. The catalog as a whole does about five times better.

## What I would ask of providers

None of this needs a new standard to start. If you run an API with variable-cost calls:

- **Send remaining quota in a header,** in the unit you actually limit on, on every response.
- **Separate input and output** if you price or limit them separately.
- **Document the headers** in your OpenAPI, so a gateway can find them without reading prose.
- **Tell clients when retrying will not help,** the way Anthropic's spend-cap error does with its error code.
- **Say whether the remaining figure is exact or rounded.**

These are all things we can score, and some of them we already do. A gateway can only pace an agent against signals the provider sends. Right now most providers in the AI cohort are sending nothing, and the ones that send something are each sending their own dialect.
