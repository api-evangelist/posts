---
published: true
layout: post
title: 'What API Providers Build Their MCP Servers With'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-api-providers-build-their-mcp-servers-with.png
date: '2026-12-14 12:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - SDKs
  - Frameworks
  - Open Source
---
We read the manifests of 286 open-source MCP servers published by API providers in the APIs.io index: every `package.json`, `pyproject.toml`, `go.mod` and `Dockerfile` we could find. The official TypeScript SDK leads, in 107 of them, 37%. The official Python SDK shows up in at least 62, and FastMCP in 46. In Go, mcp-go (17) is ahead of the official Go SDK (12). Then there is a long tail: the Cloudflare Agents SDK, the official Rust and C# SDKs, Vercel's mcp-handler, Spring AI and a few newer frameworks.

What they ship with them is just as useful. Docker is the most common deployment file by a distance. A fair number carry a `server.json` for the MCP Registry or a `manifest.json` for desktop extensions. Workers, Vercel, Fly.io, Serverless and SAM configs show up in smaller numbers.

The MCP Framework Picker skill holds a row for every framework and every repository. Each repository row lists its frameworks, languages, deployment files and the web stack around it. Ask your agent which framework to use and it answers from what companies actually chose in your language. It also gives you two or three real repositories to read before you commit.

Two honest caveats are built into the skill. The Python count is a floor. Many Python projects pin `mcp>=x` in a form our scan missed, and 62 repositories show no recognisable framework at all. And this is open-source code, not what runs behind each company's hosted endpoint, so it says nothing about which framework produces better tools. The skill tells your agent not to claim otherwise.

This is one of [ten MCP agent skills](https://apievangelist.com/2026/12/10/ten-agent-skills-for-the-mcp-market/) we built from the December sweep of every hosted MCP server in the [APIs.io](https://apis.io) index: one anonymous handshake and one tools list per server, no tools called, no credentials sent. The data is rebuilt every month. You can get this one at [MCP Framework Picker](https://skills.apievangelist.com/kits/mcp-framework-picker/) for $49.
