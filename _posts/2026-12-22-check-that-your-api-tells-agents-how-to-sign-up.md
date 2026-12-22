---
published: true
layout: post
title: 'Check That Your API Tells Agents How To Sign Up'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/check-that-your-api-tells-agents-how-to-sign-up.png
date: 2026-12-22
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Onboarding
  - Agents
  - API Commons
---

The hardest part of using most APIs isn't the API. It's getting in. You need an account, maybe a verified email, maybe a credit card, an application registered in a dashboard, a key copied out of a settings page, and a scope picked from a list nobody explains. A human can click through that. An agent can't fill in your signup form. So the question I keep asking providers is whether they've written their onboarding down in a form a machine can read.

That's what an API Onboarding Descriptor (AID) is for. It's a small JSON document from API Commons that says whether you need an account, whether agents are allowed, how registration works, which authentication and scopes you use, what it costs, and where the gaps are. Today's tool checks one: `validate_onboarding` on the API Evangelist MCP server, backed by `POST /discovery/onboarding` on the API Evangelist API. It validates the descriptor against the API Commons JSON Schema and reports which of the optional sections you've actually filled in.

## What I gave it

I didn't want to make up a descriptor, so I used the two we publish ourselves:

- APIs.io's descriptor at [https://apis.io/.well-known/api-onboarding](https://apis.io/.well-known/api-onboarding)
- API Evangelist's descriptor at [https://apievangelist.com/.well-known/api-onboarding.json](https://apievangelist.com/.well-known/api-onboarding.json)

The only required argument is `descriptor`, which takes the whole JSON document as an object or a string. For a third call I took the API Evangelist descriptor, deleted the `provider` block, and set `maturity` to a value the schema doesn't allow, to see what a failure looks like.

## What came back

Here's APIs.io:

```json
{"valid": true, "errors": [], "maturity": "self-serve", "provider": "APIs.io",
 "completeness": {
   "present": ["account","verification","authentication","scopes","flow","economics","gaps"],
   "missing": [], "score": 100}}
```

And API Evangelist, which is our own site:

```json
{"valid": true, "errors": [], "maturity": "self-serve", "provider": "API Evangelist",
 "completeness": {
   "present": ["account","authentication","scopes","flow","economics"],
   "missing": ["verification","gaps"], "score": 71}}
```

And the copy I broke on purpose:

```json
{"valid": false,
 "errors": [
   {"path": "$.provider", "message": "required property missing"},
   {"path": "$.maturity", "message": "must be one of \"self-serve\", \"bootstrap-token\", \"console-only\""}],
 "maturity": "instant",
 "completeness": {"present": ["account","authentication","scopes","flow","economics"],
                  "missing": ["verification","gaps"], "score": 71}}
```

Both of our descriptors are valid and both are `self-serve`. APIs.io fills in all seven optional sections. API Evangelist scores 71 because it's missing `verification` and `gaps`.

The surprising part is that API Evangelist's descriptor isn't actually missing those keys. It has `"verification": []` and `"gaps": []`. The API Evangelist API is keyless with nothing to verify, so an empty list is the honest answer. The tool counts an empty array as absent, so a provider that truthfully has nothing to declare scores the same as one that never thought about it. I can see an argument for that, since an empty list doesn't tell an agent much. But it means 71 here reads as "incomplete" when the real story is "open by design." If you're keyless, it's worth saying so in words, with an entry that explains there's no verification step. Then the score and the reader agree.

The failure case is the useful kind. You get a JSONPath for each problem and a plain message, including the three allowed maturity values. The completeness block still comes back even when the document is invalid, so you can fix structure and coverage in one pass.

## What that makes possible

- **Gate your well-known file in CI.** Fetch `/.well-known/api-onboarding` on every deploy, post it to the endpoint, and fail the build on `valid: false`. A descriptor that silently drifts out of schema is worse than none, because agents will trust it.
- **Track onboarding coverage across a portfolio.** If you run many APIs, the `completeness.score` gives you one number per API and a `missing` list that is the to-do list.
- **Let an agent check before it commits.** An agent that finds a descriptor on a provider can validate it first, read `maturity` and `account.agentPolicy`, and decide whether it can onboard itself or needs to hand off to a human. It does that before it burns time on a signup page.
- **Write one in the first place.** The errors are specific enough to iterate against. Start from one of ours, change it, and resubmit until it's valid.

When it's valid, the natural next step is to publish it and see how APIs.io reads it. `get_provider_onboarding` on the APIs.io MCP server shows what the catalog picked up.

## Try it

`validate_onboarding` is **free**. It's read-only, and it needs no key.

- MCP: connect to `https://mcp.apievangelist.com/mcp` (or the lighter `https://mcp.apievangelist.com/mcp/governance`) and call `validate_onboarding` with `{"descriptor": { ... }}`.
- REST:

```sh
curl -s https://apievangelist.com/.well-known/api-onboarding.json \
  | jq '{descriptor: .}' \
  | curl -s -X POST https://api.apievangelist.com/v1/discovery/onboarding \
      -H 'Content-Type: application/json' -d @-
```

- Reference: [https://developer.apievangelist.com/governance-api](https://developer.apievangelist.com/governance-api)
- MCP docs: [https://developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server)
- Getting started: [https://developer.apievangelist.com/getting-started](https://developer.apievangelist.com/getting-started)

If your API has a signup flow, write it down for the machines and then check it. It's the cheapest bit of agent readiness you'll do this year.
