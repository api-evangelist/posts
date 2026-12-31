---
published: true
layout: post
title: 'Let Me In, and Let Me Talk Back'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/let-me-in-and-let-me-talk-back.png
date: 2027-01-29 16:00:00 +0000
author: Kin Lane
series: Operational APIs
tags:
  - Operations
  - Onboarding
  - Agents
  - Feedback
  - OAuth
  - APIs.io
---

This is the last of [the seven operational questions](/2027/01/06/the-operational-layer-most-apis-leave-out/), and it's the one with the fewest answers. Can I get in without a person, and once I'm in, can I tell you when something is wrong? 731 providers in the APIs.io catalog, 4.5%, have an endpoint for one side of that or the other.

| Endpoint | Providers | Share |
|---|---|---|
| Feedback or support | 378 | 2.4% |
| OAuth client registration | 269 | 1.7% |
| Agent signup | 141 | 0.9% |

## Registering a client

269 providers document an operation for registering an OAuth client. Most of them use `/oauth/register`, which is the usual path for dynamic client registration, a standard that has been around since 2015 and was mostly ignored until MCP gave everybody a reason to use it. [Telnyx](https://apis.io/providers/telnyx/) has it, [Hugging Face](https://apis.io/providers/hugging-face/) has it, and so does [Coder](https://apis.io/providers/coder/).

The number who actually run it is far higher than the number who document it. When I looked at [live authorization servers](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/), registration was in the thousands. It's in the metadata, and it's missing from the OpenAPI.

## Signing up as an agent

141 providers have an endpoint where an agent can sign itself up. [AgentMail](https://apis.io/providers/agentmail/) has `/v0/agent/sign-up`. One small provider describes theirs as creating "a trial agent" and issuing a bearer key that is returned once. Another says it will "create an isolated machine space without human login."

There's no standard for this yet, and you can see it in the paths. `/agents/register` leads, followed by `/agent/register`, `/agent/signup` and `/agent/sign-up`. They do the same thing, and an agent has to discover each one separately.

What I'd look for is what happens after. Is there a limit on what a new agent can do or spend? Can a person claim it later? An open door is good, but it needs a room behind it with sensible walls.

## Talking back

This was my favorite find in the whole exercise. 378 providers have a feedback or support endpoint, and some of the newer ones are clearly written with agents in mind. ImageStep describes theirs as "report something ImageStep could not do." LangWatch has one to "file an issue report from a coding agent." ChartLink says: "Stuck or missing a capability? Tell the owner — don't silently give up."

That last one is good advice for people too.

I should say that some of this count is feedback as a product feature, like rating the output of a model. Even so, the pattern is worth copying. When a person hits a gap in your API, you might get an email. When an agent hits one, it works around it or picks another provider, and you never find out. A feedback endpoint is the only way you hear about it.

## What good looks like

- Registration is in the OpenAPI as well as in the auth metadata.
- A new agent gets something small and safe to start with, and a person can claim it.
- `POST /feedback` takes what was attempted, what went wrong and a request ID, and returns something I can check on later.

## The whole set

That's all seven. [Is it up](/2027/01/08/is-your-api-up-and-can-i-ask-it/), [who am I](/2027/01/13/who-am-i-the-question-every-api-key-should-answer/), [what have I used](/2027/01/15/what-have-i-used-and-what-do-i-have-left/), [what does it cost](/2027/01/20/what-does-this-cost-ask-the-api/), [can you describe yourself](/2027/01/22/an-api-that-can-describe-itself/), [what happened](/2027/01/27/what-happened-deliveries-logs-and-replays/), and can I get in and talk back.

Twenty-seven providers in the catalog document something for every one of them. It's a mix of small companies and a few names you might know, like [LangChain](https://apis.io/providers/langchain/). None of these endpoints will sell your API. But they're what separates an API I can call from an API I can depend on, and each one is a question your customers are already asking somewhere more expensive, like your support queue.

If your API answers more of these than most, tell me about it. I'd like to showcase it.

## How I counted

These numbers come from the OpenAPI definitions behind [APIs.io](https://apis.io), in the December 27 build: 1.55 million operations across 16,070 providers that have at least one. I matched on path and summary, then read random samples of the matches. They are documented operations, not tested ones, and plenty of providers run endpoints they never put in their OpenAPI. Read every number here as a minimum.
