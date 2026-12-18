---
published: true
layout: post
title: "One MCP Server Per Job Is API Governance Showing Up Where Agents Are"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/one-mcp-server-per-job-is-api-governance-showing-up-where-agents-are.png?v=2
date: 2026-12-17 20:00:00 +0000
author: Kin Lane
tags:
  - MCP
  - Governance
  - Agents
  - Platform Engineering
  - Scopes
---

Port published a post today on [virtual MCP servers for the software factory](https://www.port.io/blog/virtual-mcp-for-software-factory), and it is one of the clearer pieces I have read about where MCP is heading inside the enterprise. Their definition is simple: "A vMCP is a virtual endpoint that exposes only the tools, skills, and data an agent needs for one job." They recommend one per job-to-be-done. A CVE-patching agent gets vulnerability listings, entity lookups, and the ability to open a pull request, but not merge it or deploy a release. An on-call agent gets schedules, metrics, runbooks, and the ability to post a message, but not restart or scale a workload.

I read this and see API governance doing what it has always done, just at a new layer. For fifteen years we have been arguing that you shouldn't hand every consumer the entire surface area of your APIs. You design for the consumer, you scope the access, you publish only what someone needs to get a job done. OAuth scopes, API products, plans, and portals were all ways of slicing a large estate into something a specific person or application could safely use. A virtual MCP server is that same slicing, applied to the tools an agent sees.

## The three problems are the API problems

Port names three reasons not to connect agents straight to a full MCP server: token explosion from long tool lists, excess authority, and tool ambiguity, like "create issue" showing up in both the Linear and Jira servers. None of these are new. Token explosion is the agent version of a bloated, undesigned API that dumps everything into one response. Excess authority is the over-scoped API key we have been warning about forever. Tool ambiguity is what happens when nobody owns naming and descriptions across an estate, which is exactly the job of a style guide and a linter.

What is different is the consumer. A developer reading a bloated API reference gets annoyed. An agent reading a bloated tool list gets confused, spends your money doing it, and picks the wrong tool with confidence. The cost of not doing the governance work goes up when the consumer is an agent.

## Enforced, not suggested

The line I keep coming back to from Port's post is this one: "You can ask an agent in its system prompt to behave, but nothing enforces it." Their virtual tools let you fix argument values, hide arguments, and limit allowed values. Their example is a deploy tool limited to test or staging, where a request for production returns an error and nothing is deployed. They also say "A vMCP never grants access the user does not already have," because every tool runs with the calling user's permissions.

This is the part I want every API provider to hear. A prompt is a hope. A scope, an allowed-values list, and the user's own permissions are a policy. The agentic conversation keeps drifting toward instructions as the control surface, and the work that actually protects you lives in the API layer underneath: the schema, the enum, the scope, the identity. Port putting the guardrails in the tool definition and re-checking them on every call is the right instinct, and it only works because there are well-defined APIs and permissions underneath to enforce against.

## What I'd want to see next

A few things I am watching for as this pattern spreads, whether it comes from Port, gateways, or anyone else building it:

- **Is the per-job definition portable?** A virtual MCP server is a contract: these tools, these descriptions, these constraints. I'd like to see that contract written down as a machine-readable artifact that can be linted, diffed, and reviewed, not only configured in a UI. Overlays on OpenAPI and MCP definitions feel like a natural fit.
- **Can you lint it?** Renamed tools and rewritten descriptions are exactly where drift creeps in. The same rules we run against [APIs, MCP servers, and agent skills](https://governance.apievangelist.com/) should run against these virtual definitions.
- **Does it reach the upstream API?** Every virtual tool is ultimately one or more API operations. If the operations underneath are poorly described, the virtual layer is putting a nice label on a mess. I'd want to know which operations sit behind each job, which is the same question we ask across the more than a million operations indexed on [APIs.io](https://apis.io).

Port also says plainly that "Port is not an AI gateway," and contrasts virtual MCP with centrally owned gateways. I think that distinction matters less than it sounds. Whether it lives in a developer portal, a gateway, or a platform like Port, somebody has to decide what each agent sees and calls, and somebody has to own that decision. That is governance, and it is mostly people work. It is good to see it showing up right where the agents are, one job at a time.
