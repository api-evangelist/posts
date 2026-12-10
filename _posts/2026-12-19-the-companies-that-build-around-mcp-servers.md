---
published: true
layout: post
title: 'The Companies That Build Around MCP Servers'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-companies-that-build-around-mcp-servers.png
date: '2026-12-19 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Market Research
  - Observability
  - Monetization
---
Around every MCP server there is now a market of companies that add something to it without being the server. They add analytics on how agents use your tools, a feedback tool so agents can report what went wrong, payments per tool call, gateways that sit in front of the traffic, auth, security scanning, and in-conversation UI. We mapped about 170 of them.

The MCP Provider Map skill covers them in 14 types, with how each one attaches to a server: an SDK, middleware, a proxy or gateway, a platform plugin, OAuth, OpenTelemetry, a second MCP server alongside yours, or a spec. We checked each claim against the vendor's own documentation and marked it verified or not. 176 of the 198 rows are verified, each with the vendor link that proves it.

It also counts what is already out there. Of the 3,369 public MCP servers that listed their tools in December, 902 carry some commercial or feedback tool, across 385 distinct tool names. `submit_feedback` alone shows up on 260 servers. Some of those came from a platform that adds it to every server it hosts, and others were written by hand.

The skill includes four decision playbooks: choosing analytics or feedback, charging for tools, hooking into traffic you don't own, and securing a server. Each asks the questions to settle first, then shortlists no more than three vendors.

This market changes monthly, and our vendor check found several of these companies had already been acquired or renamed. Treat the pricing and "beta" claims as the parts most likely to be stale.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Provider Map](https://skills.apievangelist.com/kits/mcp-provider-map/) for $49.
