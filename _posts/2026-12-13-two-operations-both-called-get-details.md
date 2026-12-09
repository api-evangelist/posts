---
published: true
layout: post
title: 'Two Operations Both Called Get Details'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/two-operations-both-called-get-details.png
date: '2026-12-13 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - OpenAPI
  - MCP
---
An agent picks a tool the way you'd pick a book off a shelf with no covers. It reads the name and the short description, and it guesses.

Now imagine two books with the same title. "Get details." "Get details." One returns a customer and the other returns an invoice. The agent picks one. Half the time it is the wrong one.

That is a real problem in a lot of contracts. Summaries get copied from operation to operation. Generators produce "List" on every collection. And it isn't only agents. SDK generators and MCP tool builders hit the same wall with operation IDs. A missing or duplicate `operationId` turns into a clashing method name, or a tool called something like `get_v1_things_id_2`.

## Make each one say what it does

The fix is small and unglamorous. Every operation gets a summary that is different from every other operation in the same document, and every operation gets a unique `operationId`.

The Distinct Operations check on [APIs.io](https://apis.io) normalises your summaries, dropping small words like "a", "the" and "by", and counts how many are unique. 98% or more earns full credit. 90% to 97% earns half. So "Get a user by ID" and "Get user" collide, while "Get a user" and "Get a user's settings" don't. The rule is public in the [rubric](https://apis.io/rating/dimensions/operation-distinctiveness/). The same kit also covers the Kin Score check for unique operation IDs.

## Where the market is

This is one where most providers do well. Of the 12,133 providers it applies to, 9,770 get full credit (scored 2026-11-21, rubric 0.28.1). 2,363 don't, and 1,071 of those get partial credit.

So this isn't a market failure. It is a cleanup. The providers who miss it usually miss it by a handful of operations, often in large contracts where nobody has read every summary side by side.

## What good looks like

[Mastercard](https://apis.io/providers/mastercard/), [QuickBooks](https://apis.io/providers/quickbooks/), [YouTube](https://apis.io/providers/youtube/), [Slack](https://apis.io/providers/slack/), [Postman](https://apis.io/providers/postman/) and [Brevo](https://apis.io/providers/brevo/) all show Distinct Operations at full credit on their APIs.io agent readiness pages, scored 2026-12-05.

When an agent reads down the operations in any of those contracts, each one says what it does, and no two can be mistaken for each other.

## An afternoon

This kit is quick. Most of the time is spent finding the duplicates. The renaming itself is a few minutes each.

The [Distinct Operations fix kit](https://kits.apievangelist.com/kits/distinct-operations/) gives you both scoring rules in plain language, a way to find every colliding summary and every missing or duplicate operation ID in your contract, a step-by-step fix with starter files, an OpenAPI Overlay that renames the duplicates without touching your source, a check script that tests your contract the way the scorer does, and notes for the main docs platforms.

A kit teaches the fix. Your score moves when you publish the change and the public pipeline reads it.

Give every tool its own name. [Get the kit here](https://kits.apievangelist.com/kits/distinct-operations/).
