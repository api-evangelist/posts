---
published: true
layout: post
title: 'Programmable Access: Discovery, An Agent Has To Find The Front Door First'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-discovery-an-agent-has-to-find-the-front-door-first.png
date: 2026-12-16 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - Discovery
  - Agents
  - Well-Known
  - APIs.io
---

Most APIs are programmable once you are in. Getting in is a different story. I have pulled together a map of where that friction lives, [Programmable Access](https://programmable-access.apievangelist.com/), which breaks the journey from "this API exists" to "my agent is calling it" into eight areas: discovery, onboarding, authentication, authorization, keys, payment, terms and limits. Over the next two weeks I am going to walk through each one. This is the first.

## Three questions before anything else

[Discovery](https://programmable-access.apievangelist.com/discovery/) comes first because everything after it depends on it. Before an agent can sign up or sign in, it has to answer three questions without a person reading the docs:

- **Does this API exist, and what does it do?** That is OpenAPI, APIs.json, `/.well-known/api-catalog` (RFC 9727), llms.txt, agent cards and MCP registries.
- **How do I get access?** That is an onboarding descriptor: self-serve or approval, what it costs, which terms apply, and whether there is a sandbox. 49 providers on APIs.io publish one, among them Oracle, SAP, MuleSoft, Webex, Splunk and IBM API Connect.
- **How do I authenticate?** That is an accurate OpenAPI security scheme, a `WWW-Authenticate` challenge on a 401, Protected Resource Metadata (RFC 9728) and authorization server metadata (RFC 8414).

An agent that can't find a machine-readable answer to any one of those stops and asks a person.

## The standards exist, adoption is thin

None of this needs inventing. RFC 8615 gave us `/.well-known/` years ago. API catalogs, protected resource metadata and authorization server metadata are all RFCs. MCP authorization requires protected resource metadata. What is missing is providers publishing them, and publishing them correctly. Most of the agent cards published so far aren't valid A2A, and a security scheme that points at the wrong token URL is worse than none at all.

The good news is that discovery is the cheapest area to fix. It is mostly publishing what you already have, in the places agents look first.

## Explore the map

The [discovery page](https://programmable-access.apievangelist.com/discovery/) has 17 terms, the standards, and the providers, tools and stories behind each one. The [vocabulary](https://programmable-access.apievangelist.com/vocabulary/) has all 149 terms across the eight areas, and the [landscape](https://programmable-access.apievangelist.com/landscape/) has the 264 entries we have found so far. Every entry links to where we found it.

This is a working document. If you know of an API, MCP server, skill, tool or standard that removes a person from discovery, onboarding, authentication or key management, tell me and it goes on the map. Next up is onboarding, the front door most providers still keep in a dashboard.
