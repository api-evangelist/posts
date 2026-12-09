---
published: true
layout: post
title: 'Pull One Company''s Technology Profile Before You Walk Into The Meeting'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-one-companys-technology-profile-before-you-walk-into-the-meeting.png
date: 2026-12-09
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Insights
  - Enterprise
  - Banking
---

Before I sit down with a bank, an insurer or a defense contractor I want to know where their technology effort is actually going. Not what their press releases say, but what they are hiring for and writing about. I have spent years doing that by hand, reading job boards and engineering blogs. The `get_company_insight` tool on the API Evangelist MCP server does it for one company in a single call, and it sits behind one REST operation, `GET /insights/company/{slug}`.

It is the drill-down companion to `insights_dimensions`, which I wrote about [last week](https://apievangelist.com/2026/12/02/see-where-companies-are-actually-putting-their-technology-effort/). That one shows the whole market. This one shows one company.

## What I gave it

You need a company slug, and the place to get one is `find_company_insights`. I called it first, and it came back with 6,573 companies in the insights index, sorted by readiness. The top of that list is JP Morgan Chase at 2,667, then Citi at 2,270, Booz Allen Hamilton at 2,225, UnitedHealth Group at 2,202 and Leidos at 2,190.

So I asked for the top two, both banks, so I could compare them:

```json
{ "slug": "jp-morgan-chase" }
{ "slug": "citi" }
```

## What came back

Here is the JP Morgan Chase response, trimmed of the upgrade note:

```json
{
  "slug": "jp-morgan-chase",
  "name": "JP Morgan Chase",
  "industry": "Financial Services",
  "sub_sector": "Banking",
  "source": "jobs+blogs",
  "confidence": "high",
  "readiness_total": 2667,
  "top_dimensions": [
    { "key": "data", "score": 273 },
    { "key": "cloud", "score": 170 },
    { "key": "operations", "score": 165 }
  ],
  "sample_gap": { "dimension": "domainSpecialization", "score": 2 },
  "quarters": ["q4-2026", "q1-2026"]
}
```

And Citi:

```json
{
  "source": "jobs",
  "confidence": "high",
  "readiness_total": 2270,
  "top_dimensions": [
    { "key": "data", "score": 229 },
    { "key": "operations", "score": 144 },
    { "key": "governance", "score": 130 }
  ],
  "sample_gap": { "dimension": "domainSpecialization", "score": 1 }
}
```

The two biggest banks in the index lead with the same thing. Data is the top dimension for both, by a long way. After that they split. JP Morgan's second dimension is cloud. Citi's third is governance, which doesn't make JP Morgan's top three at all. If I am going into Citi with an API governance conversation, that's a good sign. If I am going into JP Morgan, I'd lead with data and cloud.

The `source` field matters too. JP Morgan's profile is built from jobs and blogs. Citi's is built from jobs alone. Both are labeled high confidence, but one of them is listening to a single channel, and I would weigh that when reading it.

The surprising part is the `sample_gap`. Both banks score almost nothing on `domainSpecialization`, 2 and 1. I'd question that before believing it. Banks are about as domain-specialized as companies get. My read is that the dimension measures something narrower than its name suggests, or the job and blog signal doesn't pick up banking-specific language as specialization. It's an honest result, but I'm not going to tell a bank it lacks domain expertise because of it. That's a dimension we need to look at.

This is the free preview, and it says so: "Preview is deliberately thin." You get the total, the top three dimensions, one gap and the list of quarters with data. The full profile is a Pro capability. It returns all 40 dimensions with the evidence behind each one, the adopted stack, the per-quarter history behind that `quarters` list, the gaps and provider matches. I didn't call it with a Pro key for this post, so I'm not going to describe numbers I didn't see.

## What that makes possible

- **Meeting prep in one call.** An account team, a developer relations lead or a consultant can see where a company's effort is going before a first conversation, and open with the thing they're already investing in.
- **Side-by-side comparisons of peers.** Two calls gave me a clean read on how JP Morgan and Citi differ: cloud for one, governance for the other. Run it across a sector and you have a shortlist.
- **An agent that qualifies accounts.** The response is small, structured and read-only, so an agent can call `find_company_insights` to get slugs, then `get_company_insight` on each, and rank them by the dimension you care about.
- **A known place to check claims.** When a score looks wrong, like the domain specialization gap here, you have the dimension name and the source to question, not a black box.

## Try it

The tool is `get_company_insight` on the MCP server at `https://mcp.apievangelist.com/mcp`, or on the lighter insights toolset at `https://mcp.apievangelist.com/mcp/insights`. The REST call is:

```sh
curl https://api.apievangelist.com/v1/insights/company/jp-morgan-chase
```

The preview is free. The full 40-dimension profile with stack, history, gaps and matches is Pro, see the [plans](https://developer.apievangelist.com/plans/). The [API reference](https://developer.apievangelist.com/api), the [MCP server docs](https://developer.apievangelist.com/mcp-server) and [getting started](https://developer.apievangelist.com/getting-started) cover the rest. If you want the peers for a company you just looked at, `company_peers` is the next call.
