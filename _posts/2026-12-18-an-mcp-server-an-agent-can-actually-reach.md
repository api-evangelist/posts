---
published: true
layout: post
title: 'An MCP Server an Agent Can Actually Reach'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/an-mcp-server-an-agent-can-actually-reach.png
date: '2026-12-18 21:00:00 +0000'
author: Kin Lane
tags:
  - Agent Readiness
  - MCP
  - Model Context Protocol
  - Fix Kits
---
A lot of API providers have an MCP server now, in some sense of the word. There's one in a GitHub repo that runs locally. There's one a community member built. There's a page that says "contact us for MCP access", or a URL with `{tenant}` in the middle of it. A person can work with any of these. An agent, arriving cold with nothing but public information, can't use most of them.

The point of a remote MCP server is that any agent can use your API without anybody writing an integration first. That only works if the agent can find the endpoint, connect to it, and get back tools that make sense.

## Three questions

The MCP Server check on APIs.io asks whether you publish an endpoint and whether a probe of it answers. A live server earns full credit. So does one that answers with a 401, because that proves a real server is there behind your auth. A templated URL an agent can't construct earns less. A server that only runs locally, or that someone else runs for you, earns less again.

Then comes MCP Tool Quality, which only applies once we've captured a live tool list from your own server. Are the tools annotated? Do the parameters have descriptions? Does every tool that changes state say whether it's destructive or read-only? Is the whole tool list small enough to fit in an agent's context without crowding out the work?

## Where the market is

Of the 43,745 providers the MCP Server check applies to, 41,486 don't get full credit. 2,259 do, and 7,183 more get partial credit. Most of that partial credit is a server that is documented but not reachable at a published, concrete address.

## What good looks like

[Google Drive](https://apis.io/providers/google-drive/) is a clean example on APIs.io. Its MCP server is verified by our probe, and its tools earn full marks on tool quality: annotated, described, hinted and light. [Twilio](https://apis.io/providers/twilio/), [HubSpot](https://apis.io/providers/hubspot/) and [Nylas](https://apis.io/providers/nylas/) all have verified servers too. In each case an agent can go from the provider's public profile to a working connection without a human in the loop.

## What the kit gives you

The [MCP Server fix kit](https://kits.apievangelist.com/kits/mcp-server/) covers this check and the tool quality checks that come with it, plus the related Kin Score check that asks whether an agent can reach your server from public information alone. It explains the grading in plain language, shows you how to find out what your server currently returns, takes you through publishing a concrete endpoint and tightening the tools, and includes a check script that reads your tool list the way the scorer does.

Building a server from scratch is about a week. Fixing one you already have is usually much less. The kit teaches the fix. Your score moves when you publish it and the public pipeline probes it.

If you already built an MCP server, make sure an agent can actually reach it. [Here's the kit](https://kits.apievangelist.com/kits/mcp-server/).
