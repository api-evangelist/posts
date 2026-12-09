---
published: true
layout: post
title: 'Four Pages That Say Your API Is Run With Care'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/four-pages-that-say-your-api-is-run-with-care.png
date: '2026-12-22 21:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - Operational Transparency
  - API Lifecycle
  - Fix Kits
---
When someone depends on your API, there are four questions they will ask sooner or later. None of them can be answered by your contract.

Is it down right now? What changed? How much warning will I get before something goes away? And where is this heading?

If those answers live only in a support inbox, every one of your integrators has to ask. Every one of them gets a slightly different answer. And an agent that hits an error at 3am has no way to tell whether the problem is its own request or your platform.

## Four pages

The answers are four pages most providers could publish in a day or two. A status page. A change log. A deprecation policy. A roadmap. None of them needs to be machine-readable to count. They just need to exist, be live, and be declared on your profile where they can be found.

The Operational Transparency checks in the APIs.io Kin Score look for each one, plus two newer checks for your deprecation policy and service levels as data. The four pages alone are worth 17 of the 21 points. The scorer reads the pointers on your profile, then fetches each page and makes sure it's really there, not a soft 404 or a catch-all route that returns your homepage for every URL.

## Where the market is

Of the providers these checks apply to, 88% miss a status page, 84% miss a change log, 96% miss a deprecation policy, and 99% miss a public roadmap.

I don't read that as providers not caring. Most of these teams have a status page somewhere and keep release notes somewhere. They just haven't declared them where people and agents look.

## What good looks like

[Harness](https://apis.io/providers/harness/) earns all four on APIs.io. Status page, change log, deprecation policy and public roadmap, each declared and credited in full. [Microsoft Entra ID](https://apis.io/providers/azure-ad/) is in the same small group. An integrator looking at either of them can find out what's happening now, what changed, what's going away and what's coming, without asking anyone.

## What the kit gives you

The [Operational Transparency fix kit](https://kits.apievangelist.com/kits/operational-transparency/) covers all of these checks. It explains exactly which pointer types are read, how liveness is graded, and what gets caught as a soft 404. It helps you take stock of the pages you already have, gives you templates for the ones you don't, shows you how to publish your deprecation policy as data, and includes a check script that probes your pages the way the scorer does.

It's a day or two, mostly writing. Buying the kit doesn't move your score. Publishing and declaring the pages does, when the public pipeline reads them.

Show people your API is run with care. [Start here](https://kits.apievangelist.com/kits/operational-transparency/).
