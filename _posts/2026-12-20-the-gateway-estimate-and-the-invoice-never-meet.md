---
published: true
layout: post
title: 'The Gateway Estimate and the Invoice Never Meet'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-gateway-estimate-and-the-invoice-never-meet.png
date: '2026-12-20 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - FinOps
  - FOCUS
  - Chargeback
  - Pricing
---
There are two numbers for what your AI usage cost you. One comes from the gateway, which watches every request go by, counts the tokens and multiplies them by a price. The other comes from the provider's invoice, or from your cloud bill. In a perfect world they would match. In the world I have been reading about all month, nobody is responsible for making them match, and there are good reasons they will not.

This is the last of my posts on the economics side of [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill)'s apidays Paris talk, after [rate limit headers count tokens, never dollars](/2026/12/19/rate-limit-headers-count-tokens-never-dollars/).

## The gateway's number

Every gateway I looked at computes cost the same basic way: tokens from the response times a price from a table. [Tyk AI Studio](https://tyk.io/docs/ai-management/agents/track-and-cap-agent-token-spend) is unusually direct about it. It uses "the model prices that you set," and it says it does not estimate cost from your invoice. [Kong](https://developer.konghq.com/ai-gateway/model-cost-management/) uses per-million-token prices configured on each target, or its own price catalog, adjusted for cache reads and writes, context size and service tier. [Zuplo](https://zuplo.com/docs/ai-gateway/usage-limits) uses its list prices or yours.

These numbers are also running numbers, not final ones. Tyk describes budget control across multiple gateways as ["eventually-accurate,"](https://tyk.io/docs/ai-management/ai-studio/budgeting) with spend shared through a periodic pulse, so a small overrun is possible under heavy load. Azure API Management's [`llm-token-limit`](https://learn.microsoft.com/azure/api-management/llm-token-limit-policy) policy warns that its remaining-quota figure is an estimate that may be larger than expected, that streamed completions are estimated, and that it tracks usage separately at each gateway rather than across the whole instance.

None of that is a criticism. A gateway has to decide in real time, and an estimate is the right tool for that. The problem is when the estimate becomes the number someone puts in a chargeback report.

## The invoice's number

On the other side, the FinOps world has been doing serious work. [FOCUS 1.2](https://www.finops.org/insights/focus-1-2-available/) added columns for virtual currencies like credits and tokens: `PricingCurrency`, `PricingCurrencyListUnitPrice`, `PricingCurrencyContractedUnitPrice` and `PricingCurrencyEffectiveCost`. The [FOCUS for AI](https://focus.finops.org/technology-categories/focus-for-ai/) guidance maps token volume to `ConsumedQuantity` and `ConsumedUnit`, the model and price point to `SkuId`, `SkuPriceId` and `PublisherName`, and the charge to `BilledCost`.

But Microsoft's FinOps team points out the gap in [who ordered all these tokens](https://techcommunity.microsoft.com/blog/FinOpsBlog/who-ordered-all-these-tokens-giving-ai-spend-a-name-in-focus/4547978). FOCUS gives a clean record of what you were billed, but no column that says "this is an output token" or "this belongs to Copilot." Token direction is buried in meter-name fragments like "Inp" and "Outp," and their fix is a meter map that adds those labels to each cost row.

The cloud bill has its own grain. On AWS, Bedrock [application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-application-inference-profiles.html) carry cost allocation tags into Cost Explorer and the Cost and Usage Report. AWS notes that they deliver aggregated billed dollars, per usage type per day, not per-request cost, and that cost allocation tags are not retroactive. Only costs incurred after you activate them are tagged.

## Where the two numbers drift

So the gateway knows each request, the team, the app, the user and the token counts, but prices them from a table it does not own. The invoice knows the real dollars, with discounts and commitments applied, but at a coarser grain and with weaker labels. They drift for reasons that are easy to list:

- **The price table is stale or wrong.** A provider changes a price, adds a tier or a cache rate, and the gateway config does not follow. This is the subject of [who owns the price table](/2026/12/15/who-owns-the-price-table/).
- **Cached tokens.** Anthropic [bills cache reads](https://platform.claude.com/docs/en/api/rate-limits) at a fraction of the base input price. A gateway that does not model cache reads and writes separately will be wrong whenever caching kicks in.
- **Negotiated rates and commitments.** FOCUS has a contracted unit price and commitment discount columns because real bills include them. A list price table does not.
- **Tiers and thresholds.** Context-size pricing and service tiers change the price per token on the same model.
- **Usage the gateway never saw.** Anything that did not go through the gateway is on the invoice and not in the gateway.
- **Timing and grain.** Daily aggregated billing on one side, per-request estimates on the other, and tags that only apply from the day they were turned on.

## Who reconciles?

Right now, a person does, by hand, if anyone does. The gateway vendor's job ends at the estimate. The provider's job ends at the invoice. The FinOps team gets a FOCUS export on one side and a gateway analytics dashboard on the other, and joins them in a spreadsheet.

I do not think a better reconciliation tool is the real fix, although one would help. The real fix is moving the shared facts upstream, to the provider, where both sides can read them. If a provider publishes machine-readable prices, by unit and direction and currency, the gateway's estimate starts from the same prices as the invoice. If the provider's usage and billing APIs label tokens as input, output and cached, the FinOps meter map does not have to be reverse-engineered from meter names. If the provider uses the same SKU identifiers in its pricing file and its FOCUS export, the two numbers can be joined without guessing.

All of those are things a provider can publish, and things we can measure on [APIs.io](https://apis.io). In an October snapshot of our scoring, fewer than 2% of providers had anything we could credit as FinOps-mapped usage data. That is the gap I want the Kin Score to make visible, alongside the [pricing work in APIs.json](/2026/12/15/who-owns-the-price-table/).

The gateway estimate and the invoice will never be exactly the same number. But they should start from the same price, count the same units and use the same names. Today they do not, and it is nobody's job to notice.
