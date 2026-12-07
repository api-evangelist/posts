---
published: true
layout: post
title: 'Build For the Agent Between the Developer and Your API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/build-for-the-agent-between-the-developer-and-your-api.png
date: '2026-12-09 15:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - AI Agents
  - Developer Experience
  - API Governance
  - Machine Readable
---
One of the talks I keep coming back to from apidays Paris was Kristen Womack's. Kristen is a product manager at Microsoft working on the [Azure Developer CLI](https://github.com/Azure/azure-dev) (azd), and her talk was about designing for developers who have changed how they build, using what her team learned from real azd usage. It followed mine, and she was generous enough to build on some of what I said, but the reason it stuck with me is that it was evidence, not opinion. Her team ran into the agent problem in production and had to work their way out of it.

## The relationship is now mediated

Kristen opened with hiking near Vancouver, where she lives. You walk a maintained path, you come to a clearing, you turn around, and the peaks look completely different than they did ten steps back. That was her framing for the last couple of years in software. Every time we think we understand the landscape, new ridges show up.

Her core argument was simple. A developer's relationship with your API is increasingly mediated by an agent. If you want developers to reach your product, you have to build for the agent sitting in between. She split this into two patterns. The first is that what developers build has changed: they are putting agents into their applications, deploying them and operating them. The second is that how developers build has changed: they are using coding agents, and moving past prototyping toward what she called harness engineering, putting a whole structure of context files, skills, instructions and verification around the repo and the software lifecycle.

## When the cost of a change collapses

The part of the talk that I think every API team should hear was about what this did to azd as an open source project. The team was getting pull requests from extension builders like Microsoft Foundry, from the community, and from themselves, many of them produced with agents. Kristen's point was that the cost of producing a change collapsed, while the cost of receiving that change went up. Someone still has to review it, secure it and maintain it. The team had to keep increasing its shipping frequency just to keep up.

That is a governance problem, plain and simple. We have spent years treating governance as a gate on design. When changes are nearly free to generate, the bottleneck moves to review, and the only way review scales is if the rules are written down in a form both people and agents can follow. She described a review on one of her own PRs where the fix was not made in the PR at all. It was made higher up, in the skills and instructions that generated the change, and then the change was regenerated. That is where governance needs to live now.

## Compiles, green, and wrong

Kristen was clear about where coding agents struggle: ambiguity, context they cannot access, and output that is plausible but incorrect. Your code compiles, your CI runs green, and it is still wrong. You do not want to find that out through an outage or a breach. Whether your API is a good or bad surface for a coding agent depends on what you put into it.

She cited a recent Postman survey of roughly 9,000 developers and architects, where 92% said they work with generative AI, but only 13% said they were fully ready. She was careful to call it a small sample, which I appreciated.

## What the azd team actually did

The story I liked most was the one where people inside Microsoft came to the team and said that the Copilot CLI was writing its own infrastructure as code instead of following the azd path, and was not recommending azd at all. Her team responded in four steps:

1. **Detect the agent.** They used environment variables to know when an agent was calling the CLI, so they could measure agent behavior separately from humans, and they switched to a no-prompt interaction pattern so the agent was not waiting on questions meant for a person.
2. **Create structured surfaces.** Machine readable ways to interact, including agents.md, Copilot instructions, skill files, and an MCP server inside the application.
3. **Test agent usability.** They looked at where agents took many turns or failed during provisioning and deployment, and went after the biggest failures first.
4. **Make actions out of failures.** Take a failure, give it a root cause, turn it into an action the agent can take, and then tell the agent how to verify it worked. Do not make it guess what comes next.

The result she reported is that agent success rates climbed past human success rates, because agents iterate faster and the machine readable responses left less to interpret. She also showed an errors.json as an example of telling an agent what to expect from an API.

## Agents as an accessibility problem

Kristen compared this to accessibility. If someone experiences your website through a screen reader and your site is not machine readable, the tool cannot tell them what it says. An agent is in the same position with your API. I think this is the most useful way I have heard it put, because it takes the hype out of it. This is not a new mystical era. It is the same work we have always done to make things readable, aimed at a new kind of reader.

## The metrics are changing

She closed on measurement. Time to hello world, API key activation, docs checklists and support ticket volume used to add up to how good an API was for developers. Now the questions are whether your API is agent consumable, whether a coding agent recommends you, whether it recommends the right endpoint, whether it knows how to use it, and whether it recovers safely from failure. She suggested an agent discovery test: describe what you want to build vaguely, without naming your product, and see if you come up and whether you are described accurately.

She mentioned the scoring work I have been doing as one place to start, which I appreciate. It is why the [Kin Score](https://apis.io/) on APIs.io carries a separate agent readiness layer, and why I keep pushing on machine readable artifacts like OpenAPI, errors, rate limits and instructions. But Kristen's talk is a better argument for it than any score. Her team found the gap in production, measured it, and closed it with plain, boring, machine readable surfaces. That is the paved path for 2026, and it is the work I would want every API team I talk to doing next.
