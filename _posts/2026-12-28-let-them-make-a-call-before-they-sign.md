---
published: true
layout: post
title: 'Let Them Make A Call Before They Sign'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/let-them-make-a-call-before-they-sign.png
date: '2026-12-28 13:00:00 +0000'
author: Kin Lane
tags:
  - Sandbox
  - Developer Experience
  - Onboarding
  - Fix Kits
---
Reading about an API and calling it are two very different experiences. A developer deciding whether to use you wants to make one real call before they commit to a project, a contract or a credit card. If they can't, they are being asked to take your docs on faith. Most won't.

Agents are in the same spot, with less patience. An agent evaluating three APIs for a task will try to call each one. The one with a safe place to experiment gets tried. The one that needs a sales call first gets skipped. That isn't a preference. It is just what an agent can and can't do on its own.

## What the catalog sees

In the [APIs.io](https://apis.io) scoring run of November 21st, 93% of providers miss the check for a console or sandbox. 98% miss the check for a Postman collection. 97% miss the check for a published set of worked examples.

Some of those providers really have nothing. But some have a test mode, a sandbox account, or a GitHub repo of samples, and simply never declared any of it where the catalog reads. To the catalog and every agent that asks it, they look like an API you can only read about.

## What good looks like

Stripe is the clearest example I know. It has a full [test mode](https://docs.stripe.com/testing). Test keys carry their own prefix, test transactions settle instantly, and no real card is ever charged. There are documented test card numbers for success and for each kind of decline. A developer can build a full checkout flow, including the failure cases, before they talk to anyone. So can an agent.

Twilio does something similar with [test credentials](https://www.twilio.com/docs/iam/test-credentials): a test account SID and token, plus a range of magic phone numbers, that let you exercise voice, messaging and lookups without spending money or touching a real phone.

There are three pieces to this, and they build on each other:

- **A safe place to call.** A sandbox, test mode or console, where mistakes cost nothing.
- **A runnable collection.** A Postman collection, published by you, that someone can import and run with their own test key in a couple of minutes.
- **Worked examples.** A repo or page of real requests and responses for the common jobs, so people can copy something that works instead of starting from the reference.

## Why it matters

These checks are worth 9 points on the Kin Score. The real return is conversion. Every developer who makes a successful call in the first ten minutes is far more likely to keep going. Every agent that can try your API without a human is far more likely to pick it.

## The kit

The [Try It fix kit](https://kits.apievangelist.com/kits/try-it/) takes a day or two if you already have a test mode. It gives you the exact rules the scorer runs, including the pointer types it reads and how it grades a Postman collection by who authored it. It covers what a useful sandbox and example set look like, and how to declare each so the catalog counts it. It includes a check so you know it passes before you publish.

A kit doesn't move a score. Publishing does, when the public pipeline reads it. Then request a re-check from your provider page.

If people have to talk to you before they can try you, a lot of them never will. [Start with the kit](https://kits.apievangelist.com/kits/try-it/).
