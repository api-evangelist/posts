---
published: true
layout: post
title: 'An Agent Reads Your API Design Literally'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-agent-reads-your-api-design-literally.png
date: '2026-12-29 13:00:00 +0000'
author: Kin Lane
tags:
  - API Design
  - OpenAPI
  - Agent Readiness
  - Fix Kits
---
A human developer forgives a lot. If one endpoint uses `customer_id` and the next uses `customerId`, they notice, shrug and move on. If three operations have the summary "List items", they open each one to see which is which. If errors come back in four different shapes, they write four different handlers and complain about it on a forum.

An agent doesn't shrug. It reads your contract literally. Two casings look like two different things. Three identical summaries look like one operation it can pick at random. Four error shapes mean it can't reliably tell a bad request from a temporary failure, so it either gives up or retries something it shouldn't. Inconsistent design used to be a tax on developers. With agents it becomes a source of wrong answers.

## What the catalog sees

We looked at 2,049 OpenAPI documents that providers publish themselves, one per provider, verified by fetching them, in a measurement on November 26th. Of those with list operations, 80% don't paginate nine in ten of their lists. 80% carry examples on fewer than half their operations. 31% fall under the bar for distinct operation summaries. Of those with error responses, 28% share no error schema at all. And 96% don't use Problem Details, the standard shape for HTTP API errors.

These are contracts written by the providers themselves. That is not a criticism of any one team. It is what API design looks like across the market when nobody is checking.

## What good looks like

Good design is mostly consistency, and consistency is something a machine can check. One casing for paths, properties and parameters. A unique operationId on every operation. Summaries that are actually different from each other. A success response and a real error response on every operation. One error schema, referenced everywhere. One pagination style, used on every list. Real examples on at least half your operations. Security schemes declared and applied, and never an API key in a query string.

I wrote all of this down in [The API Design Guide](https://papers.apievangelist.com/papers/api-design-guide/), a paper with thirty-one rules distilled from years of reviewing API contracts. The rules are not exotic. Most good API teams would agree with every one of them. The hard part is applying them across hundreds of operations written by different people over several years.

## Why it matters

This kit is different from the others. It isn't one check. It runs the rules from the paper that a machine can read against your OpenAPI, and maps each rule to the score it moves. Together they are worth 23 points, and they move four Agent Readiness checks and fourteen Kin Score checks.

## The kit

The [API Design fix kit](https://kits.apievangelist.com/kits/api-design/) turns the guide into something you can run. It gives you each rule, what it checks, and which score it moves. It includes a check you run against your own contract, so you see exactly which rules fail and where. And it shows you how to fix what you can with an OpenAPI Overlay, so the improvements survive the next time your contract is generated. Plan on a day to run, read and fix with an overlay, and a couple more if you adopt the rules in your own pipeline.

A kit doesn't move a score. Publishing the improved contract does, once the public pipeline reads it. Then request a re-check from your provider page.

If you want the reasoning behind each rule, read [the paper](https://papers.apievangelist.com/papers/api-design-guide/). If you want to know where your contract stands against it, [start with the kit](https://kits.apievangelist.com/kits/api-design/).
