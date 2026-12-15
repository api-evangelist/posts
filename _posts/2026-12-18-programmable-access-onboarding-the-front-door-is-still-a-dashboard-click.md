---
published: true
layout: post
title: 'Programmable Access: Onboarding, The Front Door Is Still A Dashboard Click'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-onboarding-the-front-door-is-still-a-dashboard-click.png
date: 2026-12-18 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - Onboarding
  - Agents
  - OAuth
  - APIs.io
---

This is the second of eight posts walking through [Programmable Access](https://programmable-access.apievangelist.com/), my map of where automation stops and a person has to step in when an agent tries to use an API. After [discovery](https://programmable-access.apievangelist.com/discovery/) comes [onboarding](https://programmable-access.apievangelist.com/onboarding/): getting from no relationship to a working credential.

## An API for everything except the door

Across 36 providers I profiled this year, the same pattern repeated. The OAuth dance is scriptable. The token endpoint is scriptable. Creating the app that those credentials hang from is a dashboard click. Stripe, Shopify, Notion, Discord, PayPal and Cloudflare all stop there. Twilio, GitHub with app manifests, Slack with its manifest API, and Stytch come closest to an onboarding flow an automation can run end to end.

The most common blocker I find is the console-only credential, and right behind it the bootstrap credential: the first key a person has to mint, after which everything else is scriptable. A provider can be fully automatable after that first click and still need a human for it.

## The standards are already here

Dynamic Client Registration (RFC 7591, with RFC 7592 for update and delete) has been around since 2015. The Client ID Metadata Document lets a client skip registration entirely by publishing its metadata at a URL, and MCP authorization adopted it. Open banking enrolls third parties with software statements. GitHub and Slack turn a manifest file into a registered app. What's missing is providers exposing these at the front door, plus a machine-readable description of the onboarding itself.

## Questions to ask any provider

- Can a new consumer get a working credential without a person clicking anything?
- If not, how many clicks, and is there a bootstrap credential that makes everything after it scriptable?
- Is there a sandbox an agent can be given first? 71 APIs on APIs.io let you try a call without committing.
- Are plan, terms and approval steps described in a machine-readable way?

## Explore the map

The [onboarding page](https://programmable-access.apievangelist.com/onboarding/) has 22 terms, from self-serve and approval-gated access to software statements, provisioning on signup and agent identity verification, plus the providers, skills and standards behind each, and my stories on Twilio, GitHub, Slack, Stytch, Stripe, Zoom, Square and more. The whole map, including the [landscape](https://programmable-access.apievangelist.com/landscape/) and [vocabulary](https://programmable-access.apievangelist.com/vocabulary/), is at [programmable-access.apievangelist.com](https://programmable-access.apievangelist.com/).

If your API lets a consumer onboard without a person, tell me and it goes on the map. Next up is authentication.
