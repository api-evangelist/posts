---
published: true
layout: post
title: 'Agent Skills Are Outrunning MCP, Quietly'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-skills-are-outrunning-mcp-quietly.png
date: 2026-12-21 14:00:00 +0000
author: Kin Lane
tags:
  - AI Agents
  - Agent Skills
  - MCP
  - Standards
  - APIs.io
---

For two years the Model Context Protocol has been the loudest thing in the API space. It got the conference keynotes, the registries, the gateway features and the spec revisions. Agent Skills got a markdown file. A `SKILL.md` with a name, a description that tells an agent when to use it, and a procedure underneath, sitting in a GitHub repository or behind `/.well-known/agent-skills/`.

Look at what API providers have actually published, and the markdown file is winning on speed.

## The catalog numbers

[apis.io/agent-skills/](https://apis.io/agent-skills/) now lists **70,552 agent skills from 5,823 providers**: 43,982 in providers' own GitHub repositories, 8,190 in their `/.well-known/` skill indexes, 16,543 declared in A2A agent cards, and 1,837 we hold in the catalog. [The MCP servers section](https://mcp.apis.io/) lists **8,881 MCP servers**.

I want to be careful with that comparison, because it is not apples to apples and part of it is us. Until this month the skills page only counted the 1,800 or so skills we had captured ourselves. On 13 December we started listing every skill a provider publishes, wherever it publishes it, and the page went up by a factor of forty overnight. The skills did not appear that week. We finally looked where they live. A skill is also a smaller unit than a server: Microsoft alone publishes 1,363 of them, and one MCP server can expose dozens of tools. So the 70,552 against 8,881 says skills are numerous, not that they are eight times as adopted.

To compare the two fairly I needed the same population, the same method, and dates.

## Same providers, same method, by launch date

From the market sweep we ran on 10 December, I took the 48,911 public, non-fork GitHub repositories owned by API providers in the APIs.io catalog and asked GitHub when each was created. Two kinds of repository count here: dedicated skill repositories, with "skill" in the name and at least one `SKILL.md` inside, and dedicated MCP repositories, with "mcp" as a word in the name. That gave 2,133 skill repositories from 1,612 GitHub organizations, holding 33,981 skills, and 5,566 MCP repositories from 2,389 organizations. I count organizations rather than provider listings, because one company's organization can sit behind dozens of listings in the catalog, and counting each listing would inflate both sides.

Then I lined both up on their launch dates: MCP on 25 November 2024, Agent Skills on 16 October 2025. Here is how many provider organizations had created their first dedicated repository, by months since launch:

| Months since launch | MCP | Agent Skills |
|---|---|---|
| 3 | 49 | 64 |
| 6 | 400 | 746 |
| 9 | 659 | 1,147 |
| 12 | 859 | 1,452 |

At every point, more API providers had shipped skills than had shipped MCP servers at the same age, and by a wide margin: nearly twice as many at six months, and about 70% more at nine and twelve. MCP took fourteen months to reach 955 provider organizations. Skills passed it in seven or eight.

## Why the quiet one is faster

Nobody needs permission or infrastructure to publish a skill. An MCP server is a program: you write it, host it, secure it with the OAuth stack this blog has spent [a whole series](/2026/12/22/agent-identity-in-the-wild-the-scoreboard/) measuring, and keep it running. A skill is a document you commit. The cost of the first one is an afternoon, so providers who would never stand up a server will publish a skill, and the ones who do publish tend to publish a lot of them. The median skill repository holds three skills; the large ones hold hundreds.

The two are also not competing for the same job. A skill tells an agent *how* to do something with your API: which calls, in what order, what to check, when to stop. An MCP server gives it a way to make the calls. More than a quarter of the skills we hold mention MCP in the body, and plenty of providers ship both. The skill is often the instructions for the server.

## The catch: skills peaked early, MCP keeps climbing

This is where the story is less tidy than the headline. Skill repository creation peaked in the first quarter of 2026, with 727 new repositories, and has fallen every quarter since: 607, 443, then 312 so far this quarter. MCP repository creation did the opposite. After a slow first year it hit 1,464 new repositories in the second quarter of 2026 and has stayed above a thousand a quarter since. In the last six months API providers created nearly three MCP repositories for every skill repository.

So the shape is a fast, front-loaded wave for skills, much of it a rush to ship once the format was announced, against a slower but steadier and still-growing build-out for MCP. Skills got to scale first. MCP is not slow; it is expensive, and the providers doing it keep doing it.

## What I would take from it

If you run an API, the skill is the cheapest agent-readiness work you can do this week, and your competitors are more likely to have done it than to have shipped a server. It is also the place where quality varies most. In our [baseline sweep](https://apis.io/2026/12/10/where-api-providers-publish-agent-skills/) about one skill description in four did not say when an agent should use it, most declared no license, and about one provider in eight serving a well-known skill index [did not write it](https://apis.io/2026/12/10/the-agent-skills-nobody-wrote/).

And if you are tracking the agent economy by what gets keynotes, you are probably watching the wrong number. The loud standard is growing steadily. The quiet one got there first.

*Method: GitHub repositories are public, non-fork, and owned by an organization matched by name to an APIs.io provider, as of the 10 December 2026 sweep. Creation date is the repository's, so a skill added later to an older repository is not counted by when it was added, and a repository named "mcp" for some other reason is counted as MCP; about 50 "MCP" repositories predate the protocol, which gives a sense of that noise. The catalog totals are from apis.io on 21 December 2026.*
