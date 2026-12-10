---
published: true
layout: post
title: 'Schemas.pub Is A Public Registry For The Schemas We Actually Use'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/schemas-pub-is-a-public-registry-for-the-schemas-we-actually-use.png
date: 2026-12-11 16:00:00 +0000
author: Kin Lane
tags:
  - JSON Schema
  - Schema
  - Standards
  - Discovery
  - Data Portability
---
I spend a lot of my time finding schemas. There are more than 200,000 JSON Schemas indexed in [APIs.io](https://apis.io) right now. Most of them were written by one company, for one API, and published nowhere except inside an OpenAPI document. So I was glad to see [Schemas.pub](https://schemas.pub/about), a public schema registry from the [Data Transfer Initiative](https://dtinit.org), because it takes on the question I keep running into: where do you put a schema you want other people to use?

## The question on the About page

The [About page](https://schemas.pub/about) starts from a history lesson. The data we exchange most reliably on the internet is calendar items, tasks and contacts. The calendar and contact standards were written in 1998, in their own data format, and the consensus process took years. Since then JSON, XML, JSON Schema and XSD have made it far easier to say what a consumer of a file expects. So the page asks the obvious question:

> Why have better data formats and schema languages not made it easier to define a standard? Why do we have no widely interoperable standard for "an online photo album" or "a restaurant reservation"?

Its answer is one I agree with. Modern tooling has encouraged "unilateral" data definitions: "Web APIs with schemas defined unilaterally by the host of that API." Every photo service and every restaurant platform has its own shape for the same thing, and the people integrating with them translate it into their own format, "sometimes aided by schema definitions and sometimes not."

That is the API economy as it actually exists. It is what I see in the catalog every day.

## What the registry does

Schemas.pub does not try to make one schema for each thing. That is the [schema.org](https://standards.apievangelist.com/store/schema-org/) approach, and it works well for search. Schemas.pub lets organizations "publish schemas that have some real thought behind them," next to tools for using them, plus reputational markers showing which schemas have implementations, interoperability, open licenses or standards governance. In practice it:

- **Links to and indexes schemas** from open-source projects, standards organizations, consortiums and commercial organizations.
- **Filters by schema language and by documentation.** You can narrow to JSON or XML, and to schemas documented in an RFC or by the W3C.
- **Registers persistent schema IDs.** IDs beginning with `https://id.schemas.pub` can be used in a JSON Schema `$id`, through an organizational membership.
- **Has an API and an MCP server,** linked from the footer.

The listings show the range. There are the Data Transfer Initiative's own portability formats: the [Data Transfer Project](https://dtinit.org) generic schema, a Personal Data Portability Archive format for mail, contacts, calendars, tasks and notes, and a format for exporting your AI conversation history. Then there are unofficial JSON Schemas for ActivityPub, the ATProto community lexicons and the W3C Data Privacy Vocabulary; W3C XML formats like InkML and EmotionML; the MCP Registry server schema; an AGENTS.md representation; the RERO library system's data model; and [APIs.json](https://apisjson.org). Several are honestly labelled "unofficial," which is exactly the kind of thing a registry should tell you.

## Why this matters to me

Most of the JSON Schema in the world is invisible. People use it as a configuration file for their validator or their gateway, and they never think of it as a contract someone else could adopt. The schemas that should be shared end up buried in one API's documentation, and the next team designing a photo album or a reservation starts from scratch.

A registry like this gives those schemas somewhere to live that is not a single API's documentation and is not a standards body. That middle ground is what has been missing. Standards bodies are the wrong place to standardize most schemas, and an individual API is the wrong place to share one. The way a schema becomes a de facto standard is that people find it, use it, and can see who else uses it. Reputation is how that happens, and the About page puts reputation front and center.

It matters even more for agents. Everything I am building is about validating what automation does, deterministically, against a contract. That needs schemas you can resolve by a stable ID and trust because you can see where they came from. Persistent IDs plus reputational markers are a good start on both.

## What to keep in mind

The site calls itself a pilot and says it is still being built "as we learn about what's most useful to publishers of schemas as well as implementers searching for solid information." Many listings are curated by the site's admin account rather than published by the schemas' owners. That is how you bootstrap a registry, but it means the reputational markers matter more than the listing itself. Whether it becomes the place organizations publish to depends on organizations actually publishing there.

If you maintain a schema you want other people to use, [register it](https://schemas.pub/about). If you maintain an API, look at whether the shapes in your OpenAPI are really yours alone, or are something an industry could share. I'll be cross-referencing what is in Schemas.pub with what I find across APIs.io, because the street and the registry should be able to see each other.
