---
published: true
layout: post
title: 'Due Diligence on a Vendor's MCP Server'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/due-diligence-on-a-vendor-s-mcp-server.png
date: '2026-12-16 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Procurement
  - Security
  - Vendor Management
---
More companies are being asked to approve a vendor's MCP server the way they approve any other integration. Security wants to know what it can do, procurement wants to compare vendors, and the engineers want to know whether their agents can use it at all. Most of the time there is nothing to look at but the vendor's docs.

We have something better than docs for most of them: what the server itself said when we asked. The MCP Vendor Due Diligence skill holds everything we observed about 6,283 hosted MCP servers and their 53,567 tools. For each server you get where it runs, what generated it, its protocol version and capabilities, whether it holds sessions, and how it answers an agent with no credential. For each tool you get its description, the annotations it declares (read-only, destructive, idempotent, open-world) and which of twelve draft checks it fails.

Ask your agent about a vendor and it writes the file from that data. If you are comparing two vendors, it puts them side by side on the same fields. Before anything gets signed, it re-checks the server live, with your token if you have access, and tells you what changed since the sweep.

The limits are part of the file. A server that refused our anonymous handshake shows how it refused, not what tools it has. The live re-check with a credential fills that gap. And the checks are draft rules, not a pass or fail on the vendor. A tool that fails one is a tool your agent knows less about, which is exactly what due diligence should surface.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Vendor Due Diligence](https://skills.apievangelist.com/kits/mcp-vendor-due-diligence/) for $99.
