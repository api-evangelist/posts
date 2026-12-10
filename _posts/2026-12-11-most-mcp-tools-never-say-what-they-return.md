---
published: true
layout: post
title: 'Most MCP Tools Never Say What They Return'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/most-mcp-tools-never-say-what-they-return.png
date: '2026-12-11 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - API Governance
  - Linting
  - Tool Design
---
Of the 53,567 tools that public MCP servers listed for us in December, 63% declare no output schema. The agent calling them gets back prose and has to guess at its shape. That is the most common gap we found, but it is not the only one. About a quarter of tools carry no annotations telling an agent whether calling them is safe. A fifth leave their parameters undocumented. And a fifth don't say which parameters are required.

None of these is hard to fix, and almost nobody knows they have them, because nothing checks. So the first MCP skill we built is a linter. You point your agent at your server's URL and it runs the same anonymous handshake and `tools/list` our market sweep runs. Then it checks every tool against twelve draft rules: names, descriptions, input schemas, parameter docs, required arrays, annotations, destructive hints and output schemas.

Each failure comes with the fix, and with where you stand. Failing `tool-annotations` on every tool reads differently when you know how often hand-built servers fail it and how often each docs platform's generated servers do. The skill carries that market rate for every rule, so your agent can tell you which gaps matter and which ones everyone has.

We ran it on our own server first. 16 of the 46 tools on the APIs.io discovery endpoint had properties but no `required` array. We fixed it in one place the same day, which is the point: the fixes are small once you can see them.

The rules are drafts, and I am working on them in the open with the [OpenLint](https://github.com/orgs/openlint/discussions/5) community. If one of them is wrong, say so there. The linter will change with them.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Tool Linter](https://skills.apievangelist.com/kits/mcp-tool-linter/) for $49.
