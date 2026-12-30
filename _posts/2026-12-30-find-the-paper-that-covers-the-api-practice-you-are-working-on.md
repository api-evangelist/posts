---
published: true
layout: post
title: 'Find The Paper That Covers The API Practice You Are Working On'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-the-paper-that-covers-the-api-practice-you-are-working-on.png
date: 2026-12-30
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Papers
  - API Governance
  - Agents
---

When someone asks me how to get started with API governance, or what it takes to publish an MCP server, I usually don't want to answer in a chat window. I want to hand them the thing I already wrote, the version where I sat down and worked the practice from start to finish. Those are my papers: single-PDF deep dives on one practice, each with an outline. The problem is that nobody, including the agents people now ask first, knows which paper covers what. So today's tool is `find_papers` on the API Evangelist MCP server, backed by `GET /papers` on the API Evangelist API. It searches the papers and hands back titles, summaries, tags and outlines you can act on.

## What I gave it

I ran it four ways against the live server, all with no key, because it's a free read-only tool.

1. A free-text search, the way most people will use it: `{"q": "governance", "limit": 5, "fields": ["slug","title","url","tags","date"]}`, plus page two of the same search.
2. A tag filter, the way I assumed an agent would use it: `{"tags": ["agents"], "sort": "date", "limit": 5}`.
3. The same tag filter using the tag's slug: `{"tags": ["agentic-apis"], "limit": 10}`.
4. One full record with no `fields` filter, to see everything a single paper carries: `{"limit": 1}`.

## What came back

The governance search found 10 papers across two pages. Here is page one, trimmed to the parts that matter:

```json
{"meta": {"total": 10, "page": 1, "limit": 5, "pages": 2},
 "data": [
  {"title": "Making API Governance Conversational", "tags": ["Governance"]},
  {"title": "The Fundamentals of API Governance", "tags": ["Governance"]},
  {"title": "Explicit Agent Boundaries", "tags": ["Governance"]},
  {"title": "The Fundamentals of API Reusability", "tags": ["Governance"]},
  {"title": "The Fundamentals of API Discovery", "tags": ["Discovery"]}
 ]}
```

Page two came back with The Agent-Era API Standards Onramp, The Fundamentals of the API Lifecycle, Publishing a Public MCP Server, Change on the Agent Surface and The Fundamentals of Context Engineering. That's the useful part of free text: it searches the body, not just the tag. Only four of the ten papers are tagged Governance, but the other six all deal with governance somewhere inside, and ranking puts the four tagged ones first. If you're building a reading list on governance, the paper about versioning MCP tools belongs on it, and a tag filter alone would have missed it.

Then the surprise. The tag filter `["agents"]` came back with `"total": 0`. Nothing. That isn't because I have no papers about agents. I have four, tagged "Agentic APIs." Running the same filter with the slug `agentic-apis` returned all four: Change on the Agent Surface, Publishing a Public MCP Server, The Agent-Era API Standards Onramp and The Fundamentals of Context Engineering. The schema says plainly that `tags` takes tag slugs, so the tool did what it promised. But an empty result reads as "there's nothing here," and an agent guessing at a tag name will believe it and move on. I would rather the tool said "no tag called agents, did you mean agentic-apis." Until it does, the habit is simple: start with `q`, and only filter on tags you've seen come back in a result.

The full record shows what a paper gives an agent to work with. Change on the Agent Surface came back with a summary, a tagline ("Governing versioning, breaking changes, and deprecation for the MCP tools an agent binds to"), its length (~16 pages), version 1.0, updated August 2026, a cover image, and a ten-item outline running from "The three layers, and what governs each" through "The practice — eight rules for the agent surface" to the appendices on evidence and sources. That outline is the part I care about. It lets an agent answer "is this the paper I need?" without opening the PDF.

Asking for everything with `limit: 25` showed the whole shelf: 21 papers, spread across Governance, Agentic APIs, Developer Experience, Discovery, Pricing, Evangelism, API Lifecycle, Operations and Small Business. Every one currently sits in the same area, Fundamentals, so `area` doesn't tell you much yet.

## What that makes possible

- **Answer a "how do I start" question with the long version.** An agent asked about API governance can search, read the outlines, and recommend The Fundamentals of API Governance for the basics and Making API Governance Conversational for the next step, with links, instead of making up a summary.
- **Build a reading list that crosses tags.** Free-text search pulled six papers into a governance list that the tag alone left out. That's a better onboarding packet for a new platform team than any single category.
- **Keep responses small.** The `fields` argument let me ask for just slug, title, URL and tags, so a list of papers costs an agent a few hundred tokens rather than ten full outlines.
- **Point at the outline, not the whole document.** Because every record carries its outline, an agent can send someone to the right section, like the eight rules in Change on the Agent Surface, rather than to page one.

## Try it

`find_papers` is free. Connect any MCP client to `https://mcp.apievangelist.com/mcp` (or the lighter research toolset at `https://mcp.apievangelist.com/mcp/research`) and call `find_papers`. The same search over REST:

```sh
curl -s "https://api.apievangelist.com/v1/papers?q=governance&limit=5"
```

The operation is in the [API reference](https://developer.apievangelist.com/api), and the [MCP server docs](https://developer.apievangelist.com/mcp-server) cover connecting a client. The papers themselves are at [papers.apievangelist.com](https://papers.apievangelist.com/). If you're looking for one about a practice I haven't covered, tell me. That's how the next one gets written.
