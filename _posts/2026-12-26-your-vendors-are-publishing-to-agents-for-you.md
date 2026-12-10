---
published: true
layout: post
title: 'Your Vendors Are Publishing to Agents for You'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-vendors-are-publishing-to-agents-for-you.png
date: 2026-12-26 13:00:00 +0000
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Platforms
  - Documentation
  - Governance
---
This month I looked at the two places API providers now publish for agents: hosted MCP servers and agent skills. In both I found the same thing. A large share of what agents can find wasn't written by the company whose name is on it. A vendor wrote it: the docs platform, the commerce platform or the site builder the company already pays for.

## MCP servers

On December 8 we sent one anonymous MCP handshake to every hosted server endpoint in the [APIs.io MCP index](https://mcp.apis.io/), 6,409 hosts in all. About 880 of the servers that answered were produced by a platform rather than built by hand. Mintlify accounts for 269, Shopify 256, WordPress plugins 150, Wix 127, Fern 41 and GitBook 27. I wrote about what that means for the servers themselves in [Generated MCP Servers Are Consistent, for Better and Worse](https://apievangelist.com/2026/12/15/generated-mcp-servers-are-consistent-for-better-and-worse/). The short version is that a platform gets a check right on every server it generates, or gets it wrong on every one.

## Agent skills

On December 10 we asked every website and docs host in the [APIs.io](https://apis.io) catalog for an agent skills index at `/.well-known/agent-skills/index.json` and the older `/.well-known/skills/index.json`. We checked 27,736 hosts, and 1,671 providers answered with an index. That is ten times the number of providers whose skills we had catalogued from GitHub. It looked like a breakthrough until we read the skills.

126 of those providers serve the same `read-the-docs` skill, word for word. Another 127 hosts serve a skill that ReadMe generates, which tells an agent where the documentation lives and points it at an `llms.txt` summary. A further 106 providers serve one of fifteen shared templates with the company name swapped in. One operator runs a network of thirty-odd directory sites, each with its own "API and MCP" skill. Roughly one provider in five with a skills index got it from someone else.

## What it means

None of this is bad. A skill that tells an agent where your docs are is better than no skill, and a generated MCP server is a reasonable start for a lot of businesses. But three things follow from it.

**You may already be publishing to agents.** If your docs run on ReadMe, Read the Docs or Mintlify, or your store runs on Shopify or Wix, there's a good chance agents can already find a skill or an MCP server in your name. It is worth knowing whether you chose that. Fetch your own `/.well-known/agent-skills/index.json` and `/mcp` and look at what's there.

**The defaults are the governance.** When a platform generates thousands of skills or servers, the template decides how they describe themselves, what they tell an agent to do, and whether the tools say which calls change things. A platform can fix a problem for all its customers in one release. It can also repeat a mistake thousands of times. For roughly one MCP server in seven, and one skills index in five, the useful conversation about quality is with the platform, not the company.

**Generated is a floor, not a strategy.** A generated skill can tell an agent where your documentation is. It can't tell an agent which of your workflows matter, what an operation costs, or when to stop and ask a human. That part still has to come from you, on top of whatever your platform gives you.

We will run both sweeps again every month and report what moves. If you run one of these platforms and want to see how your customers' servers and skills compare, [get in touch](https://apievangelist.com/contact/). If you're a provider and want to know what's published in your name, start with your listing on [APIs.io](https://apis.io).
