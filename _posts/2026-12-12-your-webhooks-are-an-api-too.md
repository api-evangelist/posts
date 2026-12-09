---
published: true
layout: post
title: 'Your Webhooks Are An API Too'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-webhooks-are-an-api-too.png
date: '2026-12-12 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Webhooks
  - AsyncAPI
---
A lot of the useful work an agent does is reactive. A payment succeeded, so send the receipt. A ticket was closed, so update the CRM. A file finished processing, so pick up the result.

To do that, the agent needs two things. It needs to know which events exist. And it needs to know what each payload looks like.

Most providers answer both questions on a docs page. A list of event names, and a block of sample JSON under each one. A developer reads that, writes a handler and moves on. An agent reads it and has to guess the types, because prose and a sample aren't a contract.

## Two standard ways to say it

There are two well-established ways to put your events in a contract. OpenAPI 3.1 has a top-level `webhooks` object, and OpenAPI 3.0 has `callbacks` on an operation. Or you can publish an AsyncAPI document. Either one turns your event surface into something typed.

The Typed Event Surface check on [APIs.io](https://apis.io) gives full credit for either. A link to a webhooks docs page now earns a quarter, since rubric 0.29.0, because a docs page gives an agent prose, not types. The rule is public in the [rubric](https://apis.io/rating/dimensions/event-surface-described/).

## Where the market is

Of the 43,745 providers the check applies to, 40,890 don't get full credit (scored 2026-11-21, rubric 0.28.1). 2,855 do, and 1,221 more get partial credit.

I'd bet a large share of the rest already send webhooks. The events are real and in production. They just aren't described anywhere a machine can read.

## What good looks like

[Twilio](https://apis.io/providers/twilio/), [Plaid](https://apis.io/providers/plaid/), [Stripe](https://apis.io/providers/stripe/), [Zendesk](https://apis.io/providers/zendesk/), [Slack](https://apis.io/providers/slack/) and [HubSpot](https://apis.io/providers/hubspot/) all show the event surface as verified on their APIs.io agent readiness pages, scored 2026-12-05. These are providers whose customers build on events every day: messages delivered, transactions updated, tickets changed, workspaces notified.

When the event surface is typed, an agent can subscribe to the right event and parse the payload on the first try. That is the whole point.

## A day or two, if you already send webhooks

The work is describing what you already deliver. Event names, payload schemas, the headers you sign them with. If you have sample payloads on a docs page, you have most of the raw material already.

The [Typed Event Surface fix kit](https://kits.apievangelist.com/kits/typed-event-surface/) gives you the exact scoring rule, a way to inventory the events you actually send, a step-by-step fix with starter files for both the OpenAPI and AsyncAPI routes, an OpenAPI Overlay that adds a `webhooks` object without touching a generated contract, a check script that tests the contract as you publish it, and notes for the common docs platforms.

A kit teaches the fix. Your score moves when you publish the change and the public pipeline reads it.

Your webhooks are an API too. Describe them like one. [Get the kit here](https://kits.apievangelist.com/kits/typed-event-surface/).
