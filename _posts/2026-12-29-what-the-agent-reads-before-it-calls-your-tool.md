---
published: true
layout: post
title: 'What The Agent Reads Before It Calls Your Tool'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-the-agent-reads-before-it-calls-your-tool.png
date: '2026-12-29 21:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - AI Agents
  - Agent Readiness
  - Fix Kits
---
Before an agent calls any tool on your MCP server, it reads the tool list. That list is all it knows about you. The name of each tool. Its description. The schema for its inputs. Whether it says what it returns. Whether it says it only reads, or whether it might delete something.

From that alone, the agent decides which tool to call, what to pass it, and whether it is safe to call without asking a human first. If the description is vague, it guesses. If a parameter has no description, it guesses. If nothing says a tool is read-only, a careful client has to treat it as if it might change data, and ask the user. A lot of the friction people feel with MCP today isn't the protocol. It is tool lists that leave the agent guessing.

## What the catalog sees

Of the 558 providers on [APIs.io](https://apis.io) that the MCP Tool Quality check applies to, in the scoring build of November 26th, 248 don't get full credit. 139 are at three quarters, 67 at half, 40 at a quarter and 2 at zero.

Looking across the 918 distinct tool lists the catalog has captured, 712 declare no output schema on at least one tool. 606 leave at least one tool without a title or one of the four behaviour hints, like read-only or destructive.

That second set of numbers is the one I'd pay attention to. Most servers are close. They have a good tool or two, and a long tail that was written in a hurry.

## What good looks like

A good tool list reads like a well-labelled toolbox. Every tool has a clear name that says what it does. Its description says when to use it, and when not to. Every input property has its own description. It declares what comes back, so the agent can plan the next step before it makes the call. It carries hints that say whether it reads, writes, or deletes, so the client can decide when to ask a human. And the whole list fits in a reasonable context budget, because every tool description is paid for on every session.

I wrote these rules down in [The MCP Style Guide](https://papers.apievangelist.com/papers/mcp-style-guide/). The guide is about design choices, with the reasoning behind each. This kit is about checking them.

## Why it matters

The check is worth 6 points of Agent Readiness. More importantly, it is the part of your MCP server an agent actually experiences. You can have a perfectly hosted, perfectly authenticated server, and if the tool list is unclear the agent still won't use it well.

The good news is that most of the fix is writing. You don't change what your tools do. You change how they describe themselves.

## The kit

The [MCP Design fix kit](https://kits.apievangelist.com/kits/mcp-design/) turns the style guide into a passing tool list. It covers names, descriptions, schemas, output, annotations and context budget, scored rule by rule, and gives you the exact way the scorer grades each subcheck from a live tool list. It includes a check you can run against your own server before you publish. For a server with fewer than 30 tools, plan on a day or two, most of it rewriting descriptions. If you don't run an MCP server yet, start with the [MCP Server kit](https://kits.apievangelist.com/kits/mcp-server/).

A kit doesn't move a score. Publishing the improved server does, when the public pipeline captures it again. Then request a re-check from your provider page.

Read [the guide](https://papers.apievangelist.com/papers/mcp-style-guide/) for the why. [Start with the kit](https://kits.apievangelist.com/kits/mcp-design/) for the how.
