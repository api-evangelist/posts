---
published: true
layout: post
title: 'Create or Update, in One Safe Call'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/create-or-update-in-one-safe-call.png
date: '2026-12-20 21:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - API Design
  - Upsert
  - Fix Kits
---
Agents retry, and agents sync. Both of those habits are hard on an API that only offers separate create and update operations.

Here's how it goes wrong. An agent needs a contact record to match what's in a spreadsheet. It has to look the record up, then create it if it's missing or update it if it isn't. The first time the agent skips the lookup, or two agents run the same sync at the same moment, your customer ends up with two Janes. Nobody notices for a week. Then somebody has to merge them by hand.

## What an upsert gives the caller

An upsert lets the caller say "make this record look like this, keyed on an ID I already hold", in one call. The race goes away because there's no gap between the lookup and the write. And if the response says whether it created or updated, the caller can reconcile without reading the record back.

The Upsert facet in the APIs.io Kin Score reads your OpenAPI for four things. Is there a write operation named as create-or-update? Can the caller declare the key to match on, like an external ID? Does the response say which branch ran? Is duplicate handling stated at all? Together they are worth 36 check points.

## Where the market is

These are four of the least-met checks in the rubric. Of the providers each one applies to, 96% miss the named create-or-update operation, 97% miss the caller-declared key, 97% don't state duplicate handling at all, and 98% miss a response that says which branch ran.

Most of those providers aren't missing the behaviour. Plenty of APIs already match on an external ID. They just don't say so in the contract, so an agent can't rely on it.

## What good looks like

[HubSpot](https://apis.io/providers/hubspot/) earns all four checks on APIs.io. Its contracts name upsert operations, let the caller say which property to match on, state what happens when the record already exists, and return a field that says whether a record was new. An agent syncing contacts into HubSpot can do it in one call per record and know exactly what happened. [Salesforce](https://apis.io/providers/salesforce/) earns the hardest of the four as well, the response that says which branch ran.

## What the kit gives you

The [Upsert fix kit](https://kits.apievangelist.com/kits/upsert/) covers all four checks. It explains exactly which names, paths and fields the scanner recognises, and what doesn't count, like a 200 versus 201 split. It shows you how to find out what your API already does before you change anything, walks you through the contract change and the response field, gives you an OpenAPI Overlay so you can apply it without editing a generated contract, and includes a check script that scans your contract the way the scorer does.

It's a day or two: a contract change plus one response field. Buying the kit doesn't move your score. Publishing the change does, when the public pipeline reads it.

Give agents one safe way to make a record right. [Here's the kit](https://kits.apievangelist.com/kits/upsert/).
