---
published: true
layout: post
title: 'Who Owns the Price Table?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/who-owns-the-price-table.png
date: '2026-12-15 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - APIs.json
  - API Commons
  - Pricing
  - API Plans
---
Every AI gateway that shows you a dollar figure is multiplying tokens by a price. The question I keep asking is where that price comes from. I went and looked, and the answer is almost never "from the provider." It comes from a table someone typed in, or from a table the gateway vendor maintains for you. The provider whose API is being metered is usually not in the loop at all.

This builds on [every gateway now has a second meter](/2026/12/09/every-gateway-now-has-a-second-meter/) and on what I wrote about the [provider's published metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/). The meter exists. The price behind it does not have an owner.

## Who types in the prices today

Here is what the documentation says:

- **Kong** computes cost from `input_cost` and `output_cost`, each a price per million tokens, set on each target of an AI Model, with optional cache and tier factors ([model cost management](https://developer.konghq.com/ai-gateway/model-cost-management/)). In AI Gateway 2.3 and later, a target with no cost fields falls back to dynamic pricing from Kong's own AI Cost Management price catalog.
- **Tyk AI Studio** calculates cost from "the model prices that you set" ([track and cap agent token spend](https://tyk.io/docs/ai-management/agents/track-and-cap-agent-token-spend)).
- **Zuplo** uses "Zuplo's list prices, or your own where you've set" custom prices ([usage limits](https://zuplo.com/docs/ai-gateway/usage-limits)).
- **Portkey** counts toward a budget only the requests it has pricing data for ([budget limits](https://portkey.ai/docs/product/ai-gateway/virtual-keys/budget-limits)).
- **OpenRouter** is the exception that proves the point. Its [models API](https://openrouter.ai/docs/api-reference/models) returns a `pricing` object with `prompt` and `completion` as strings in USD per token, with `"-1"` for dynamic routers and `"0"` for free models. But OpenRouter is a reseller publishing its own prices, not the model providers publishing theirs.

So there are two kinds of price table. One is typed in by each gateway operator. The other is curated by a gateway or aggregator vendor. Both are copies of HTML pricing pages, made by people other than the provider, and every one of them has to notice when the provider changes a price, adds a tier or introduces a new cache rate.

## The providers are not publishing it

I went looking for a machine-readable price feed from the major model providers and did not find one. They publish prices as tables on web pages. And it is not just the AI providers. In an October snapshot of our scoring across the catalog, about one in ten providers had a machine-readable plan we could credit to them, and about one in four AI providers did. Pricing page links were more common, but a link to an HTML page is not something a gateway can load. A lot of the plans data we hold on [APIs.io](https://apis.io) exists because we derived it from those pages ourselves, which makes us one more party maintaining a copy.

That is a governance problem, not a gateway problem. The price is the provider's to state. Everyone else should be reading it, not retyping it.

## What we already have to build on

I have been working on this for a while through [API Commons](https://github.com/api-commons/plans), where the plans schema describes an API's plans and pricing in YAML. One of the examples in that repository, [claude-openai-gemini-pricing.yaml](https://github.com/api-commons/plans/blob/main/claude-openai-gemini-pricing.yaml), is a machine-readable version of the Claude, OpenAI and Gemini pricing pages. Each model has entries with a `metric` of `token`, a `unit` of `1M`, a `label` such as Input, Output, Read Prompt Caching or Write Prompt Caching, a `price`, a `geo`, and optional `minimum` and `maximum` for prices that change past a context threshold, like the under and over 200K token tiers.

[APIs.json](https://apisjson.org) already has a `Pricing` property type, which providers use today to point at their pricing page. The plumbing is there. What is missing is the agreed shape of the data at the other end of that pointer.

## What I added

I have now added machine-readable per-unit pricing to the [API Commons plans schema](https://github.com/api-commons/plans/blob/main/plans-json-schema.yml), and the [APIs.json Pricing property](https://apisjson.org) now points at it. The goal is that a provider can publish one file that any gateway, router or FinOps tool can load. The new fields are optional, so every existing plans document still validates. Each price entry can now carry:

- **What is being metered.** A `unitMetric` of request, input-token, output-token, cached-input-token, cache-write-token, character, second or byte, with `x-` values for anything else.
- **The quantity it is priced per,** such as one million tokens, as `perQuantity`, and the price itself as a number in `unitPrice`. Cost is units divided by `perQuantity` times `unitPrice`, with no parsing of "$4 / MTok" strings.
- **The currency,** as an ISO 4217 code, stated rather than assumed to be US dollars.
- **The model or operation it applies to,** by model id, or by an OpenAPI `operationId` or path and method, so a price can be bound to the exact call a gateway is routing.
- **When it was verified and where it came from,** with `effectiveDate` and `source`, so a consumer can tell whether its copy is stale.

The [worked example](https://github.com/api-commons/plans/blob/main/plans-example-token-pricing.yml) prices one model's input, output, cache read and cache write tokens, plus per-request and per-hour server-side charges, all read from the provider's own pricing page and dated. An entry looks like this:

```yaml
- label: Output tokens
  metric: token
  timeFrame: usage
  price: "$20 / MTok"
  unitMetric: output-token
  perQuantity: 1000000
  unitPrice: 20
  model: claude-opus-5-5
  operation: {path: /v1/messages, method: post}
```

The schema is a first version, and I want to work out the rest in the open, in the API Commons plans repository and through APIs.json.

## Who I want to hear from

If you build a gateway, I want to know what you would need to read your price table from a provider's APIs.json instead of maintaining it yourself. Kong's fields, OpenRouter's pricing object and the API Commons entries are close enough that I think one shape can serve all of them.

If you are a provider, I would like you to try publishing your pricing this way, even as a draft. Once a provider publishes, we can score it on [APIs.io](https://apis.io) as first-party evidence in the Kin Score instead of something we derived, and every gateway that reads it gets the same number you bill.

Nobody has adopted this yet. The shape is published, and it is a starting point. But the price table has to live somewhere, and right now it lives in thousands of gateway configs that disagree with each other. I would rather it lived with the people who set the price.
