---
published: true
layout: post
title: 'Your Contract Should Say It Is Yours'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-contract-should-say-its-yours.png
date: '2026-12-31 13:00:00 +0000'
author: Kin Lane
tags:
  - OpenAPI
  - Provenance
  - API Rating
  - Fix Kits
---
When an agent reads an API contract, it should be able to ask a simple question. Who wrote this? Did the provider publish it, and stand behind it? Or did someone outside the company reconstruct it from the docs?

Those are very different things. A contract a provider publishes is a promise. A contract someone else wrote from the outside is a best guess. I know, because for a lot of the providers on [APIs.io](https://apis.io), the outside party is me. API Evangelist has written thousands of OpenAPI documents from public docs so that APIs can be found and compared at all. We try hard to get them right. They are still our reading of your API, not your word.

The Kin Score treats that difference honestly. Every point the scorer awards on an OpenAPI, from presence and version through summaries, responses, errors, examples and security, is multiplied by a provenance credit. A contract marked as yours gets full credit. One with no marker either way gets 90%. One we derived from your docs gets 25%.

## What the catalog sees

Of the 17,293 providers with a contract in the catalog, in the scoring run of December 5th, 15,906, or 92%, get only partial credit for it because of where it came from. 1,387 get full credit.

In the provenance index behind that score, 10,494 providers carry no marker at all, and sit at 90%. 2,984 have contracts graded as derived, at 25%. Another 291 are mixed, and 53 are scaffolds, which get nothing.

This check is worth up to 103 points, because it multiplies everything else in the contract part of the score.

## What good looks like

Stripe publishes its own OpenAPI in a public [GitHub repository](https://github.com/stripe/openapi). Twilio does the same in [twilio-oai](https://github.com/twilio/twilio-oai). Each is at a stable URL, maintained by the company, and updated as the API changes. Anyone, or any agent, can fetch the contract straight from the source.

That is really all this takes. Publish your OpenAPI at a stable URL you control. Mark it as yours. Point the catalog at it.

## Why it matters

The effort and the reward here are out of balance, in your favour. If you already publish an OpenAPI file, it can take an hour. If you have to start from nothing, it is more like a day.

It also helps you well beyond our score. A contract you publish is one you control. When an agent asks how your API works, you want it reading your answer, not ours.

## The kit

The [Publish Your Own Spec fix kit](https://kits.apievangelist.com/kits/publish-your-own-spec/) gives you the exact provenance rules the scorer runs, including how each tier is decided and what counts as a first-party marker. It shows you how to find out where your contract currently stands, how to publish and mark it, and how to point the catalog at it. It includes a check so you know it will be read as yours before you publish.

A kit doesn't move a score. Publishing and marking your contract does, when the public pipeline reads it. Then request a re-check from your provider page.

If we wrote your contract, I'd much rather you did. [Start with the kit](https://kits.apievangelist.com/kits/publish-your-own-spec/).
