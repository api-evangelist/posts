---
published: true
layout: post
title: 'Every Gateway Now Has a Second Meter'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/every-gateway-now-has-a-second-meter.png
date: '2026-12-09 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - API Plans
  - Pricing
  - Rate Limits
  - API Management
---
For most of the time I have been doing this, an API plan was a pretty simple thing. You got a key, the key belonged to a plan, and the plan said how many calls you could make per second, per day or per month, and what you paid per thousand calls after that. The gateway counted requests. The bill counted requests. Everyone agreed on what a unit was, because a unit was a call.

That is no longer true for a growing share of the APIs I look at. When [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill) of Gartner talked about what separates an AI gateway from an API gateway at apidays Paris, he put economics right next to semantics. I wrote about the semantics side in [the gateway now has to understand the payload](/2026/12/07/the-gateway-now-has-to-understand-the-payload/), and about the provider side in [your AI gateway is only as smart as the provider's published metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/). Today I want to look at the meter itself.

## The request meter stayed, and a second one showed up beside it

What struck me going through the gateway documentation is that nobody threw away the request counter. They bolted a second meter on next to it.

[Kong](https://developer.konghq.com/plugins/ai-rate-limiting-advanced/) has its AI Rate Limiting Advanced plugin, which can count tokens or cost, while its plain [rate limiting policy](https://developer.konghq.com/ai-gateway/policies/rate-limiting/) still counts requests. Kong's [model cost management](https://developer.konghq.com/ai-gateway/model-cost-management/) computes a dollar figure from `input_cost` and `output_cost`, each a price per million tokens, with optional adjustments for cache reads and writes, context size and service tier, and it reports that cost whether or not a limit is attached. [Apigee](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/prompt-token-limit-policy) has a PromptTokenLimit policy that does for tokens what SpikeArrest did for requests, plus an [LLMTokenQuota](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/llm-token-quota-policy) policy for quotas. [Azure API Management](https://learn.microsoft.com/azure/api-management/llm-token-limit-policy) has `llm-token-limit`.

Then there are the dollar meters. [Cloudflare's spend limits](https://blog.cloudflare.com/ai-gateway-spend-limits/), in open beta since June 5, 2026, are "budgets set in dollars, not tokens," scoped by model, provider or custom attributes like user or team. [Portkey](https://portkey.ai/docs/product/ai-gateway/virtual-keys/budget-limits) lets you set a USD budget on a key that expires the key when it is reached. [Tyk AI Studio](https://tyk.io/docs/ai-management/ai-studio/budgeting) has budgets at the organization, LLM, app and team level, and returns a 403 when one is spent. [Zuplo](https://zuplo.com/docs/ai-gateway/usage-limits) lets you cap cost in dollars, tokens and requests at the gateway, pool and app level, all at the same time.

So the modern AI gateway is running two or three meters at once: requests, tokens and dollars. That is not a feature list. It is an admission that the unit of an API call has stopped being fixed.

## Why the request stopped being the unit

With an LLM API, two calls to the same endpoint, with the same key, can differ in cost by orders of magnitude. The length of the prompt, the length of the answer, the model you picked, whether part of the prompt came from a cache, and which service tier you asked for all change the price. Kong's cost formula above has a factor for nearly every one of those. A request limit of 1,000 calls a minute tells you almost nothing about what those 1,000 calls will cost.

Agents make this worse, not better. An agent does not make one call and stop. It loops, it retries, it calls tools, and it carries a growing context window with it. The number of requests is a poor predictor of the bill, and the people approving budgets are figuring that out.

## What does a plan look like now?

This is the part I care about, because I have spent years trying to get providers to publish their plans in a way machines can read. The [API Commons plans](https://github.com/api-commons/plans) work and the plans data we hold on [APIs.io](https://apis.io) were built around a world where a plan had a rate limit, a quota and a price per unit. Most of the time that unit was a call.

When each call has a variable cost, I think a plan has to say at least these things:

- **What the unit is.** Requests, input tokens, output tokens, cached tokens, images, seconds of audio. Not just "per call."
- **The price per unit, by direction.** Input and output tokens are priced differently almost everywhere, and cache reads and writes are priced differently again.
- **The tier or model the price applies to.** The same endpoint fronts many models.
- **The limits, in the same units as the price.** A token limit and a dollar budget, not only a request limit.
- **What happens at the limit.** Block, warn, downgrade to a cheaper model, or keep going and bill. Zuplo lets a spent budget fall back to a configured cheaper model instead of returning a 429. Cloudflare can route to a fallback model through Dynamic Routes. That behavior is part of the plan, and consumers deserve to know it.

None of that is exotic. It is what the gateways are already configured with. The problem is where it lives. Today it lives inside each gateway's policy config, typed in by the operator, in a format that only that gateway reads.

## The plan is now the gateway's job, and it should not be

When I look across these products, the gateway has quietly become the place where an API plan for AI is defined. The provider publishes an HTML pricing page. The operator reads it and types the numbers into Kong, Tyk, LiteLLM or whatever they run. Every operator does that separately, and every one of them has to notice when the price changes.

That is backwards from everything we learned doing API management. The plan should come from the provider, in a machine-readable form, and the gateway should enforce it. I will dig into exactly who owns that price table next week. For now I just want to name the shift. The request meter did not go away. It got company. And our idea of an API plan has to grow up to match the meters the gateways are already running.

If you are a provider with a variable-cost API, look at your pricing page and ask whether a gateway could configure itself from it. If you run a gateway, look at how many of the numbers in your config you typed in by hand. That gap is where the next round of API plan work is going to happen.
