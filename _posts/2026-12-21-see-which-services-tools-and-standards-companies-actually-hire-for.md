---
published: true
layout: post
title: 'See Which Services, Tools And Standards Companies Actually Hire For'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/see-which-services-tools-and-standards-companies-actually-hire-for.png
date: 2026-12-21
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Market Research
  - API Standards
---

If you sell an API, build tooling, or push a standard, you eventually have to answer a blunt question: how many companies actually use this thing? Not how many stars it has, or how many people clapped at a conference talk, but how many companies need it badly enough to write it into a job posting or a press release. I built the `find_entities` tool to answer that. It sits behind `GET /insights/entities` on the API Evangelist API, and it gives you the demand-side catalog: every service, tool and standard we measure companies against, ranked by how many companies carry it.

It is the left-hand side of what I call the inversion. Most of my insights tools start with a company and tell you what it uses. This one starts with the thing and tells you how far it reaches. You pick an entity here, and the next tool, `entity_demand`, tells you who.

## What I gave it

I called it live three ways this morning, all free:

- `{"kind": "standard", "limit": 15}`, the top standards by reach.
- `{"kind": "service", "limit": 10}`, the top services.
- `{"q": "openapi"}`, a substring search across every kind, to see where my own corner of the world lands.

## What came back

Every response opens with a `basis` block, and I want to start there because it is the most honest part of the tool. This quarter (q4-2026) the corpus is jobs and press for 6,573 companies, 1,366 of which have extracted dimensions. Each company record carries only its top 25 services, tools and standards, so the counts are a floor, not a census. The provider and blog corpus extraction is still pending. Read every number below with that in mind.

The standards list holds 532 entries. Here is the top of it:

```
standard              companies  named  ring
SQL                        1371   1186  Optimizing
HTTP                       1192   1007  Optimizing
HTML                       1134    902  Optimizing
DevOps                     1032    881  Optimizing
JSON                       1022    779  Optimizing
SecOps                      937    657  Optimizing
Agile                       931    869  Optimizing
Agile Methodology           931    861  Optimizing
IAM                         832    605  Optimizing
ISO                         808    641  Optimizing
PDF                         769    601  Established
OAuth                       688    422  Established
```

The services list holds 620 entries, led by Google (1,993 companies), Microsoft (1,807), Amazon Web Services (1,560), GitHub (1,544) and Claude (1,490). Claude sitting fifth, ahead of Microsoft .NET (1,438) and ChatGPT (1,057), is the line I would have bet against a year ago.

The OpenAPI search returned five entities:

```
kind      name                  companies  named
standard  OpenAPI                     290    167
standard  OpenAPI Overlays            149     95
service   OpenAPI Generator             2      2
tool      OpenAPI Generator             2      2
tool      openapi-overlays-js           1      1
```

Now the things I have to say out loud. "Agile" and "Agile Methodology" are clearly the same thing, both counted at 931 companies, and they take two slots in the top ten. "DevOps" and "SecOps" are counted as standards, which is a generous definition of a standard. OpenAPI Generator shows up twice, once as a service and once as a tool. And OpenAPI Overlays at 149 companies makes me suspicious: Overlays is a young specification, and only one company names any overlay tooling. I suspect the matcher is catching "OpenAPI" plus "overlay" in nearby text rather than real adoption. The ranking is useful, but the taxonomy under it still needs cleaning, and I would rather you hear that from me.

The other number worth noticing is the gap between `company_count` and `named_company_count`. OAuth reaches 688 companies, but only 422 of them can be named. That gap is the floor problem in action, and it tells you how much of a list `entity_demand` will actually be able to show you.

## What that makes possible

- **Size a market before you build for it.** OpenAPI at 290 companies against JSON at 1,022 tells a tooling vendor how far a spec-first pitch travels compared to a plain-data one.
- **Track a standard over time.** Every entity carries a `radar_ring` (Initial, Established, Optimizing). Run the same query each quarter and watch OAuth move, or watch OpenAPI Overlays either hold or turn out to be noise.
- **Give an agent a vocabulary.** An agent doing competitive research can call `find_entities` with a `q` to resolve "Swagger" or "overlays" to a canonical slug before it asks anything else, instead of guessing names.
- **Hand off to the who.** Take a slug like `openapi` and pass it to `entity_demand` to get the companies behind the count.

## Try it

It is free. On MCP, connect to `https://mcp.apievangelist.com/mcp` (or the lighter `https://mcp.apievangelist.com/mcp/insights`) and call `find_entities`. Over REST:

```sh
curl "https://api.apievangelist.com/v1/insights/entities?kind=standard&limit=15"
```

The operation reference is at [developer.apievangelist.com/api](https://developer.apievangelist.com/api), the MCP server docs are at [developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server), and you can see what is free and what is Pro on the [plans page](https://developer.apievangelist.com/plans/). If you see an entity that is miscounted or duplicated, like my Agile twins, tell me. That feedback is how this catalog gets cleaner every quarter.
