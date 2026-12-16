---
published: true
layout: post
title: 'The Question At The End Of Every Agent Post Is An API Question'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-question-at-the-end-of-every-agent-post-is-an-api-question.png
date: 2026-12-18 20:00:00 +0000
author: Kin Lane
tags:
  - Agents
  - Orchestration
  - Governance
  - Agent Readiness
  - Rate Limits
  - Privacy
---

I came across a LinkedIn post this week that captured where a lot of people think AI is going. The argument was that the frontier model fight has moved off benchmarks and into workflow integration, and that the orchestration layer, not the raw model, is what turns capability into managed autonomous labor. It closed with this line: the strategic question is no longer if agents work, but which workflows justify seat costs, data exposure, and rate limits.

I agree with that framing. What jumped out at me is that the closing question is an API question. Every one of those three things lives in the APIs underneath the agent, and they can be measured. The orchestration conversation looks at the stack from the top down. I have spent a long time looking at it from the bottom up, and I think those two views are about to meet.

## Orchestration is discovery plus composition

An orchestrator is only as good as its map of what it can call. Before an agent can do managed work, something has to know which providers exist, which operations they expose, what each operation does, and how a handful of them chain together into an outcome. That is what [APIs.io](https://apis.io) is built to hold: providers, their APIs, the operations inside them, the business capabilities those operations add up to, and Arazzo workflows, which are recipes of several calls in order. The orchestration layer gets the attention, but underneath it is the same discovery and composition work the API space has been doing for fifteen years.

## The guards are API governance with a new audience

The post noted that safety talk has moved from alignment theory to implementation guards: schema validation, human approval gates, and audit logging. That is API governance. Validating requests and responses against a contract, classifying which fields carry personal data, deciding which operations an agent should never call without a human, and keeping a record of what happened are the things we have been doing to API estates for years. [API Evangelist](https://apievangelist.com) runs these as a governance layer: validating specs, classifying PII in fields, gating what context an agent is allowed to see, and certifying the result. The builders wiring approval gates into their workflow tools are finding the same need from the other direction.

## Seat costs, data exposure, and rate limits are facets you can compare

Here is what that closing question looks like when you ask the catalog instead of guessing. I pulled two providers that show up in nearly every agentic workflow, HubSpot and Slack.

**Rate limits.** HubSpot's [rate limit policy](https://artifacts.apis.io/hubspot/rate-limits/hubspot-rate-limits.yml) on APIs.io holds 13 declared limits, including burst limits per app per ten seconds and daily limits, signaled through response headers like `dailyRemaining` and `remaining`, with a `429` when you go over. Slack assigns every Web API method to one of four rate limit tiers (plus a special tier), and also returns a `429` with a `Retry-After` header. An agent that can read those headers can pace itself. An agent that cannot is going to fail in the middle of your workflow.

**Data exposure.** Both providers' privacy policies are broken out into structured claims on APIs.io: 21 for HubSpot and 25 for Slack, covering role, data categories, purposes, retention, transfers, data processing agreements, deletion, and whether data is sold or shared. Slack's also lists subprocessors. That is the fine print people usually discover after they have adopted a tool, turned into something you can compare before you choose one.

**Agent readiness.** Both are rated agent-ready, but not equally. HubSpot scores 55.4 and Slack 43.5 on the standalone Agent Readiness score. HubSpot has a verified MCP server, documented idempotency, and documented reversibility, so an agent can retry safely and understand what can be undone. Slack documents neither idempotency nor reversibility, but it does offer a dry-run mode, which HubSpot does not. Neither publishes a well-known catalog, an agent card, or dynamic client registration. Those are the details that decide whether a workflow can run unattended or needs a human watching it.

None of that requires a vendor demo. It is all in the APIs, and it is all measurable.

## Computer use tells you where the APIs are missing

The post also highlighted computer-use agents, the ones that drive a screen the way a person would. Some of what they enable is genuinely moving, and I do not want to take away from that. But I read every one of those tasks as a signal. Driving a screen is what an agent does when there is no usable API, or when the API is not ready for an agent. It is slower, more fragile, and much harder to audit than a call against a contract. Every task that gets done by screen is a provider that has not yet made itself available to agents, and that is exactly the gap the Agent Readiness score is measuring.

## Where this is going

I think the people building orchestration layers and the people producing and governing APIs are working on the same stack from opposite ends. The orchestration side is asking which workflows are worth the cost, the exposure, and the limits. The API side is where the answers to those questions are written down, or not. If you are building agentic workflows, start asking those questions of the APIs underneath, not just the model on top. If you are an API provider, assume someone is going to ask them about you, and make sure the answer is published where an agent can read it. You can see where you stand today by [looking yourself up on APIs.io](https://apis.io).
