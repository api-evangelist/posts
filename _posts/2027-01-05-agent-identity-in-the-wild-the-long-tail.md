---
published: true
layout: post
title: 'Agent Identity in the Wild: The Long Tail'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-the-long-tail.png
date: 2027-01-05 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Standards
  - Agent Identity in the Wild
---

The first four posts in this series covered the standards with big numbers: [Protected Resource Metadata and client registration](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/) in the thousands, [CIMD](/2026/12/26/agent-identity-in-the-wild-who-is-behind-cimd/) near four thousand, [ID-JAG](/2026/12/29/agent-identity-in-the-wild-the-id-jag-early-movers/) at 139. This one is about the rows further down [the scoreboard](/2026/12/22/agent-identity-in-the-wild-the-scoreboard/), Token Exchange, CIBA and auth.md. They are small, and each one answers a question about agents that the big standards leave open: how an agent acts *on behalf of* someone, how it asks a human for permission when the human is not in front of it, and how it gets an identity with no human involved at all.

## Token Exchange: 299 providers, and the platforms carry a third

[OAuth Token Exchange](https://apis.io/standards/token-exchange/) (RFC 8693) lets a service trade one token for another, typically to act on behalf of a user with a narrower token than the one it was handed. It is also the grant ID-JAG is built on. On 20 and 21 December, **299 providers on 311 hosts** listed it in their authorization server metadata, and 129 of those hosts are MCP servers.

I read the authorization server metadata behind every one of them. **185** run their own server: [Twilio](https://apis.io/providers/twilio/) on `id.twilio.com`, PostHog, MongoDB, Hugging Face, Atlassian, Optimizely, Amplitude, Medplum and Recorded Future among them. The rest come from platforms: **61** are [Auth0](https://apis.io/providers/auth0/) tenants, **56** are [WorkOS](https://apis.io/providers/workos/) AuthKit, and 6 are Descope. Token Exchange is one of the places where a product's choice of identity vendor decides what it advertises.

It also travels with ID-JAG. 101 of the 147 hosts advertising ID-JAG also list Token Exchange, which is what you would expect from the specification, and what you would hope to see if the enterprise-managed path is being built properly rather than bolted on.

## CIBA: 102 providers asking a human from a distance

[Client-Initiated Backchannel Authentication](https://apis.io/standards/ciba/) is the OpenID flow for "the agent needs approval, so send the person a push notification and wait." It was designed for call centers and banking. It turns out to be exactly what an agent needs before it does something expensive or irreversible.

**102 providers on 104 hosts** advertise a backchannel authentication endpoint. **60** of those hosts are Auth0 tenants, which is Auth0 shipping asynchronous authorization as part of its agent tooling, and 6 are Descope. The **37** that run CIBA on their own servers are the more telling list: [Twilio](https://apis.io/providers/twilio/), [FactSet](https://apis.io/providers/factset/), [The Trade Desk](https://apis.io/providers/trade-desk/), [You.com](https://apis.io/providers/you-com/), [Karbon](https://apis.io/providers/karbonhq/), Linktree, CM.com, SurrealDB, Lightrun, Signal AI, Persado, Zywave and b.well. Financial data, advertising spend, accounting, health records: the places where you want a human to tap "approve" before the agent goes ahead.

CIBA almost never stands alone. 95 of the 104 hosts also advertise Token Exchange and 77 also advertise ID-JAG. A provider that offers CIBA has usually built the whole delegated-agent stack.

## The grants people are inventing

Reading 317 authorization server documents end to end, the standard grants were not the most interesting part. The custom ones were, because they show providers solving agent problems before the standards get there:

- **Karbon** lists `urn:karbon:background_agent_on_behalf_of`, a grant named for exactly the thing CIBA and Token Exchange are being stretched to cover.
- **Seismic** lists `agent_delegation`, `impersonation` and `delegation`.
- **The Trade Desk** lists `delegated` and its own service-account grant.
- **WorkOS** has `urn:workos:agent-auth:grant-type:claim` live on three customer servers, including Polar, the grant that backs auth.md.

Elsewhere in the same documents, 116 servers advertise DPoP, which binds a token to a key so a leaked token is useless to anyone else, and 14 list the `jwt-dpop` grant. Proof-of-possession is quietly becoming part of the agent stack too.

## auth.md: 431 hosts, mostly small

[auth.md](https://apis.io/standards/auth-md/) is WorkOS's proposal for agents that show up with no human at all. The authorization server metadata carries an `agent_auth` block. An agent registers itself at `register_uri` and gets a credential straight away, often as an *anonymous* identity with read-only scopes. A human can later *claim* that agent at `claim_uri`, which unlocks more. The `skill` field points at an `auth.md` file written for the agent to read.

**431 hosts** serve that block. 357 publish a registration URI, 213 a claim URI, and 186 offer anonymous identities outright. 283 of them also serve the `/auth.md` file, 106 also advertise CIMD, and 58 also serve a commerce profile (UCP), where the pattern makes obvious sense: let an agent browse the catalog anonymously, and ask a person to claim it before it places an order.

The adopters are almost entirely developer tools and API-first startups: WorkOS itself, [Telnyx](https://apis.io/providers/telnyx/), [Wistia](https://apis.io/providers/wistia/), [Cal.com](https://apis.io/providers/cal-com/), [Firecrawl](https://apis.io/providers/firecrawl/), [Fly.io](https://apis.io/providers/fly-io/), Airbyte, Bright Data, BuiltWith, Hostinger, Perigon, Terminal49 and [Have I Been Pwned](https://apis.io/providers/have-i-been-pwned/). By our Kin Score, 123 of them sit in the exemplar or strong bands, which says the companies doing this are the ones that already take their API surface seriously. There are no enterprise systems of record on the list yet. auth.md is where the self-serve, agent-as-customer end of the market is experimenting, and it is moving faster there than anyone is standardizing.

## A note on device grants

One row I left off the scoreboard: the OAuth Device Authorization Grant, the "go to this URL and enter this code" flow built for TVs, is advertised by [619 providers](https://apis.io/device-authorization-grant/), Google's MCP servers and GitHub among them. It has become the fallback for agents running in a terminal or a headless box, and it is more widely offered than CIBA by six to one.

## What these numbers are not

Listing a grant means an authorization server says it supports it. It does not tell you which clients are allowed to use it, and for CIBA in particular, whether anyone has wired a real approval channel behind the endpoint. A third of Token Exchange and most of CIBA are platform tenants, where the capability may be on by default. I would rather say that than imply 102 companies made a decision about backchannel authentication.

What the long tail does show is where the open questions about agents are being answered in production: delegation, asynchronous consent, and identity without a human. Each provider listed here is linked from [apis.io/token-exchange/](https://apis.io/token-exchange/), [apis.io/ciba/](https://apis.io/ciba/) and the [standard pages](https://apis.io/standards/auth-md/), with the document we read. Next in the series is AAuth, the newest and smallest row of all.
