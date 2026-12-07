---
published: true
layout: post
title: 'Cloud Native Scaled for Free, Agent Native Pays for Every Step'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/cloud-native-scaled-for-free-agent-native-pays-for-every-step.png
date: '2026-12-11 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - AI Agents
  - Inference Costs
  - Model Routing
  - API Economy
---
One line from [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill)'s talk at apidays Paris has stuck with me more than the others. He said cloud native was not penalized for scale, but agent native is, and the reason is inference cost. I did not find a recording or write-up of the talk online, so take that as my notes from the room. But I think it is the most useful sentence anyone has said about AI gateways this year, because it explains why the meters I wrote about in [every gateway now has a second meter](/2026/12/09/every-gateway-now-has-a-second-meter/) exist at all.

## What "not penalized for scale" meant

The deal we got with cloud native was that the marginal cost of one more request trended toward zero. You paid for compute, storage and bandwidth, and those got cheaper per unit as you grew. Serving the millionth request to a REST API cost about the same as serving the thousandth, and often less, because you had caching, CDNs and reserved capacity working for you. That is a big part of why the API economy grew the way it did. Providers could give away generous free tiers, and plans could be priced per thousand calls, because each call was cheap and predictable.

The API gateway was built for that world. It counted requests, enforced quotas and protected the backend from overload. Its job was capacity, not cost.

## What changes with agents

Inference does not work like that. Every call to a model costs real money that scales with the input and the output, and agents are designed to make a lot of calls. They plan, call tools, read the results, reflect and try again, often carrying an ever-growing context window from step to step. A single task can become dozens of model calls, and each one is paid for.

Gartner has put numbers on this. According to [VentureBeat's write-up](https://venturebeat.com/ai/gartner-says-agent-costs-will-rise-fivefold-by-2028-even-as-tokens-get-cheaper-here-is-how-to-keep-them-in-check) of Gartner's [August forecast](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028), inference costs per agentic workflow will rise more than fivefold through 2028. Gartner also says routing a task to an agentic reasoning model raises inference costs by at least 5X compared with a basic chatbot interaction. And it names the trap most of us have fallen into: "Falling token prices have led many enterprises to assume AI costs will fall with them."

That is the penalty. The price per token goes down, and the number of tokens per job goes up faster. Scale makes it worse, not better. The more successful your agent is, the more it runs, and the more you pay. That is the opposite of the cloud native curve.

## Cheaper tokens are not the lever

I keep hearing that this will sort itself out because models keep getting cheaper. I do not think that holds. If the unit price falls and the units per workflow rise more steeply, the bill grows. You cannot wait it out. You have to manage how many tokens go where, and on which model.

This is why I do not think token-based rate limiting is the answer either, at least not on its own. A token limit is still a capacity tool. It tells you to stop. It does not tell you how to do the same job for less.

## Routing is the lever that scales

Gartner's own advice, again per [VentureBeat](https://venturebeat.com/ai/gartner-says-agent-costs-will-rise-fivefold-by-2028-even-as-tokens-get-cheaper-here-is-how-to-keep-them-in-check), is to "Enforce automated routing of queries to the most cost-efficient model," which in practice means sending each request to the cheapest model that can handle it and not letting frontier models get called by default for everyday work. That moves the gateway from counting to choosing.

Some of this already exists:

- [OpenRouter](https://openrouter.ai/docs/guides/routing/provider-selection) lets you set `sort` to `price`, `throughput` or `latency`, cap what you will pay with `max_price` in dollars per million prompt and completion tokens, or append `:floor` to a model slug to sort by price. Its default routing weighs what a good response would cost at each provider alongside throughput, latency and reliability.
- [Cloudflare's spend limits](https://blog.cloudflare.com/ai-gateway-spend-limits/) can send requests to a fallback model through Dynamic Routes when a dollar budget is reached, instead of just blocking.
- [Zuplo](https://zuplo.com/docs/ai-gateway/usage-limits) can route to a configured fallback model when a blocking budget runs out, and only returns a 429 if there is none.
- Provider-side caching is a lever too. Anthropic's [rate limits documentation](https://platform.claude.com/docs/en/api/rate-limits) notes that cached input tokens do not count toward its input-tokens-per-minute limit and are billed at a fraction of the base input price.

What I notice about every one of those is that the routing decision needs to know what each option costs and what each option can do. That brings me right back to the provider side.

## A router is only as good as what it knows

To route to the cheapest capable model, a gateway needs a machine-readable price for each model, a description of what each model or API is good at, and a signal of how much headroom is left before it gets throttled. Most of that is not published in a form a gateway can read. I showed in [your AI gateway is only as smart as the provider's published metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/) how thin it is. Looking at the latest [APIs.io](https://apis.io) Agent Readiness numbers (scored December 5, 2026, rubric 0.30.0), 95.3% of the 13,494 scored providers in the artificial intelligence industry fail the rate-limit signaling check, and 97.7% publish no agentic commerce well-known document. The providers selling the most expensive calls are publishing the least about what those calls cost and how many you get.

So here is how I would frame Mark's point for the people I work with. Cloud native let us ignore unit economics because the units were cheap and stable. Agent native will not. The governance work now is making cost and capability visible enough, at the provider, that routing can happen automatically and honestly. Without that, every gateway guesses, and the agent pays for every step on the most expensive model in the room.

I will spend the next few posts on the pieces that are missing: who owns the price table, why payment protocols do not cover price, what rate limit headers do and do not say, and how the gateway's estimate ever meets the invoice.
