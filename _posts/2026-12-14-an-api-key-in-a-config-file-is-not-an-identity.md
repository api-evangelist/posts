---
published: true
layout: post
title: 'An API Key In A Config File Is Not An Identity'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-api-key-in-a-config-file-is-not-an-identity.png
date: '2026-12-14 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - OAuth
  - Authentication
---
Before an agent can call your API, it has to answer two questions. How do I get a credential? And how do I prove that credential is mine?

A static API key answers neither one. The agent can't fetch a key on its own. A person has to sign up, copy the string and paste it into a config file. And once the string is in the file, whoever holds it is the agent. There is nothing tying the key to the thing using it.

That is fine for a developer running a script. It gets uncomfortable when that script is an agent acting on someone's behalf, with access to their data, running while they sleep. The IETF draft on AI agent authentication, `draft-klrc-aiagent-auth-00`, calls static API keys an antipattern for agent identity for exactly this reason.

## How far can a machine get on its own?

The Machine-Readable Auth check on [APIs.io](https://apis.io) asks how far an agent can get through your authentication by reading machines instead of people. It is graded in steps. An API key or bearer token in the contract is the bottom step. An OAuth flow declared in the contract is higher. A served OAuth or OpenID discovery document with a real issuer is higher again. The top is a credential bound to a key the client holds: mutual TLS, DPoP or HTTP message signatures, declared in the contract. The rule is public in the [rubric](https://apis.io/rating/dimensions/auth-clarity/).

## Where the market is

This is the check where the market is furthest from the top. As of 2026-11-21, 6,943 providers are at served, 595 at negotiable and 9,971 at bearer. Only 22 reach bound. Of the 43,745 providers it applies to, 43,723 don't get full credit (rubric 0.28.1), and 17,509 get partial credit.

That isn't a failure. It is a picture of where we are. Bound credentials are new to most API teams, and the served discovery document is the step most of them can take this quarter.

## What good looks like

[Revolut](https://apis.io/providers/revolut/), [PagoPA](https://apis.io/providers/pagopa/) and [SmallStep](https://apis.io/providers/smallstep/) all show Machine-Readable Auth at bound on their APIs.io agent readiness pages, scored 2026-12-05. A neobank, Italy's public payments platform and a company that builds certificate infrastructure. All three declare a key-bound scheme in their contracts.

One step below, [Stripe](https://apis.io/providers/stripe/), [Cloudflare](https://apis.io/providers/cloudflare/), [Visa](https://apis.io/providers/visa/) and [HubSpot](https://apis.io/providers/hubspot/) are at served. An agent can find their authorization server by asking a machine.

## A day if you already run OAuth

If you already run an OAuth server, getting to served is a day. Getting to bound is a bigger decision, and the kit helps you decide whether it fits.

The [Machine-Readable Auth fix kit](https://kits.apievangelist.com/kits/machine-readable-auth/) gives you the exact grading ladder, a way to find out which step you are on today and which discovery document the scorer is reading, a step-by-step path to served and then to bound with starter files, an OpenAPI Overlay for declaring the schemes in your contract, a check script that grades you the way the scorer does, and notes for the common identity providers.

A kit doesn't move your score. Publishing the change does, once the public pipeline reads it.

Give agents a credential they can get, and prove. [Get the kit here](https://kits.apievangelist.com/kits/machine-readable-auth/).
