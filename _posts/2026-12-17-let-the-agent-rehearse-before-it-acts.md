---
published: true
layout: post
title: 'Let The Agent Rehearse Before It Acts'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/let-the-agent-rehearse-before-it-acts.png
date: '2026-12-17 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Agent Safety
  - OpenAPI
---
Most of the safety rails we build for agents work after the fact. Idempotency stops a retry from doubling an action. Reversibility lets an action be taken back. Both are good. Both assume the action already happened.

A dry run is the only rail that prevents the mistake.

The agent sends the real request with a flag on it. The API validates everything, works out what would happen, and returns the result without committing anything. The order total. The fee. The validation error. The list of records that would change. Now the agent can show that to a person and ask, "Is this what you meant?"

That one step turns an agent from something you have to trust into something you can supervise.

## A switch on the production request

What I'm talking about here isn't a sandbox. A sandbox is a separate environment with fake data, and it is a different check. A dry run is a switch on the real request, against real data, that stops short of acting.

The Dry-Run Mode check on [APIs.io](https://apis.io) looks for that switch on any POST, PUT, PATCH or DELETE in your OpenAPI. A parameter or body field named `dry_run`, `simulate`, `preview` or `validate_only` counts. So does a boolean `test` flag, or a boolean field whose own description says "dry run". One operation is enough. Read-only APIs aren't counted. The rule is public in the [rubric](https://apis.io/rating/dimensions/dry-run-mode/).

## Where the market is

Of the 42,356 providers the check applies to, 41,586 don't get credit (scored 2026-11-21, rubric 0.28.1). 770 do.

That is a small number, and it is the one I'd most like to see grow. Of all the checks in agent readiness, this is the one that most directly keeps a human in the loop.

## What good looks like

[Cloudflare](https://apis.io/providers/cloudflare/) has a clean example. Its Magic IPsec tunnels contract declares a `validate_only` boolean on the request, described as "only run validation without persisting changes." When an agent is about to change network configuration, that is exactly the flag you'd want it to use first. On APIs.io, scored 2026-12-05, Cloudflare shows Dry-Run Mode as present.

So do [Twilio](https://apis.io/providers/twilio/), [Slack](https://apis.io/providers/slack/), [Atlassian](https://apis.io/providers/atlassian/), [Oracle](https://apis.io/providers/oracle/), [Yelp](https://apis.io/providers/yelp/) and [HERE](https://apis.io/providers/here/).

## A day or two of engineering

Unlike most of the kits in this series, this one is usually real engineering. Your API has to do the work of a write and then not commit it. The good news is you don't need it everywhere. Start with your riskiest writes: the ones that charge, send, delete or deploy.

The [Dry-Run Mode fix kit](https://kits.apievangelist.com/kits/dry-run/) gives you the exact scoring rule, a way to find out whether any of your writes already have a validate or preview mode you haven't declared, guidance on choosing which operations get one first, a step-by-step fix with starter files, an OpenAPI Overlay to declare the switch, a check script that tests your contract the way the scorer does, and variants by API style.

A kit doesn't move your score. Publishing the change does, once the public pipeline reads it.

Let the agent rehearse, and let a person see the plan. [Get the kit here](https://kits.apievangelist.com/kits/dry-run/).
