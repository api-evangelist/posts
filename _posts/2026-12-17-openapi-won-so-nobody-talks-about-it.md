---
published: true
layout: post
title: 'OpenAPI Won, So Nobody Talks About It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/openapi-won-so-nobody-talks-about-it.png
date: 2026-12-17 17:00:00 +0000
author: Kin Lane
tags:
  - OpenAPI
  - MCP
  - Insights
  - Definitions
  - Agents
---

I spent fifteen years arguing for API definitions, so this one is hard for me to write. Over
the fall, OpenAPI quietly dropped out of the conversation. Fewer API providers wrote about it,
it barely registers in job postings, and the agent stack now gets the attention. But when I
check what providers actually publish, OpenAPI is everywhere. It didn't lose. It won, and the
reward for winning is that nobody talks about you anymore.

## What providers actually publish

I went to the source: the OpenAPI or Swagger file that each provider in the [APIs.io](https://apis.io) catalog
links to, fetched from the provider itself rather than from our copy. For the 416 providers
where I could read a version:

| version | providers | share |
|---|---:|---:|
| OpenAPI 3.1 | 229 | 55.0% |
| OpenAPI 3.0 | 142 | 34.1% |
| Swagger 2.0 | 40 | 9.6% |
| OpenAPI 3.2 | 5 | 1.2% |

Nine in ten publish OpenAPI 3.x, and most of them are on 3.1. Swagger 2.0 is down to a tail of
older APIs. Treat that as a floor: providers who link their spec skew toward the well-kept ones.

## What people are saying about it

- **Provider blogs:** of the 5,524 providers that blogged in both Q3 and Q4, the number
  mentioning [OpenAPI](https://apis.io/tags/openapi/) fell from **51 to 30**. Over the same period, [MCP](https://apis.io/tags/mcp/) went from 662 to 750.
- **Job postings:** in Q4, **11.1%** of the companies I track named OpenAPI in a posting,
  while **15.4% named MCP**. A protocol that is about a year and a half old is now in more
  job postings than the specification it mostly sits on top of.
- **Swagger** as a word is fading from hiring (9.5% → 8.4% of the stable cohort). In a job
  posting that usually means the tooling (Swagger UI), not the 2.0 format. The brand is
  leaving the conversation along with the spec version.

## Why this matters

Of the 9,468 providers in the APIs.io catalog running a real MCP server, half (4,739) also
have an OpenAPI describing the API underneath it. So the agent layer everyone is hiring for
largely runs on the API contract nobody is writing about. But only about one tool in five
(6,722 of 32,834) lines up by name with an operation in that spec. Most servers were designed
on their own, not generated from the definition, which means two descriptions of the same API
now drift independently. When I ingest providers' specs into the catalog, the pipeline
upgrades almost all of them to 3.2 because what's published upstream lags behind. Definitions are
assumed to be there, and assumed definitions drift.

So my takeaway isn't "OpenAPI is fading." It's that OpenAPI has become infrastructure, and
infrastructure only gets attention when it breaks. If you're building MCP servers or agent
skills this quarter, the most useful thing you can do is the boring thing: keep the OpenAPI
current, because your agents are reading it even if your blog isn't.
