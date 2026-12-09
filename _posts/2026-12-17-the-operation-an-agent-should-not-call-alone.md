---
published: true
layout: post
title: 'The Operation an Agent Should Not Call Alone'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-operation-an-agent-should-not-call-alone.png
date: '2026-12-17 21:00:00 +0000'
author: Kin Lane
tags:
  - Agent Readiness
  - Agentic Access
  - OpenAPI
  - Fix Kits
---
Picture an agent with a token for your API and a job to do. It reads your OpenAPI. It sees a list operation, a create operation, a refund operation and a delete operation. To the agent they look the same. Each one has a path, some parameters and a response. Nothing in the contract says that one of them only reads, one of them moves money, and one of them can't be undone.

People fill that gap with judgement. They know a refund is serious. An agent doesn't know, unless you tell it. And the gateway sitting in front of your API doesn't know either, so it can't ask a human to approve the refund while letting the list call straight through.

## What an access contract says

An agentic access contract is a small set of facts on each operation in your OpenAPI, written as the `x-agentic-access` extension. Does this call only read, or does it act? What is the consequence tier if it goes wrong: read, write, physical or safety-critical? Must the token carry the person the agent works for? How long may that token live? Must a human approve, and who? Must the call be audited?

None of that changes how your API behaves. It describes what your API already does, in a form an agent and a gateway can act on before the call is made.

## Where the market is

This is one of the newest checks in the APIs.io Agent Readiness rubric, and it shows. Of the 43,745 providers it applies to, 43,693 don't get full credit. Only 52 do. Another 10,246 get partial credit, and that partial credit is worth explaining.

For many providers we generate a classification from their OpenAPI. It's a real artifact that an agent can fetch, so it earns a quarter of the points. But it's our reading of your API, not your statement of design intent. The full 10 points go to the provider who publishes the extension in its own contract.

## What good looks like

[Leadping](https://apis.io/providers/leadping/) is a good example. The OpenAPI it publishes carries `x-agentic-access` throughout, 148 occurrences in the copy our pipeline fetched. Every operation an agent might reach has been classified by the people who built it. That is exactly the signal an agent needs to decide which calls it can make on its own and which ones need a person.

The scorer only checks that the extension is present. I'd ask for more than that. A contract that classifies half its operations tells an agent the other half are safe, and they may not be. Classify all of them, and be honest about the ones that act.

## What the kit gives you

The [Agentic Access Contract fix kit](https://kits.apievangelist.com/kits/agentic-access/) covers this one check. You get the exact scoring rule in plain language, a full reference for the vocabulary, a way to review what your operations actually do before you label anything, a step-by-step fix with starter files, an OpenAPI Overlay so you can add the classification without touching a generated contract, and a check script that tests your work the way the scorer does.

For most APIs it's about a day of work. It's a review, not a rebuild. Buying the kit doesn't move your score. Publishing the change does, when the public pipeline reads it.

If you want an agent to treat your refund differently from your list call, you have to say so. [Here's how](https://kits.apievangelist.com/kits/agentic-access/).
