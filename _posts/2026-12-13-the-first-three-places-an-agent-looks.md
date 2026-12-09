---
published: true
layout: post
title: 'The First Three Places An Agent Looks'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-first-three-places-an-agent-looks.png
date: '2026-12-13 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Well-Known
  - llms.txt
---
Before an agent has read a single page about your API, it tries a few doors.

It asks your domain for `/.well-known/api-catalog`. It asks for `/llms.txt`. It might check `/.well-known/security.txt` to find who to contact. These are conventional addresses, and agents check them because they are cheaper than crawling your marketing site.

If those doors are empty, the agent falls back to scraping. It reads your homepage, follows links, and tries to piece together where your API reference lives. Or it skips you and picks a provider whose files answered.

## Three small files

The fix is three static files on your own domain. An API catalog, defined in RFC 9727, that lists where each of your APIs lives: its OpenAPI, its docs, its status page and its MCP endpoint. A security.txt, from RFC 9116, that says who to contact about a vulnerability. And an llms.txt that tells a language model what to read first.

The Well-Known Catalog check on [APIs.io](https://apis.io) fetches these paths and reads the body. A real document counts. A 200 that returns your homepage HTML does not. The same files also count toward Kin Score checks for the well-known surface and for publishing llms.txt. The rule is public in the [rubric](https://apis.io/rating/dimensions/well-known-catalog/).

## Where the market is

Of the 43,745 providers the check applies to, 40,008 don't get credit (scored 2026-11-21, rubric 0.28.1). 3,737 do.

The most common near-miss is a site that answers every path with a 200 and the homepage. From a browser it looks fine. To an agent it looks like an API catalog that is actually a marketing page.

## What good looks like

[Yelp](https://apis.io/providers/yelp/), [Brevo](https://apis.io/providers/brevo/) and [HERE](https://apis.io/providers/here/) all show the Well-Known Catalog as met on their APIs.io agent readiness pages, scored 2026-12-05.

It is worth noting how rare this still is among big names. Plenty of very well-known providers with excellent APIs don't serve these files yet. That isn't a criticism. It is just a sign of how new these conventions are, and how easy an early win this is for anyone who takes a morning to do it.

## A morning

This is three static files, and a bit of care about content types so the scorer and an agent can tell them apart from your homepage.

The [Discovery Files fix kit](https://kits.apievangelist.com/kits/discovery-files/) gives you the exact rules for each file, a way to check what your domain answers today, including whether it answers everything with a 200, a step-by-step fix with starter files for all three, notes on the optional AI catalog, MCP server card and APIs.json alternatives, a check script that probes your domain the way the scorer does, and notes for the common hosting platforms. It fixes points on both the Kin Score and Agent Readiness.

A kit doesn't move your score. Serving the files does, once the public pipeline fetches them.

Put something behind the first doors an agent knocks on. [Get the kit here](https://kits.apievangelist.com/kits/discovery-files/).
