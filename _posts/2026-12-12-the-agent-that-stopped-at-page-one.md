---
published: true
layout: post
title: 'The Agent That Stopped At Page One'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-agent-that-stopped-at-page-one.png
date: '2026-12-12 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Pagination
  - OpenAPI
---
Here is a failure that never throws an error.

An agent calls a list endpoint. It gets back fifty records. It does its work on those fifty records, reports back, and calls the job done. There were four thousand.

Nothing broke. No status code was wrong. The agent simply didn't know there was a second page, because nothing in the contract told it how your list endpoints page. It is the quietest kind of bad data, and it shows up later as a report that doesn't add up.

The opposite failure happens too. The agent assumes it has to get everything in one call, asks for a huge page, and gets throttled or times out.

## Say how your lists page

Almost every list endpoint already pages. There is a `limit` and a `cursor`, or a `page` and `per_page`, or a `next` link in the body. The agent just needs the contract to say which one.

The Pagination check on [APIs.io](https://apis.io) looks at every collection GET in your published OpenAPI and asks whether it declares a way to page: a pager parameter, a paging header like `Link`, or a body field like `next_cursor` or `has_more`. Full credit is 90% of your collection GETs or more, and partial is half. If you have no list endpoints, it doesn't count against you. The rule is public in the [rubric](https://apis.io/rating/dimensions/pagination-ratio/).

## Where the market is

This check only applies when a contract has collection GETs, so the denominator is smaller. Of the 6,393 providers it applies to, 5,062 don't get full credit (scored 2026-11-21, rubric 0.28.1). 1,331 do, and 1,584 more get partial credit.

Partial usually means the main list endpoints are described and the newer ones aren't. Someone added a list endpoint last quarter and forgot the pager parameters in the contract, even though the code supports them.

## What good looks like

[Stripe](https://apis.io/providers/stripe/) is the example most developers already know, with its cursor-style paging on lists. On APIs.io, scored 2026-12-05, it shows Pagination as paginated, the full grade. So do [Twilio](https://apis.io/providers/twilio/), [Anthropic](https://apis.io/providers/anthropic/) and [Oracle](https://apis.io/providers/oracle/).

Those are very different APIs. A payments ledger, a messaging log, a model API and an enterprise suite. What they share is that every list in the contract says how to get the next page.

## Usually contract-only

This is mostly a description job. Your endpoints page already. The contract needs to say so, consistently, and the cleanest way is a shared parameter or a shared page shape that every list points at.

The [Pagination fix kit](https://kits.apievangelist.com/kits/pagination/) gives you the exact scoring rule, a way to list every collection GET and see which ones the scorer can't find a pager on, a step-by-step fix with starter files, an OpenAPI Overlay that adds the paging declarations across your contract, a check script that grades it the way the scorer does, and notes for the main docs platforms.

A kit doesn't move a score. Publishing the change does, once the public pipeline reads it.

Make sure the agent knows there is a page two. [Get the kit here](https://kits.apievangelist.com/kits/pagination/).
