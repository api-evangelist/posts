---
published: true
layout: post
title: 'What Have I Used, and What Do I Have Left?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-have-i-used-and-what-do-i-have-left.png
date: 2027-01-15 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Rate Limits
  - Usage
  - Quotas
  - FinOps
  - APIs.io
---

I wrote recently that [I can't segment what I spend on APIs](/2026/12/31/i-cant-segment-what-i-spend-on-apis/). This is the same problem from the other side. Of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/), this is the one with money attached, and 1,769 providers in the APIs.io catalog, 11%, answer some of it.

| Endpoint | Providers | Share |
|---|---|---|
| Usage | 1,328 | 8.3% |
| Credits left | 373 | 2.3% |
| Quotas or plan limits | 217 | 1.4% |
| Rate limits | 135 | 0.8% |

## Half an answer

Look at the gap between the first row and the last two. 1,328 providers will tell me what I've used. 1,206 of those have no separate endpoint for the ceiling. Some of them put the limit in the usage response, which is fine, but many don't.

Usage without a limit is a number without any meaning. If I've made 48,000 calls this month, I need to know whether I get 50,000 or five million. [DeepL](https://apis.io/providers/deepl/) handles this with one endpoint, described as "Check Usage and Limits," and that is really all it takes. [WP Engine](https://apis.io/providers/wpengine/) keeps them separate, with usage and limits both sitting under the account.

## Rate limits you can ask for

[GitHub](https://apis.io/providers/github/) has `GET /rate_limit`, and it's the best known example. [Heroku](https://apis.io/providers/heroku/) has one too. What's changed is that the AI providers have joined in. [OpenAI](https://apis.io/providers/openai/) lists rate limits by project. [Anthropic](https://apis.io/providers/anthropic/) lists them by organization and by workspace. [Mistral](https://apis.io/providers/mistral/) has them in its admin API.

Those AI endpoints mostly tell you what the limits are set to. GitHub's tells you what you have left. You need both, and it's worth being clear in your documentation about which one you're returning.

Response headers do this job on every call, and I'd want those first. But an agent planning a batch of ten thousand calls should be able to find out before it starts.

## Credits are the new balance

373 providers have an endpoint for credits. [OpenRouter](https://apis.io/providers/openrouter/) has `GET /credits`, and [X](https://apis.io/providers/x/) has one under usage. When you prepay, the balance is what decides whether the next call works, so it has to be something software can read. Finding out from a failed request at two in the morning isn't a billing notification.

## What good looks like

- One call returns used, limit, remaining and when it resets.
- It breaks down by key or project, so I can tell which of my workloads did it.
- Checking doesn't count against the thing I'm checking.
- If I prepay, the balance is there too.

You need to know [who you are](/2027/01/13/who-am-i-the-question-every-api-key-should-answer/) before any of this means much, because usage belongs to an account, a project or a key. The good ones are clear about which.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
