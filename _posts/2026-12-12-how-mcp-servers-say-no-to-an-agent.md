---
published: true
layout: post
title: 'How MCP Servers Say No to an Agent'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/how-mcp-servers-say-no-to-an-agent.png
date: '2026-12-12 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Authorization
  - OAuth
  - Security
---
When an agent with no credential knocks on a public MCP server, 2,247 of the 6,283 servers we checked in December turn it away. Refusing is usually right. What matters is whether the refusal tells the agent what to do next.

Most do. 1,914 of them, 85%, answer with a `401` whose `WWW-Authenticate` header points to protected-resource metadata under RFC 9728. From there an agent can find the authorization server and start OAuth on its own, which is what the MCP authorization spec asks for. Another 95 send a challenge with no pointer, so the client knows it needs a credential but not where to get one. And 238 refuse with nothing at all, a bare `401` or `403`. An agent that hits one of those is stuck, and can't tell "sign in" from "go away".

The MCP Auth Readiness skill holds all four postures, broken down by host, by generating platform and by status code. It also holds every refusing server with the actual header it sent. That last part is the useful one when you are building. Instead of reading the spec and guessing, your agent can show you a working `resource_metadata` header from a server on the same host you deploy to, next to a broken one.

It also checks your own endpoint the same way, so you can see what an agent sees before your users' agents do.

Almost all of the 238 dead-end refusals are hand-built servers. The platforms that generate MCP servers mostly got this right by default. If you wrote your own, it is worth five minutes to check.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Auth Readiness](https://skills.apievangelist.com/kits/mcp-auth-readiness/) for $49.
