---
published: true
layout: post
title: 'Me, Whoami, and Mine'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/me-whoami-and-mine.png
date: 2027-01-14 16:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - API Design
  - Authentication
  - OpenAPI
  - APIs.io
---

I wrote yesterday about [the question every API key should answer](/2027/01/13/who-am-i-the-question-every-api-key-should-answer/), and it left me wanting to look closer at two little words. APIs use `me` and `whoami` as if they mean the same thing, and I don't think they do. Then there is a third idea hiding behind them, which is "mine."

So I went back through the OpenAPI definitions in the APIs.io catalog and counted all three.

| Pattern | Providers | Share |
|---|---|---|
| `/me` | 1,765 | 11.0% |
| `/whoami` | 204 | 1.3% |
| `/me/albums`, `/articles/me`, `/orders/mine` | 1,009 | 6.3% |

## Me is a person

`/me` won. It shows up with nearly nine times as many providers as `/whoami`, and it reads the way it sounds. [Spotify](https://apis.io/providers/spotify/) describes `GET /me` as "Get Current User's Profile." [Figma](https://apis.io/providers/figma/) says "Get current user." You signed in, and here you are.

That made sense when there was always a person on the other end. It gets stranger when there isn't. [Notion](https://apis.io/providers/notion/) has `/users/me`, and what it gives you is the bot user that belongs to your token. [Anthropic](https://apis.io/providers/anthropic/) has `/organizations/me`, where me is a company.

## Whoami is a credential

`whoami` comes from the command line, where you type it because you've lost track of which account you're in. It has kept some of that meaning. [Airtable](https://apis.io/providers/airtable/) describes its version as "Get Current User and Scopes," so you find out who you are and what you can do in the same call. My favorite summary in the whole catalog is from [Chartlink](https://apis.io/providers/chartlink-app/): "Verify your key — always call this first."

I checked how often the summary for each one mentions a key, a token, scopes, permissions, or the caller. For `/whoami` it was 34% of providers. For `/me` it was 21%. That's a rough measure, and plenty of `/me` endpoints do describe the credential. But the lean is there.

Only 41 providers have both. [Mistral](https://apis.io/providers/mistral/) is one of them.

## Mine is everything else

The third pattern is the one I find most interesting. Once an API knows who you are, `me` can stop being an answer and become a place to start. Spotify has `/me/albums`. [DEV](https://apis.io/providers/dev-to/) turns it around with `/articles/me`. [Microsoft Graph](https://apis.io/providers/microsoft-graph/) has gone the furthest of the big names, with more than 900 documented paths underneath `/me`.

I expected mostly content here, but the most common thing under `/me` is usage, followed by profile, export, notifications, sessions, and API keys. Many providers have quietly built a self-service account area this way.

I like the pattern because the caller never has to know its own ID. You don't look up a user number and paste it into the next path, and there is no ID sitting in the URL for someone to change to a different one. The cost is that the same URL returns something different to everyone who calls it, so you have to be careful about caching.

There are also 403 providers with a "mine" and no "who am I" that I could find. They'll give you your things without telling you who they think you are.

## What I'd do

- **`GET /me`** for the person or account, because that's the path people will guess.
- **`GET /whoami`** for the credential: what kind it is, who it acts for, its scopes, and when it expires.
- **`/me/{things}`** for anything that belongs to the caller, instead of making them pass their own ID.

If you only want one endpoint, make it `/me` and put the credential in the response.

An agent is the reason to separate them. It's usually acting for somebody, so "who am I" has two honest answers: the agent holding the key, and the person it's working for. One `me` can't be both, unless the response says which is which.

## How I counted

These numbers come from the same place as the rest of [this series](/2027/01/06/the-operational-layer-most-apis-leave-out/): the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build, with 16,070 providers that have at least one operation. I only counted `GET`. Deciding when `/me` means identity, like `/users/me`, and when it means "mine," like `/articles/me`, was a judgment call based on the word in front of it. These are documented operations, not tested ones, so read every number as a minimum.
