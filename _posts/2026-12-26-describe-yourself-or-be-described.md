---
published: true
layout: post
title: 'Describe Yourself, Or Be Described'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/describe-yourself-or-be-described.png
date: '2026-12-26 13:00:00 +0000'
author: Kin Lane
tags:
  - APIs.json
  - Discovery
  - Agent Readiness
  - Fix Kits
---
Every provider in the [APIs.io](https://apis.io) catalog has an APIs.json index behind it. It lists your APIs, where their docs live, where their contracts live, and the base URL each one answers on. That index is what APIs.io renders as your provider page. It is what the scorer reads. It is what an agent gets back when it asks the catalog about you.

For most providers, we wrote that index. From the outside. By reading your website, your docs and your GitHub, and making our best guess.

We try hard to get it right. But a guess from the outside is still a guess. We can miss an API you launched last month. We can list a base URL you retired. We can't know which of your three docs sites is the one you want people to use. The only party who knows all of that for sure is you.

## What the catalog sees

In the November 21st scoring run, 96% of providers fall short on self-hosting an APIs.json index. 92% don't index three or more APIs of their own. 65% are missing a base URL on at least one API, and 47% are missing a human-readable docs URL on at least one.

Those last two matter more than they look. An agent that finds your API in the catalog needs two things to act on it: where to read about it and where to call it. If either is missing, the agent is back to searching the web and guessing, which is the problem a catalog is supposed to solve.

## What good looks like

The idea is very simple. You publish one file, `apis.json`, at a known place on your own domain. It lists every public API you offer. Each entry has a name, a short description, a link to its human docs, its base URL, and a pointer to its machine-readable contract if you have one. Then you point us at it.

When you do that, the catalog uses your file as the source for your entry. You stop being described and start describing yourself. When you add an API, you add it to the file, and the catalog picks it up on the next run. No ticket. No email to me.

It also helps beyond APIs.io. A file at a predictable path on your domain is something any crawler or agent can find, whether or not it has ever heard of our catalog.

## Why this one is worth the time

These checks are worth 34 points on the Kin Score, and for most providers the effort is a morning. You already have the list of your APIs somewhere, even if it is in someone's head. Writing it down in one file is a small job with a large effect on how you show up, everywhere.

## The kit

The [APIs.json Index fix kit](https://kits.apievangelist.com/kits/apis-json-index/) writes that file with you. It gives you the exact rules the scorer and our probe use, including the paths we fetch and what has to parse. It walks you through writing an entry for each API, with the fields the scorer looks for. It includes a check so you know it passes before you publish.

A kit doesn't move your score. Publishing the file does, when the public pipeline reads it. Then request a re-check from your provider page.

If the catalog has you slightly wrong, the fix is to tell it what is right, in a file you own. [Start with the kit](https://kits.apievangelist.com/kits/apis-json-index/).
