---
published: true
layout: post
title: 'Where MCP Servers Actually Run'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/where-mcp-servers-actually-run.png
date: '2026-12-13 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Hosting
  - Cloud
  - Infrastructure
---
A third of public MCP servers answer through Cloudflare's edge. Of the 6,283 hosted endpoints we checked in December, 2,187 show Cloudflare and no other origin, which usually means Workers. Vercel is next with 1,043, then AWS with 458, Google Cloud 259, Render 245 and Railway 192. Azure has 42. A fifth of all servers run on infrastructure that doesn't identify itself, and I suspect much of that is AWS behind its own load balancers.

Share is only the start, though. The servers on each host behave differently. Most Vercel servers let an agent in without a credential, and few hold sessions. Most AWS servers refuse anonymous agents and point them at OAuth metadata. AWS has the highest share of servers that refuse an agent with no challenge at all, about one in ten. Vercel and Cloudflare also carry most of the servers that a docs or commerce platform generated, which skews their numbers in ways worth knowing about.

The MCP Hosting Patterns skill holds a row for every hosting platform. Each row has its share, how its servers answer an agent with no credential, which protocol versions they report, how often they hold sessions, how much of it was generated, and how the hand-built servers' tools score. Every endpoint is listed with its host, so your agent can find who else runs on the platform you are considering.

I want to be clear about the limits. Hosting here is an inference from DNS records and response headers, and the skill says so wherever it matters. And share is not quality. A host being popular for MCP tells you where people went, not whether it was the right call. The skill tells your agent to say the same.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Hosting Patterns](https://skills.apievangelist.com/kits/mcp-hosting-patterns/) for $49.
