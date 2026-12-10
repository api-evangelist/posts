---
published: true
layout: post
title: 'See What Your Market Shipped Before You Build An MCP Server'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/see-what-your-market-shipped-before-you-build-an-mcp-server.png
date: 2026-12-23 15:00:00 +0000
author: Kin Lane
tags:
  - Agent Readiness
  - MCP
  - Competition
  - API Design
---
An agent readiness score looks inward. It tells you what is missing from your API. It can't tell you what to build.

The most common mistake I see is a team designing an MCP server in isolation, without looking at what its market has already shipped for agents. So [seeing where you fit](https://agent-readiness.apievangelist.com/market-fit/) is its own step on the Agent Readiness path, before any design work starts.

## Six questions

1. **The field.** Who are your peers, and where do you rank among them on the same rubric?
2. **What they publish.** Which agent surfaces do the leaders have that you don't: MCP servers, skills, agent cards, onboarding, auth metadata?
3. **Use cases and overlap.** Which jobs do your APIs do, which do competitors also do, and where do you stand apart?
4. **Design decisions.** For each choice, what did your rivals do, and would you lead or catch up?
5. **Core and extended skills.** What ships with your API, and what gets built on top for specific journeys and industries?
6. **The argument for leadership.** One page: where you sit, what the market has shipped, and your first win.

One warning: name your own rivals. Catalog similarity ranks providers by shared tags, so it misses competitors in a neighbouring category. A messaging company's real rivals may be in identity and fraud.

## The design decisions

Looking at what public MCP servers actually do, the same choices come up again and again. Generic API-explorer tools, or tools that finish a job. Anonymous `initialize` with authenticated tools. A sandbox an agent can reach with no human involved. Registration without a human. Scoped permissions for agents. One server or one per product.

The newest one is where to be found. You can list in walled directories like ChatGPT apps and Claude connectors, or be discoverable on the open web through `.well-known` files, agent cards and DNS. Most providers need both. Decide which one you depend on.

Anything a competitor has that you lack, like a new API or backend behaviour, goes on a separate list. That's product work, not agent-readiness work.

You can do this yourself with the [Competitive Agent Design](https://skills.apievangelist.com/kits/competitive-agent-design/) skill, or spend a day doing it with me. Either way, [start here](https://agent-readiness.apievangelist.com/market-fit/).
