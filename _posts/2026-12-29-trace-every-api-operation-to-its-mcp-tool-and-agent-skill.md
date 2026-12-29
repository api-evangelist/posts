---
published: true
layout: post
title: 'Trace Every API Operation To Its MCP Tool And Agent Skill'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/trace-every-api-operation-to-its-mcp-tool-and-agent-skill.png
date: 2026-12-29
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - APIs.json
  - Agent Skills
  - Developer Experience
---

Most teams I talk to now have three surfaces for the same capability. There's the REST API, an MCP server wrapping some of it, and a pile of Agent Skills telling an agent how to use some of that. What nobody can easily answer is which operations make it all the way through: API to MCP tool to skill. Which ones does an agent actually reach, and which stop at the REST layer where only a human with docs will find them?

That's the job `map_api_experience` does. Behind it is the `POST /discovery/experience` operation on the API Evangelist API. You hand it an APIs.json and it maps each REST operation to its MCP tool and Agent Skill. You get back a coverage scorecard split into free and paid, and an SVG flow map of the chain. It's a Pro capability. I'll be straight about what that meant for today's post.

## What I gave it

I used our own house. The input is the live [APIs.io APIs.json](https://apis.io/apis.json), the index describing every API behind the APIs.io catalog. I called the tool with `{"url": "https://apis.io/apis.json"}`.

The response was the Pro gate. That's the honest result on a free key:

```
The map_api_experience tool requires the API Evangelist Pro tier.
See https://developer.apievangelist.com/plans/
```

I'm not going to fake a scorecard. What I can do is show the free first step and read the raw material the map is built from, because that turned out to be the story.

## What came back

The free setup step is `detect_format`, to confirm the document is something the governance layer understands. I passed it the APIs.json body. My first attempt passed a `url`, and it came back `400 Missing required field: document`, so this tool wants the content inline.

```json
{
  "format": "apis-json",
  "version": "0.23",
  "catalogRules": 106,
  "builtinRuleset": null,
  "profiles": []
}
```

So it's recognized as APIs.json 0.23, and 106 catalog rules apply to it. Then I counted the property types the APIs.json declares on each of its 21 APIs, which is exactly what the experience map walks:

```
OpenAPI          21 of 21 APIs
MCPServerCard    11 of 21 APIs
AgentSkills      22 entries, 2 each on those same 11 APIs
```

Every API declares an OpenAPI. Only eleven declare an MCP server card and skills: Areas, Artifact Types, Industries, Insights, Providers, Ratings, Regions, Search, Synthesis, Tags and APIs. The other ten have an OpenAPI and nothing on the agent side of the chain: Submit, Cohorts, Editorial, Export, Resolve & Enrich, Saved Workspace, Venture Capital, Provider Control, Watches and Prices.

Here's the part that stings. The APIs.io MCP server really does expose tools for most of those ten. There are cohort tools, watch tools, the export dataset tool, resolve and enrich, saved searches and prices, 163 tools in all. The capability is there. The machine-readable index just doesn't say so. If the experience map reads this file, it'll report about half the estate as stopping at REST. It'll be right about the index and wrong about reality. That's our own APIs.json lagging our own MCP server, and I'd rather find that in a blog post than have an agent find it for us.

## What that makes possible

- **See where agents fall off.** The map shows, operation by operation, where the API to MCP to skill chain breaks. That's the to-do list for agent readiness, ranked by what's missing.
- **Keep the index honest.** Running it after every release catches the gap I just found by hand: tools that exist but aren't declared, so discovery can't see them.
- **Price the agent surface.** The free/paid split tells you whether the operations agents can reach are the ones you meant to give away or the ones you meant to charge for.
- **Show it to leadership.** The SVG flow map is a picture of your API experience you can put in front of people who'll never read an OpenAPI.

## Try it

`map_api_experience` is a **Pro** tool on the MCP server at `https://mcp.apievangelist.com/mcp` (also in the governance toolset at `https://mcp.apievangelist.com/mcp/governance`). Over REST:

```sh
curl -X POST https://api.apievangelist.com/v1/discovery/experience \
  -H "Authorization: Bearer $AE_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://apis.io/apis.json"}'
```

The setup step, `detect_format`, is free. See the [API reference](https://developer.apievangelist.com/governance-api), the [MCP server docs](https://developer.apievangelist.com/mcp-server), and the [plans page](https://developer.apievangelist.com/plans/) for Pro access. Meanwhile I've got ten APIs.json entries to go fix.
