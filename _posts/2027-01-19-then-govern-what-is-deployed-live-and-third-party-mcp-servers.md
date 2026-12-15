---
published: true
layout: post
title: 'Then Govern What Is Deployed: Live And Third-Party MCP Servers'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/then-govern-what-is-deployed-live-and-third-party-mcp-servers.png
date: 2027-01-19 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - MCP
  - Security
  - OAuth
  - OpenLint
---

[Last week](https://apievangelist.com/2027/01/12/govern-the-source-not-only-the-generated-mcp-server/) I wrote about governing the OpenAPI, overlays and Arazzo an MCP server is generated from. The source can be perfect and the server can still drift. So the [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/) program also lints what is deployed.

## Lint the live server the way an agent sees it

The live server is linted the same way the APIs.io sweep reads it: one anonymous tool listing, never calling a tool, captured into a document OpenLint can read. Run it after every deploy and on a schedule. Never calling a tool matters. A governance check that triggers a write is not a governance check.

## Three things the source can't tell you

- **Authorization behavior.** In the sweep, 85% of servers that refuse an anonymous client point to their RFC 9728 protected resource metadata, so an agent can work out how to sign in. 238 servers send no challenge at all, and 220 of those were built by hand. A missing `WWW-Authenticate` header is the difference between an agent that can authenticate and one that just fails.
- **Behavioral conformance.** Does a tool marked read-only actually avoid writes? Does a server let out data the policy says it shouldn't? Lint can't prove behavior. It can make the claims explicit, so your tests and your gateway can check them.
- **Third-party servers.** Your teams will want to connect GitHub, Jira and Figma. Lint those servers' tool lists with the same rules before anyone approves them. A curated catalog is an access-control list.

## Make the catalog the gate

The last stage of the [lifecycle](https://governance.apievangelist.com/lifecycle/) is the catalog: nothing enters your registry, MCP catalog or skills marketplace without passing. It is the one place every server, internal or third-party, has to go through, which makes it the cheapest place to apply policy. The runtime drift rules are still in draft, and the site says so.

The [resources](https://governance.apievangelist.com/resources/) page has the MCP auth readiness, tool safety and vendor due diligence guidance, and the free [governance skill](https://governance.apievangelist.com/skill/) will check a live server's tools and authorization metadata for you. Next week: Agent Skills, the surface that executes.
