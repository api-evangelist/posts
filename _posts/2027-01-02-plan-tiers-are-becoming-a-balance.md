---
published: true
layout: post
title: "Plan Tiers Are Becoming a Balance"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/plan-tiers-are-becoming-a-balance.png
date: 2027-01-02 16:00:00 +0000
author: Kin Lane
tags:
  - Pricing
  - Billing
  - FinOps
  - API Economy
  - Providers
---

After setting up billing on Google Gemini again this month, I noticed how familiar it all felt:
- I put $25 on a card.
- I set a threshold below which it tops itself back up.
- I set a cap on what it can spend.

OpenAI works the same way. So do Anthropic, xAI, Mistral, OpenRouter, Together, Fireworks, Replicate and ElevenLabs. The AI providers have quietly settled on a way of paying for APIs that I think every usage-priced API should copy. I also think it is where plan tiers are headed.

## What the pattern looks like

You buy credit up front, in amounts you choose: $5, $10, $25, $100, or whatever you type in. Your usage draws the balance down. When it gets low, auto-recharge brings it back up to an amount you set. A spend limit stops it all from running away. As you pay more over time, you earn higher rate limits. Nobody asks you to pick a plan. You pick how much to commit, and the provider decides how much to trust you based on what you have actually paid.

That is the important change. A plan tier bundles a price, a quota and a commitment into one box and asks you to guess which box you fit. The prepaid pattern pulls those apart:
- The commitment is mine.
- The usage is metered.
- The safety rails are mine to set.
- The tier is earned, not chosen. [OpenAI](https://apis.io/providers/openai/) moves you up at $5, $100 and $500 paid. [Google Gemini](https://apis.io/providers/google-gemini/) moves you up at $100 and $1,000.

## Most APIs only got halfway

We swept the [APIs.io](https://apis.io) catalog. 954 providers talk about prepaid credit or a balance, and another 242 sell credit packs. Prepaying is everywhere. Only 89 providers add the safety rails, auto-recharge or a spend limit, on top of the prepaid balance. Only 22 let you turn auto-recharge on through their API.

The rails are what matter. A balance with no auto-recharge stops my work at two in the morning. A balance with auto-recharge and no cap is a credit card with no limit. Both have to be there, and both have to be something my code can set. More and more, it is my agents spending this money, not me in a dashboard.

## Who is doing it, and where

The full pattern clusters in three places:
- **Telephony and SMS**, which did prepaid first.
- **Inference, GPU and media generation**, where every call costs real compute.
- **Agent-native and x402 APIs**, where the buyer is software.

Even in those corners, fewer than 5% of providers have the whole thing. Outside them it is rare.

## What I want from every API

This is the money side of what I asked for in [I Can't Segment What I Spend on APIs](https://apievangelist.com/2026/12/31/i-cant-segment-what-i-spend-on-apis/):
- Let me buy credit by card in the amounts I choose.
- Let me turn on auto-recharge with a ceiling.
- Let me set a hard spend limit, and alerts below it.
- Tell me plainly whether topping up raises that limit.
- Tell me when my credits expire, on the pricing page itself.
- Let me read my balance and set all of this by API.
- When I run out, send me a 402 that says so, so my agents can tell "out of money" from "slow down".

I'll be working through this over the next few weeks on [APIs.io](https://apis.io/blog/), one piece of the pattern at a time: auto-recharge, spend limits, expiry, and the industries where this is already normal. If you are designing or redesigning your own billing, I packaged the pattern, the verified evidence from 23 providers and the catalog data as an agent skill: [Prepaid Credits Billing](https://skills.apievangelist.com/kits/prepaid-credits-billing/).
