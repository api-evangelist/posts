---
published: true
layout: post
title: 'What An Agent Does After A 401'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-an-agent-does-after-a-401.png
date: '2026-12-14 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - OAuth
  - RFC 9728
---
An agent calls your API and gets a 401 back. Now what?

A developer would open your docs, find the authentication page, work out which authorization server issues tokens, and come back. An agent can try to do the same thing, but it is slow and it gets it wrong a lot. Docs describe auth for people, in prose, across several pages.

There is a much shorter path. It is one small file.

## One file that answers the question

RFC 9728, OAuth 2.0 Protected Resource Metadata, lets your API describe itself. You serve a JSON document at `/.well-known/oauth-protected-resource` that says what the resource is and which authorization servers issue tokens for it. Your 401 responses point at that document. An agent that gets a 401 follows the pointer, finds the issuer and goes to get a token.

It is also the piece the MCP authorization spec leans on. An MCP client meeting a server for the first time reads this file to find out where to authenticate.

The Protected Resource Metadata check on [APIs.io](https://apis.io) gives full credit when that file is served, returns JSON, names a `resource` on your own domain and lists at least one authorization server. Naming the resource without the servers earns half. The rule is public in the [rubric](https://apis.io/rating/dimensions/protected-resource-metadata/).

## Where the market is

Of the 43,745 providers the check applies to, 38,205 don't get full credit (scored 2026-11-21, rubric 0.28.1). 5,540 do, and 140 more get partial credit.

One gotcha worth knowing. Some docs platforms and trust centers serve their own vendor's metadata on paths under your subdomain. That document describes the vendor, not you, so it earns nothing.

## What good looks like

[Stripe](https://apis.io/providers/stripe/), [HubSpot](https://apis.io/providers/hubspot/), [Cloudflare](https://apis.io/providers/cloudflare/), [Postman](https://apis.io/providers/postman/), [Visa](https://apis.io/providers/visa/) and [Brevo](https://apis.io/providers/brevo/) all show Protected Resource Metadata as verified on their APIs.io agent readiness pages, scored 2026-12-05.

What that buys them is simple. An agent that hits a 401 on any of those APIs can find its way to a token without reading a page.

## An hour, if you run an authorization server

If you already run OAuth, this is a small JSON file and a header on your 401s. The care goes into naming the right authorization server, because that choice now also decides which discovery document counts for two related checks.

The [Protected Resource Metadata fix kit](https://kits.apievangelist.com/kits/protected-resource-metadata/) gives you the exact scoring rule, a way to see what your domains serve today, including the vendor-document trap, a step-by-step fix with a starter file, notes on path-inserted metadata for MCP servers, a check script that probes your domain the way the scorer does, and notes for the common hosting platforms.

A kit doesn't move your score. Serving the file does, once the public pipeline fetches it.

Tell the agent where to go after a 401. [Get the kit here](https://kits.apievangelist.com/kits/protected-resource-metadata/).
