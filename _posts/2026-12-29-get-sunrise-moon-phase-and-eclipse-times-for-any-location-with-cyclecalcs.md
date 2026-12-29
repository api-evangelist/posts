---
published: true
layout: post
title: 'Get Sunrise, Moon Phase And Eclipse Times For Any Location With CycleCalcs'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/get-sunrise-moon-phase-and-eclipse-times-for-any-location-with-cyclecalcs.png
date: 2026-12-29 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - CycleCalcs
  - Data & Reference Information Services
  - Astronomy
  - Calendar
---

Plenty of businesses need to know what the sky is doing. A wedding photographer wants golden hour. A tour operator wants a dark, moonless night for stargazing. A fishing or outdoor app wants sunrise, sunset and the moon phase for wherever the user is standing. A calendar product wants eclipse dates. [CycleCalcs](https://apis.io/providers/cyclecalcs/) answers these questions through an API, which lets your website, your app or an AI assistant ask for the answer and get it back instantly, for any place and date.

## What CycleCalcs does

CycleCalcs publishes a read-only positional astronomy engine as both a REST API and a hosted MCP server, which is a way for AI assistants to call it directly. It covers sun and moon rise and set and twilight, moon phases, planet positions and visibility, eclipses with local timings for a specific observer, seasons, sky quality and dark-sky windows, place lookup, and a one-call snapshot of the whole sky. It gives you the named answer and the numbers behind it rather than raw tables, and it is pure astronomy, with no astrology. More on the [CycleCalcs website](https://www.cyclecalcs.com/).

## What you can get done

### [Data & Reference Information Services](https://apis.io/capabilities/data-reference-information-services/)

This is reference data: reliable, published facts that your own software looks up instead of calculating. For a business, it means you can show customers accurate sky timings without hiring an astronomer or maintaining your own tables.

- `GET /v2/planet-events` returns the apparition cycle of Mercury and Venus as events, such as conjunctions and greatest elongations, when they are best seen in the evening or morning sky.

Beyond that one mapped operation, the profile lists separate APIs for [eclipses](https://apis.io/apis/cyclecalcs/cyclecalcs-eclipses-api/), [dark observing windows](https://apis.io/apis/cyclecalcs/cyclecalcs-dark-window-api/), conjunctions, apsides, the equation of time and Jupiter's moons, each its own small, focused lookup.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish a bigger job. These are written in a format called Arazzo, so software can follow them step by step.

- [Is the next eclipse visible from here](https://apis.io/arazzos/cyclecalcs/cyclecalcs-eclipse-visibility/) resolves where you are, then gets a clear yes or no with local contact times.
- [Build a sun and moon calendar for a location](https://apis.io/arazzos/cyclecalcs/cyclecalcs-sun-moon-calendar/) produces a month of solar days, daily moon state and moon quarters in three calls.
- [Tonight's sky for a place](https://apis.io/arazzos/cyclecalcs/cyclecalcs-tonights-sky/) looks up a place name, takes a snapshot of the whole sky, then finds the dark, moonless observing window for the next week.

That second one is a good example of why the design matters: a month of calendar in a few requests rather than one per day.

## Ask for it in plain language

We publish conversational overlays for CycleCalcs that map everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "When does Venus reach its greatest eastern elongation this year?"
- "What Mercury conjunctions and transits are visible from London?"

You can see one in the [CycleCalcs Conjunctions API phrasing overlay](https://apis.io/overlays/cyclecalcs/cyclecalcs-conjunctions-api-phrasing-overlay/).

## Getting started

CycleCalcs is a hosted service with open access: CycleCalcs says the free tier needs no key, no signup and no card, and paid volume tiers are sold through RapidAPI. Their [pricing](https://apis.io/providers/cyclecalcs/#pricing) lists a BASIC plan at $0. Start with the [API reference](https://www.cyclecalcs.com/api/reference.html), the [MCP server guide](https://www.cyclecalcs.com/api/mcp.html) if you want an AI assistant to use it, and the [keys page](https://www.cyclecalcs.com/api/keys.html) when you need more volume. On APIs.io, browse the [CycleCalcs profile](https://apis.io/providers/cyclecalcs/), the [MCP Server](https://apis.io/apis/cyclecalcs/cyclecalcs-mcp-server/), the [Eclipses API](https://apis.io/apis/cyclecalcs/cyclecalcs-eclipses-api/) and the [Dark Window API](https://apis.io/apis/cyclecalcs/cyclecalcs-dark-window-api/).

Since it needs no key, the fastest next step is to open the reference and try tonight's sky for your own town.
