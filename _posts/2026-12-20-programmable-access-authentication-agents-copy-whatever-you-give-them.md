---
published: true
layout: post
title: 'Programmable Access: Authentication, Agents Copy Whatever You Give Them'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-authentication-agents-copy-whatever-you-give-them.png
date: 2026-12-20 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - Authentication
  - Agent Identity
  - Security
  - APIs.io
---

The third stop on [Programmable Access](https://programmable-access.apievangelist.com/), my map of the eight areas between an agent and a working API call, is [authentication](https://programmable-access.apievangelist.com/authentication/): proving who is calling, whether that is a person, an app, a workload or an agent, with credentials that can't simply be copied and replayed.

## Designed for someone else

Authentication was built for a person at a browser or a server holding a stored secret. Agents are neither. Most APIs still authenticate with a static API key, and an agent copies a static key into prompts, logs and config. The de facto header for it, `x-api-key`, shows up in seven spellings across 798 providers on APIs.io and has never been registered with IANA. Agents turn that old weakness into a breach at machine speed.

## Where it is heading

The map tracks three shifts:

- **From shared secrets to keys the caller holds.** `private_key_jwt`, mTLS, DPoP and HTTP Message Signatures prove possession instead of sending a secret, so a stolen copy is useless.
- **From the app's identity to the agent's.** Agents get their own identity, separate from the user and the client app, through WIMSE, AAuth and workload identity like SPIFFE.
- **From unknown bots to known agents.** Non-human identities are inventoried and governed, now a whole vendor category, and automated traffic signs its requests with Web Bot Auth.

## Say it in the contract

The simplest step is still the most skipped: say plainly, in your OpenAPI, how to authenticate. A discoverable security scheme is measured on the Kin Score because without it an agent has to guess. Pair it with a `WWW-Authenticate` challenge and protected resource metadata, and an agent knows how to authenticate before its first call.

## Explore the map

The [authentication page](https://programmable-access.apievangelist.com/authentication/) has 14 terms and a long list of providers working this problem, from Aembit, Astrix Security, Oasis Security and Token Security on non-human identity to Okta, Descope, WorkOS and Keycloak, plus MCP servers, skills and the standards behind them. Start at [programmable-access.apievangelist.com](https://programmable-access.apievangelist.com/) for the whole map, the [landscape](https://programmable-access.apievangelist.com/landscape/) and the [vocabulary](https://programmable-access.apievangelist.com/vocabulary/).

Know something that belongs on it? Tell me. Next up is authorization, which for agents is the harder problem.
