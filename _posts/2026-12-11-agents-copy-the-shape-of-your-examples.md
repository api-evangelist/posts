---
published: true
layout: post
title: 'Agents Copy The Shape Of Your Examples'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agents-copy-the-shape-of-your-examples.png
date: '2026-12-11 21:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Examples
  - OpenAPI
---
A schema tells an agent that a field is a string. An example tells it the string looks like `2026-11-19T09:30:00Z`, or like `cus_9s6XKzkNRiz8i3`.

That difference matters more than it sounds. Agents learn by copying. Give one an example and it will build a request in that shape. Give it only a type and it will invent a value that is technically a string and practically wrong. A date in the wrong format. An ID with the wrong prefix. A nested object flattened.

Then the call fails, and the agent is back to guessing.

## The cheapest teacher you have

An example on an operation is the cheapest way for an agent to learn a payload before it ever makes a call. No round trip. No error. No retry. It reads the contract, sees what a real request and response look like, and copies them.

The Request/Response Examples check on [APIs.io](https://apis.io) measures how many of your operations carry an `example` or `examples` key, averaged across your OpenAPI documents. Full credit starts at half. Some examples earn partial credit, and a linked code samples page earns a little. Since rubric 0.29.0 an example has to be a real key; the phrase "for example" in a description doesn't count. The rule is in the [rubric](https://apis.io/rating/dimensions/openapi-examples/).

## Where the market is

Of the 43,745 providers the check applies to, 40,827 don't get full credit (scored 2026-11-21, rubric 0.28.1). 2,918 do, and 4,152 more get partial credit.

The partial group is the interesting one. Those providers clearly see the value. They put examples on some operations, usually the popular ones, and stopped. The long tail of operations is where agents get lost.

## What good looks like

[Atlassian](https://apis.io/providers/atlassian/) is worth a look. Its contracts are big and its examples are spread across them, and on APIs.io, scored 2026-12-05, it shows examples as verified. So do [Zendesk](https://apis.io/providers/zendesk/), [Plaid](https://apis.io/providers/plaid/), [Mastercard](https://apis.io/providers/mastercard/), [Slack](https://apis.io/providers/slack/), [HubSpot](https://apis.io/providers/hubspot/) and [Cloudflare](https://apis.io/providers/cloudflare/).

What they have in common is that the examples live in the contract, not only in the docs pages generated from it. That is what an agent reads.

## What the kit gives you

This one takes anywhere from a few hours to a few days, depending on how many operations you have. Most of the work is collecting real payloads you already have, from tests, docs or logs, and putting them where the contract can carry them.

The [Request/Response Examples fix kit](https://kits.apievangelist.com/kits/request-response-examples/) gives you the exact scoring rule, a way to measure your current coverage per document, a step-by-step fix with starter files, an OpenAPI Overlay so the examples can sit beside a generated contract instead of inside it, a check script that measures coverage the way the scorer does, and notes for the main docs platforms.

A kit doesn't change your score. Publishing the change does, once the public pipeline reads it.

Show agents the shape before they guess it. [Get the kit here](https://kits.apievangelist.com/kits/request-response-examples/).
