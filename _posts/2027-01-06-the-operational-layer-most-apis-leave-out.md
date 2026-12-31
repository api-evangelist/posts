---
published: true
layout: post
title: 'The Operational Layer Most APIs Leave Out'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-operational-layer-most-apis-leave-out.png
date: 2027-01-06 18:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - OpenAPI
  - Rate Limits
  - Health
  - APIs.io
---

As I do more onboarding work with API providers, I keep noticing how much easier everything gets when the API can answer questions about itself. Not questions about payments or messages or whatever the product is. Questions about the API: is it up, who does it think I am, what have I used, where is the OpenAPI.

I've been calling these operational APIs. They aren't what anyone buys, but they decide how much work it is to depend on what they did buy. So I went looking through every OpenAPI in the APIs.io catalog to see which ones exist, what types there are, and how common they are.

## Seven questions

The operational endpoints I found sort into seven questions a consumer asks:

| Question | What answers it | Providers | Share |
|---|---|---|---|
| Is it up? | health, status, version, metrics | 3,573 | 22.2% |
| Who am I? | current user or key, key management, introspection | 3,500 | 21.8% |
| What have I used? | usage, credits, quotas, rate limits | 1,769 | 11.0% |
| What does it cost? | price lists, plans, my subscription | 975 | 6.1% |
| Can you describe yourself? | OpenAPI, agent files, auth metadata, changelog | 1,770 | 11.0% |
| What happened? | webhook deliveries, audit logs, request logs | 1,369 | 8.5% |
| Can I get in, and talk back? | client registration, agent signup, feedback | 731 | 4.5% |

Just under half of the providers, 46%, document at least one operational endpoint. That sounds healthy until you look at how they combine. Most of those providers answer one or two of the questions. Only 27 answer all seven.

## The set I keep wanting

When I'm onboarding, what I want most is health, the OpenAPI, and some way to see usage or limits. **One hundred providers document all three.** That is 0.6% of the catalog.

If I ask for usage and limits as separate things, so health, OpenAPI, usage, and rate limits or quotas, it drops to fourteen. [WP Engine](https://apis.io/providers/wpengine/) is the one most people will recognize. Its API has `/status`, `/swagger`, and account-level usage and limits. It's a hosting company, and somebody there clearly thought about what it's like to run something on top of their API.

## Rate limits are the thinnest

Rate limits are the operational detail everybody asks about, and the one you're least likely to be able to ask the API for. 1,328 providers document a usage endpoint. 135 document one for rate limits. [GitHub](https://apis.io/providers/github/) has had `GET /rate_limit` for years, and it is still the one I point people at.

Some providers report limits in response headers instead, which I didn't count here. Headers are good, but they only tell you where you stand after you've made a call.

## Agents are pulling this forward

There are 650 providers whose OpenAPI includes a file meant for agents, like an `llms.txt` or an agent card. 60% of them also document a health endpoint, against 16% of everyone else. 25% document where to get their OpenAPI, against 3%.

I don't think that is because agents need health checks more than people do. A person can work around a missing endpoint by opening a dashboard, reading a status page or emailing support. An agent can't, so the providers building for agents end up putting it in the API. The rest of us get the benefit.

## Five to start with

If you run an API and have none of this, I'd start with five, using the paths that are already the most common:

- **`GET /health`** says whether the service is up, without a key.
- **`GET /openapi.json`** returns the current contract.
- **`GET /me`** says who this credential belongs to and what it can do.
- **`GET /usage`** says what has been consumed this period.
- **`GET /rate-limits`** says what the limits are and what is left.

None of these are hard to build, and most providers already have the data in a dashboard.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.

I'll be taking the seven questions one at a time through January, with who does each one well and what is missing.
