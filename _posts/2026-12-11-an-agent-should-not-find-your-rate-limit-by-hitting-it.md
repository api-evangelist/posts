---
published: true
layout: post
title: 'An Agent Should Not Find Your Rate Limit By Hitting It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-agent-should-not-find-your-rate-limit-by-hitting-it.png
date: '2026-12-11 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Rate Limits
  - HTTP Headers
---
Most API providers publish a rate limit. A thousand requests an hour. Fifty a second. Something like that, on a docs page.

That tells an agent the ceiling. It doesn't tell the agent where it is right now. And agents are very good at burning through a ceiling quickly, because they don't get tired and they don't pause to read.

So the agent runs until it gets a 429. Then it has to guess how long to wait. Too short and it gets another 429. Too long and the job takes all afternoon. Either way it learned your limit the hard way.

## The headers you already send

Here is the thing. Most gateways already send the answer. Remaining requests, when the window resets, how long to back off. The headers are on the wire on every response.

What's usually missing is the contract saying so. If your OpenAPI doesn't declare those headers, an agent or the client it was generated from doesn't know to look for them. The information is there and nobody reads it.

The Rate-Limit Signaling check on [APIs.io](https://apis.io) gives full credit when any response in your OpenAPI declares a header starting with `RateLimit` or `X-RateLimit`, or a `Retry-After`. A published rate-limits page earns half. The rule is public in the [rubric](https://apis.io/rating/dimensions/rate-limit-signal/).

## Where the market is

Of the 43,745 providers the check applies to, 42,405 don't get full credit (scored 2026-11-21, rubric 0.28.1). 1,340 do. Another 11,403 get partial credit, which tells you something useful: a lot of providers have written their limits down. They just haven't put the signal in the contract.

## What good looks like

[Zendesk](https://apis.io/providers/zendesk/) is a nice example. Its Tickets and Users contracts declare rate-limit response headers, so an agent working through a support queue can watch its budget and slow down before it gets cut off. On APIs.io, scored 2026-12-05, Zendesk shows Rate-Limit Signaling as verified.

So do [SendGrid](https://apis.io/providers/sendgrid/), [Twilio](https://apis.io/providers/twilio/), [Cloudflare](https://apis.io/providers/cloudflare/), [Visa](https://apis.io/providers/visa/) and [HERE](https://apis.io/providers/here/). These are high-volume APIs. For them, an agent that paces itself is an agent that doesn't flood support with "why am I getting 429s" tickets.

## Usually contract-only

This is one of the easiest kits in the set. The headers exist. The behaviour exists. The work is describing it, and the tidiest way is one shared 429 response that every operation can point at.

The [Rate-Limit Signaling fix kit](https://kits.apievangelist.com/kits/rate-limit-signaling/) gives you the exact scoring rule, a way to check which headers your gateway actually sends before you declare anything, a step-by-step fix with starter files, an OpenAPI Overlay that applies it across your contract, a check script that tests it the way the scorer does, and notes for the common docs platforms and gateways.

The kit teaches the fix. Your score moves when you publish the change and the public pipeline reads it.

Let agents slow down on their own. [Get the kit here](https://kits.apievangelist.com/kits/rate-limit-signaling/).
