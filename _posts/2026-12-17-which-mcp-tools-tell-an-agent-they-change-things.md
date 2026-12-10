---
published: true
layout: post
title: 'Which MCP Tools Tell an Agent They Change Things'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/which-mcp-tools-tell-an-agent-they-change-things.png
date: '2026-12-17 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Agent Safety
  - Human in the Loop
  - Tool Design
---
We found 10,180 tools on public MCP servers whose names say they create, update, delete, send, pay, book or order something. MCP gives every one of them a way to say so: a `destructiveHint`, a `readOnlyHint` and a couple of others in the tool's annotations. Clients use those hints to decide when to stop and ask a human.

Less than half of these tools use that properly. 4,626 are marked not destructive, and 2,174 are marked destructive. 2,968 carry no annotations at all, and under the spec a client should treat those as possibly destructive. 254 are named like they write but claim to be read-only, which is worth checking before anyone trusts it.

It varies a lot by category. Tools in AI and agent-to-agent categories are mostly annotated. Commerce is almost entirely unannotated: in agentic commerce, retail and e-commerce, well over 90% of write tools say nothing, largely because of how one platform generates its storefront servers.

The MCP Tool Safety Map skill holds every one of those tools with its annotation class, by category, provider and generating platform. It is built for one question: which tools can my agents call without a human approving each one? Your agent can answer that for a vendor, a category or your own approved list. It also points out where the answer is "nobody has said".

Tool names are a heuristic, and the skill says so. A tool called `set_filter` may change nothing. But for setting approval policy, knowing which tools declare what they do is the place to start.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Tool Safety Map](https://skills.apievangelist.com/kits/mcp-tool-safety-map/) for $49.
