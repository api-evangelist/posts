---
published: true
layout: post
title: 'Ten Agent Skills for the MCP Market'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/ten-agent-skills-for-the-mcp-market.png
date: '2026-12-10 21:00:00 +0000'
author: Kin Lane
tags:
  - MCP
  - Agent Skills
  - Agents
  - API Governance
  - Market Research
---
On December 8 we sent one anonymous MCP handshake to every hosted MCP server in the [APIs.io](https://apis.io) index and asked each one for its tools. 6,283 hosts answered, and the ones that let us in listed 53,567 tools. We never called a tool, and we never sent a credential. I have written up what we found in a couple of places already: [who hosts the MCP servers](https://apis.io/2026/12/08/who-hosts-the-mcp-servers/), and [the servers nobody wrote](https://apis.io/2026/12/08/the-mcp-servers-nobody-wrote/), the roughly 880 that a docs platform or a store builder generated.

Stories are a good way to share the shape of what we found, but they are not how most people will use it. The people asking me about MCP right now are either building a server or deciding whose server to plug their agents into, and they want the answer to their own question, about their own server or their own shortlist. So we have packaged the research as agent skills. You drop one into your agent, and it answers from the data with a date on every number.

There are ten of them now, all on [skills.apievangelist.com](https://skills.apievangelist.com/).

## If you are building an MCP server

- **[MCP Tool Linter](https://skills.apievangelist.com/kits/mcp-tool-linter/) ($49).** Point it at your server and it checks every tool against twelve draft rules: names, descriptions, input schemas, parameter docs, required arrays, annotations, destructive hints and output schemas. It gives the fix for each failure and shows how the rest of the market does on the same rule. When we ran it on our own APIs.io MCP server, 16 of our 46 tools failed the required-array rule. We fixed it the same day.
- **[MCP Auth Readiness](https://skills.apievangelist.com/kits/mcp-auth-readiness/) ($49).** How 2,247 servers turn away an agent that has no credential, with the actual headers they send. 85% point the agent at RFC 9728 metadata so it can go get authorized. 238 refuse with nothing to act on. It checks your endpoint the same way.
- **[MCP Hosting Patterns](https://skills.apievangelist.com/kits/mcp-hosting-patterns/) ($49).** Where public MCP servers actually run: Cloudflare, Vercel, AWS, Google Cloud, Render, Railway, Fly.io, Azure and the rest. It also shows how the servers on each host differ.
- **[MCP Framework Picker](https://skills.apievangelist.com/kits/mcp-framework-picker/) ($49).** Which SDKs and frameworks 286 API providers' open-source MCP servers are built with, what they deploy with, and real repositories you can read before you choose.
- **[MCP Platform Benchmark](https://skills.apievangelist.com/kits/mcp-platform-benchmark/) ($99).** If you are thinking about letting Mintlify, Fern, GitBook, Shopify, Wix or WordPress generate your server, this shows how their servers compare with hand-built ones, check by check. It also shows which problems you would not be able to fix yourself.

## If you are buying, or choosing whose servers to trust

- **[MCP Vendor Due Diligence](https://skills.apievangelist.com/kits/mcp-vendor-due-diligence/) ($99).** Everything we observed about a vendor's public MCP server, down to each tool's annotations and check results, plus a live re-check before you sign anything.
- **[MCP Tool Safety Map](https://skills.apievangelist.com/kits/mcp-tool-safety-map/) ($49).** 10,180 public tools that create, change, delete or pay for something, and whether each one tells your agent so. This is the one for deciding what your agents can call without a human approving it.
- **[MCP Coverage by Category](https://skills.apievangelist.com/kits/mcp-coverage-by-category/) ($49).** Which payments, commerce, analytics, fintech and other providers run a hosted MCP server, and whether an agent can get in.
- **[MCP Provider Map](https://skills.apievangelist.com/kits/mcp-provider-map/) ($49).** The roughly 170 companies that add something around an MCP server rather than being one: analytics, payments, auth, gateways, security and more. Each comes with how it attaches and a vendor link behind every verified claim.

## If you want to keep up

- **[MCP Market Pulse](https://skills.apievangelist.com/kits/mcp-market-pulse/) ($19).** The state of the public MCP market, one edition a month. December is the baseline. January will be the first edition that can tell you what moved.

Every one of these comes from the same rule I have tried to follow at APIs.io: measure what is actually published rather than what anyone claims. The sweep runs on the first of each month, and the skills are rebuilt from it, so they will get better as the months stack up.

There are limits, and the skills say so. Hosting is an inference from DNS and response headers. A server that refuses an anonymous handshake tells us how it refuses, not what tools it has. And the tool checks are draft rules that I am working on in the open with the [OpenLint](https://github.com/orgs/openlint/discussions/5) community, so they will change. If you think one of the rules is wrong, I want to hear it there.

If you run one of the platforms in here and want to see how your customers' servers compare, or you want the full data rather than a skill, [get in touch](https://apievangelist.com/contact/).
