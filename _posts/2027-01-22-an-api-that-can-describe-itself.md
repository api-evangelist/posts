---
published: true
layout: post
title: 'An API That Can Describe Itself'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-api-that-can-describe-itself.png
date: 2027-01-22 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - OpenAPI
  - Discovery
  - Agents
  - APIs.io
---

I spend a lot of my time finding OpenAPI definitions. Some are linked from the documentation, some are in a GitHub repository that may or may not be current, and some I find by guessing at a URL. The best place for the definition of an API has always been the API.

This is the fifth of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/), and 1,770 providers in the APIs.io catalog, 11%, can describe some part of themselves.

| Endpoint | Providers | Share |
|---|---|---|
| Agent files (llms.txt, agent card, MCP, x402) | 650 | 4.0% |
| OpenAPI | 633 | 3.9% |
| OAuth, OpenID and key metadata | 555 | 3.5% |
| Capabilities or scopes | 349 | 2.2% |
| Changelog or deprecations | 97 | 0.6% |

## The OpenAPI, from the API

633 providers document an endpoint that returns their OpenAPI, and `/openapi.json` is the path for most of them. [X](https://apis.io/providers/x/) has one, and so do [LaunchDarkly](https://apis.io/providers/launchdarkly/), [Snyk](https://apis.io/providers/snyk/) and [Socket](https://apis.io/providers/socket/). Snyk's goes a step further and lets you list the versions and fetch the one you want.

This number is low, and I know it's low. Many frameworks serve the definition on their own and never list it as an operation. But that's worth fixing. If it isn't in the contract, nobody knows whether they can depend on it.

What I like most about serving it from the API is that it stays honest. A copy in a repository can fall behind. The one coming off the running service has a much better chance of matching what is deployed.

## Agent files have already caught up

Slightly more providers document a file for agents than document their OpenAPI. 344 have an `llms.txt`, 245 have an agent card, 232 have something for MCP, and 115 have an x402 manifest for payments. These are new formats, and some of them may not last. OpenAPI has been around for over a decade and it's behind them.

I don't read that as OpenAPI losing. An agent card tells you who is there. You still need a contract to know what to call. But it does say something about where the energy is.

## Auth metadata does real work

The 555 providers with OAuth or OpenID metadata are the ones where a client can set itself up. The metadata says where to authorize, which grants work, and which keys to check a signature against. [Telnyx](https://apis.io/providers/telnyx/) documents its authorization server, its protected resource metadata and its keys. I've been writing about [how agents use this to find the door](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/), and it's the most standardized part of anything in this series.

## Almost nobody will tell you what changed

97 providers document a changelog or deprecations endpoint. [Getir](https://apis.io/providers/getir/) has one. A small one called AnyGas describes theirs as "what changed since you integrated," which is the best description of a changelog I've read.

Every integration breaks eventually, and it's usually because something changed and the news was in a blog post or an email to somebody who left. This is the cheapest gap in the whole series to close.

## What good looks like

- `GET /openapi.json` is public, current, and listed in the OpenAPI it returns.
- Anything you publish for agents links to it.
- `GET /changelog` returns dated entries, and says which operations are going away and when.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
