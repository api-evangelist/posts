---
published: true
layout: post
title: 'Write Your API Style Guide Down as Code'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/write-your-api-style-guide-down-as-code.png
date: '2026-12-21 13:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - API Governance
  - Spectral
  - Fix Kits
---
Every team that designs APIs has rules. Plural resource names. One error shape. Cursor pagination. Every operation secured. Sometimes they live in a style guide. More often they live in the head of the one reviewer who catches everything in pull requests.

That works until it doesn't. The reviewer goes on holiday. A new team ships an API without asking. And nobody outside the company, not a partner, not a code generator, not an agent, has any idea what to expect from the next API you ship.

## A style guide that runs

A Spectral ruleset is your style guide written as code. A linter runs it against every contract, in your CI, on every change. It tells your own teams what good means, and it tells anyone who consumes your APIs what you hold yourself to.

The Contract Governance checks in the APIs.io Kin Score look for exactly this. Do you publish a ruleset with at least one rule of your own? Is it substantial, twenty or more rules once you count what it extends? Does it use a real spread of severities, so some things are errors, some are warnings and some are just information? Together they're worth 18 check points.

## Where the market is

This is the emptiest corner of the rubric. Of the providers these checks apply to, effectively 100% miss all three. Teams have the rules. They just don't publish them.

## What good looks like

[Xero](https://apis.io/providers/xero/) is the example I like best. It keeps a `.spectral.yaml` ruleset in its public Xero-OpenAPI repository, beside the contract it governs. Our pipeline harvests it from there, so on APIs.io it's credited as Xero's own work, and it passes all three checks. [Stoplight](https://apis.io/providers/stoplight/), who built Spectral, publishes rulesets in its own public repos too, and [WSO2](https://apis.io/providers/wso2/) publishes an agent readiness ruleset as part of its agent skills.

Each of them did the same simple thing. They put the rules where anyone can read them.

## What the kit gives you

The [API Ruleset fix kit](https://kits.apievangelist.com/kits/api-ruleset/) covers all three checks. It explains exactly how rules and severities are counted, which ruleset is treated as your primary one, and why one you publish is worth more than one we generate for you. It helps you turn the rules your team already applies into a ruleset, gives you a starter file, shows you how to publish it so it's credited as yours, and includes a check script that reads it the way the scorer does.

It's about a day to write, and then it runs in your CI for good. Buying the kit doesn't move your score. Publishing the ruleset does, when the public pipeline reads it.

Your reviewers already know the rules. Write them down where everyone can see them. [Get the kit](https://kits.apievangelist.com/kits/api-ruleset/).
