---
published: true
layout: post
title: 'Who Am I? The Question Every API Key Should Answer'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/who-am-i-the-question-every-api-key-should-answer.png
date: 2027-01-13 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Authentication
  - API Keys
  - Identity
  - APIs.io
---

I have a lot of API keys. More than a few of them are sitting in an environment file with a name that made sense to me the day I created it. What I want to do with each one is ask the API: who is this, what account does it belong to, and what is it allowed to do?

This is the second of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/), and 3,500 providers in the APIs.io catalog, 22%, have something that answers part of it.

| Endpoint | Providers | Share |
|---|---|---|
| Current user, account or key | 2,867 | 17.8% |
| API key management | 1,048 | 6.5% |
| Credential check | 157 | 1.0% |
| Token introspection | 123 | 0.8% |

## The user isn't the key

`GET /me` is the most common path by a wide margin. Most of the time it tells you about the person: a name, an email, an account. That's helpful, but it isn't the whole answer when what you're holding is a key.

The better ones describe the credential. [Fastly](https://apis.io/providers/fastly/) has both, `/current_user` for the person and `/tokens/self` for the token. [Genesys](https://apis.io/providers/genesys/) separates the user, the organization and the token into three endpoints. [Adyen](https://apis.io/providers/adyen/) uses `/me` for the details of the API credential itself. [Notion](https://apis.io/providers/notion/) returns the bot user behind your token, which is an honest answer to who is making this call.

For an agent this matters even more. It gets handed a credential and has to work out what it can do before it does something. The alternative is trying things and reading the 403s.

## Checking without side effects

157 providers have an endpoint that just says whether a credential is good. [Cloudflare](https://apis.io/providers/cloudflare/) has `GET /user/tokens/verify`, and it's the first call I'd want to make in any setup script. Without one, people test keys by calling something real, and hope it was a harmless choice.

## Rotation is the missing verb

1,048 providers have some part of key management in their API. When I looked at what the operations do, it thinned out:

- **830** can create a key.
- **774** can delete or revoke one.
- **699** can do both.
- **140** have an explicit way to rotate or regenerate one.

You can build rotation from create and revoke, and plenty of people do. But a rotate operation can handle the overlap for you, where the old key keeps working while the new one rolls out. That overlap is the part that causes outages. Rotation that takes a person and a dashboard tends to not happen until something has already leaked.

## What good looks like

- `GET /me` describes the credential as well as the person: account, scopes, environment and expiry.
- It works with any valid key, whatever its scopes.
- Keys can be created, listed, rotated and revoked by API.
- The list shows when each key was last used, so I know which ones I can kill.

It pairs well with the [health check](/2027/01/08/is-your-api-up-and-can-i-ask-it/). Is it up, and does it know who I am? Those two calls settle most failed setups.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
