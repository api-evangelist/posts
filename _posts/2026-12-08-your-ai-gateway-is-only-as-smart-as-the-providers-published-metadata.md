---
published: true
layout: post
title: "Your AI Gateway Is Only as Smart as the Provider's Published Metadata"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata.png
date: '2026-12-08 20:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - API Governance
  - Kin Score
  - Agent Readiness
  - Pricing
  - Rate Limits
---
Yesterday I wrote that [the gateway now has to understand the payload](/2026/12/07/the-gateway-now-has-to-understand-the-payload/). That came out of [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill)'s talk at apidays Paris, where he argued that what separates an AI gateway from an API gateway is that it makes decisions about meaning and about money. It routes, caches and blocks based on what a request means, and it meters tokens and dollars instead of requests. I want to follow that thread to where I spend most of my time, which is the provider side. An AI gateway can only make those decisions well if someone has told it what things mean and what they cost. Right now, mostly, no one has.

## The gateway is guessing about money

Look at how AI gateways do cost control. [Kong](https://developer.konghq.com/ai-gateway/), Tyk, [Zuplo](https://zuplo.com/docs/ai-gateway/usage-limits), [LiteLLM](https://docs.litellm.ai/docs/proxy/budgets), [Envoy AI Gateway](https://aigateway.envoyproxy.io/docs/capabilities/traffic/usage-based-ratelimiting) and others all keep the old request limiter and add a second meter beside it, counting tokens or dollars. The dollar figures come from a price table that the gateway operator types in, or from a registry the gateway vendor maintains. Zuplo and Tyk say plainly that their numbers are estimates that can differ from the bill.

They have to estimate, because the providers do not publish prices in a form a machine can use. OpenAI and Anthropic each invented their own token rate limit headers, [`x-ratelimit-remaining-tokens`](https://developers.openai.com/api/docs/guides/rate-limits) and [`anthropic-ratelimit-tokens-remaining`](https://docs.claude.com/en/api/rate-limits), and both report tokens, never dollars. The [IETF RateLimit header fields draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) has a generic quota unit and a per-request cost parameter, but the only units it registers are requests, content bytes and concurrent requests. There is no token, and no currency. On the payment side, x402 and the other agent payment protocols standardize paying, but the server dictates the price, and nothing covers a quote, a negotiation or a return. That is the gap Mark named on stage.

## The gateway is guessing about meaning, too

Semantic routing, semantic caching, tool selection and guardrails all work better when the provider has described what each operation does, who it is for, what data it touches and what it costs. An agent gateway choosing between tools is reading tool descriptions. AWS's AgentCore Gateway literally runs [semantic search over tool metadata](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-semantic-search.html) to pick tools. If the description is empty or vague, the gateway is matching against nothing.

## What the catalog says

I ran the numbers across the [APIs.io](https://apis.io) catalog. These come from an October snapshot of the Kin Score and Agent Readiness checks, covering about 33,000 scored providers, with the AI and LLM providers broken out (about 5,400 scored). They count only what the provider itself publishes, not what we generated for them.

| What a gateway needs | All providers | AI providers |
|---|---|---|
| OpenAPI published | 31.4% | 30.6% |
| Every operation described (of those with OpenAPI) | 7.2% | 4.9% |
| OAuth scopes fully listed (of those with OpenAPI) | 8.7% | 5.5% |
| llms.txt | 32.6% | 48.6% |
| MCP server | 12.4% | 21.2% |
| A2A agent card | 1.3% | 3.1% |
| Plans published | 10.3% | 24.1% |
| Rate limits documented | 6.3% | 7.6% |
| Deprecation policy | 4.2% | 4.6% |
| Status page | 12.0% | 13.3% |

Two things jump out at me. First, the AI providers lead on the surfaces aimed at agents. Half publish llms.txt, a fifth run an MCP server, and they are more than twice as likely to publish plans. They know agents are coming.

Second, they do not lead on the metadata a gateway actually routes and spends by. Fewer than one in twenty AI providers with an OpenAPI describe every operation. Fewer than one in ten document their rate limits. Under five percent publish a deprecation policy. The metadata that would let a gateway make good semantic and economic decisions about AI APIs is thinner at the AI providers than it is across the rest of the catalog.

## Governance is where gateway intelligence comes from

This is why I keep saying governance is not overhead. Everything I score with the [Kin Score](https://apis.io) and Agent Readiness is, it turns out, an input to an AI gateway. Operation descriptions are what semantic routing and tool selection read. OAuth scopes are what tool-level authorization should be built on, instead of every gateway reinventing per-tool permissions in its own policy language. Plans and rate limits are what budgets and token limits should be configured from, instead of a price table someone typed in. Deprecation policies tell a gateway when a route is going away. A status page tells it when to fail over.

When providers do not publish this, each gateway operator fills the gap by hand, in a vendor-specific format, and the guesses drift. When providers do publish it, every gateway, agent and integrator gets the same answer.

## What I am going to do about it

A few concrete things, some of which are already in motion:

- **Measure what we do not measure yet.** The Kin Score has no check for machine-readable cost or quota per operation, for the standard RateLimit headers, for a provider's own usage and billing APIs, or for AI model metadata such as context windows and token prices. Those belong in the rubric.
- **Propose the missing pieces.** A token unit and a currency unit for the IETF RateLimit draft. A pricing property in APIs.json with per-unit rates that a gateway can load directly. Both are small, and both would remove a whole class of guessing.
- **Score x402 and agent commerce properly.** We measured x402 once, in September, with 7 of 32 tagged providers serving a real payment response. That should be a regular check.
- **Show gateway vendors the data.** If your gateway does semantic caching or token budgets, the providers in your traffic are publishing far less than you need. I would like to work with gateway vendors on reading published metadata instead of maintaining their own tables.

AI gateways are getting smarter fast. But a gateway can only be as smart as what it is told, and right now providers are telling it very little. That is not a gateway problem. It is an API governance problem, and it is one we already know how to work on.
