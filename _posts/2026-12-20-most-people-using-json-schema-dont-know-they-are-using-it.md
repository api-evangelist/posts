---
published: true
layout: post
title: "Most People Using JSON Schema Don't Know They Are Using It"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/most-people-using-json-schema-dont-know-they-are-using-it.png
date: 2026-12-20 16:00:00 +0000
author: Kin Lane
tags:
  - JSON Schema
  - Schema
  - Standards
  - OpenAPI
  - Governance
---
I've been using [JSON Schema](https://standards.apievangelist.com/store/json-schema/) for well over a decade, through most of its drafts. The most consistent thing I've learned in that time is that the majority of people using it have no idea they are. My rough estimate, from years of inventorying schemas inside companies, is around 90 percent. They think they're writing a config file for their validator, their gateway, their form library or their editor. They're writing JSON Schema.

## Where it hides

Once you start looking, it's everywhere:

- **In every OpenAPI document.** The schemas section of an OpenAPI description is JSON Schema. Every team publishing OpenAPI is publishing JSON Schema, whether they know it or not.
- **In AsyncAPI, MCP and agent protocols.** Message payloads, tool inputs and tool outputs are described with it.
- **In validation libraries,** where it gets treated as the library's configuration format rather than a standard.
- **In editors and build tools.** The autocomplete you get in your IDE for a config file comes from a JSON Schema someone published.
- **In science and government.** I regularly run into academic and public-sector groups that have modeled a whole domain, genomics, environmental data, in JSON Schema, and want to know how to share it.

The [APIs.io](https://apis.io) catalog holds 212,164 JSON Schemas right now. Almost all of them were extracted from or derived from OpenAPI documents. Very few were published by their owners as schemas in their own right, with a stable `$id`, versioning and a license. They exist, but as a side effect.

## What I learned inventorying them

Years ago I spent a year at a company that runs data centers, taking their XML schemas and building an inventory of JSON Schemas from them, with a story for each one: why does this property exist? What is it for? Who depends on it? That exercise taught me more about the company than any architecture diagram. It also taught me how little of that knowledge lived anywhere a person could find it. The schemas were the most precise description of the business the company had, and they were treated as plumbing.

I saw the same thing again at Postman, at much larger scale. JSON Schema is part of every software development lifecycle I've looked at, in every enterprise, and almost nobody governs it as a thing. They govern the APIs, maybe. The schemas come along for the ride.

## Why the invisibility is a problem

When people don't know they're using a standard, a few things happen:

- **Nobody tracks versions.** Different tools in the same pipeline quietly implement different drafts, and the differences only show up as bugs.
- **Nobody reuses anything.** Every team writes its own address, money, date range and pagination schema, because it doesn't occur to them that these are shareable.
- **Nobody invests.** It's hard to get companies to fund or staff a standard they don't think they depend on. That has made the specification's own governance harder than it should be for something this widely used.
- **Agents inherit the mess.** Agents depend on schemas to know what to send and what came back. Inconsistent, unversioned, unlabelled schemas are exactly what makes [an agent guess](https://apievangelist.com/2026/12/11/most-mcp-tools-never-say-what-they-return/).

## Making it visible

The fix starts with naming it. If your team publishes OpenAPI, you publish JSON Schema: give those schemas `$id`s, say which draft you use, and treat them as an artifact you govern. If you write a schema other people should use, publish it somewhere it can be found and referenced on its own. The new [Schemas.pub](https://apievangelist.com/2026/12/11/schemas-pub-is-a-public-registry-for-the-schemas-we-actually-use/) registry is one good place. And if your organization depends on JSON Schema, which it almost certainly does, get involved in the specification's work through the [JSON Schema community](https://json-schema.org) and its standards effort.

I'll keep doing my part from the street: cataloguing the schemas and the tools, and pointing out which ones are essential and which ones nobody uses. The first step is just getting people to see the standard that's already in front of them.
