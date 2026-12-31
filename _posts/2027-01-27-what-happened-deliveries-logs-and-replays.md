---
published: true
layout: post
title: 'What Happened? Deliveries, Logs, and Replays'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-happened-deliveries-logs-and-replays.png
date: 2027-01-27 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Webhooks
  - Audit Logs
  - Observability
  - APIs.io
---

Something didn't arrive. A webhook never fired, or it fired and I dropped it, or a record changed and nobody knows who did it. The sixth of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/) is about the past, and 1,369 providers in the APIs.io catalog, 8.5%, will help you answer it.

| Endpoint | Providers | Share |
|---|---|---|
| Webhook deliveries, tests and replays | 992 | 6.2% |
| Audit log | 412 | 2.6% |
| Webhook event types | 137 | 0.9% |
| API request log | 28 | 0.2% |

## Webhooks are the grown-up here

Webhooks go wrong in ways that are hard to see, so providers have had to build the tools. Here is what those 992 providers offer:

- **692** can send a test event.
- **582** can show you deliveries or attempts.
- **388** can retry or replay one.

[Square](https://apis.io/providers/square/) lets you test a subscription. [PayPal](https://apis.io/providers/paypal/) lets you resend an event. [ElevenLabs](https://apis.io/providers/elevenlabs/) has both, a test event and redelivery of a specific delivery. [Buttondown](https://apis.io/providers/buttondown/), a newsletter service, lets you test a webhook and read back the attempts, which is a reminder that you don't have to be big to do this well.

Being able to replay changes what an outage costs. If my server was down for an hour, I can ask for what I missed. Without it, I'm writing a script to compare two systems.

## Tell me what you send

Only 137 providers have an endpoint that lists the event types you can subscribe to. [OpenAI](https://apis.io/providers/openai/) has one, and so does Square. WhatSync lists its events with sample payloads. That's the version I'd copy, because the first thing anybody does with a new webhook is try to find out what the body looks like.

## Audit logs are for security, but they help everyone

412 providers have an audit log in the API. [GitLab](https://apis.io/providers/gitlab/), OpenAI, [Cloudflare](https://apis.io/providers/cloudflare/) and [LaunchDarkly](https://apis.io/providers/launchdarkly/) all do. In a lot of products the audit log is an enterprise feature. I understand why, and I still think who changed this key is a question every customer should be able to ask.

It gets more important as agents start acting for people. When three agents and two humans share an account, the log is the only way to know which one did it.

## The log of my own calls

This is the rarest one that I think should be common. 28 providers let you list the API requests you've made. [Cisco Meraki](https://apis.io/providers/cisco-meraki/) does it for an organization, [Docusign](https://apis.io/providers/docusign/) has request logs as a diagnostic tool, [Lago](https://apis.io/providers/lago/) lists API logs, and Buttondown has `/api_requests`.

Every provider already has this data. Support teams look at it when you open a ticket. Giving customers the same view would close many of those tickets before they're opened.

## What good looks like

- Every webhook can be tested, its deliveries listed, and any delivery replayed.
- Event types are a list I can fetch, with a sample payload for each.
- `GET /audit-logs` covers keys, members and settings, and says whether it was a person or a key.
- `GET /request-logs` shows my recent calls with the status and a request ID I can give to support.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
