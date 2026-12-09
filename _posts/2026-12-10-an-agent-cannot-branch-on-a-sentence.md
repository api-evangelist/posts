---
published: true
layout: post
title: 'An Agent Cannot Branch On A Sentence'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-agent-cannot-branch-on-a-sentence.png
date: '2026-12-10 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - Errors
  - OpenAPI
---
I watch a lot of agents fail against APIs. The failure I see most often isn't the call itself. It is what happens after the call goes wrong.

An agent reads an error and has to decide what to do next. It can retry. It can fix its input and try again. It can stop and ask a human. Or it can give up. Those are four very different paths, and the error response is the only thing it has to choose between them.

When the error is a sentence, the agent guesses. "Something went wrong with your request" doesn't say whether waiting will help. So the agent does the cheapest thing it knows, and retries. Then it retries again. A validation problem becomes a loop, and a loop becomes a bill.

## One shape, promised in the contract

The fix isn't a better error message. It is a promise. Your OpenAPI says that your 4xx and 5xx responses all share one typed error schema, with a code an agent can switch on. Once that shape is in the contract, an agent can learn it once and branch on every error you send.

That is what the Stable Error Semantics check on [APIs.io](https://apis.io) looks for. Full credit goes to a contract where the same error schema, or the same shared response, is reused across two or more error responses. A published error catalogue in your docs earns half. The rule is public in the [rubric](https://apis.io/rating/dimensions/error-semantics/).

## Where the market is

Most providers don't make that promise yet. Of the 43,745 providers the check applies to, 37,158 don't get full credit (scored 2026-11-21, rubric 0.28.1). 6,587 do, and another 4,734 get partial credit, usually for an error code list that lives on a docs page instead of in the contract.

That isn't because those APIs return chaos. Most of them already return a consistent error body. The contract just never says so, so an agent can't rely on it.

## What good looks like

Some familiar names already earn the verified grade. On their APIs.io agent readiness pages, scored 2026-12-05, [Atlassian](https://apis.io/providers/atlassian/), [Zendesk](https://apis.io/providers/zendesk/), [Twilio](https://apis.io/providers/twilio/) and [Cloudflare](https://apis.io/providers/cloudflare/) all show Stable Error Semantics as verified. Their contracts carry one error shape and reuse it, so an agent working against any of them can read a code and pick a path instead of guessing.

None of these are small APIs. That matters. A big surface is where a shared error schema pays off most, because the agent learns the shape on the first failure and reuses that knowledge on the thousandth operation.

## Usually an afternoon

For most providers this is a contract-only change. The API already behaves. The work is describing that behaviour once, in a shared component, and pointing your error responses at it.

That is what the [Stable Error Semantics fix kit](https://kits.apievangelist.com/kits/stable-error-semantics/) walks you through. It gives you the exact scoring rule in plain language, a way to find out what your API already returns before you change anything, a step-by-step fix with starter files, an OpenAPI Overlay so you can apply it without touching a generated contract, and a check script that tests your contract the way the scorer does. It also has notes for the common docs platforms.

A kit teaches the fix. It doesn't move your score by itself. Your score moves when you publish the change and the public pipeline reads it, the same as everyone else.

If your agents are retrying when they should be stopping, start with the error shape. [Get the kit here](https://kits.apievangelist.com/kits/stable-error-semantics/).
