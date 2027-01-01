---
published: true
layout: post
title: 'Find Where A Company Is Thin Before You Pitch, Partner Or Hire There'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-where-a-company-is-thin-before-you-pitch-partner-or-hire-there.png
date: 2027-01-01
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Company Insights
  - Market Intelligence
  - Enterprise
---

Most of the market intelligence people pass around is about where a company is strong. Its big cloud migration, its data platform, its AI push. That is useful, but when I am deciding whether to pitch a company, partner with it, or go work there, the more useful question is the opposite one. Where is this company thin? Where is it spending almost nothing compared to everyone else? That is where the opportunity, or the risk, lives.

That is the job of `company_gaps` on the API Evangelist MCP server, backed by `GET /insights/company/{slug}/gaps`. It returns a company's weakest investment dimensions, the places where the signal we measure from its job postings and blogs is thinnest compared to its peers. It is a Pro tool, and I want to be straight about what that means for this post: I called it live, it told me I need Pro, and so I am showing you what the free calls around it return and what the Pro call adds on top.

## What I gave it

I used JP Morgan Chase, slug `jp-morgan-chase`. It is the company at the top of our company insights list, so it has the deepest signal of anyone we track, and it is a public company anyone can check me on.

```json
{"slug": "jp-morgan-chase"}
```

## What came back

The Pro call answered honestly:

```text
The company_gaps tool requires the API Evangelist Pro tier.
See https://developer.apievangelist.com/plans/
```

`company_dimensions`, the full 40-dimension profile gaps are computed from, gave the same answer with an `upgrade_required` error and an HTTP 403. So I went to the free calls that set it up. `find_company_insights` lists the 6,573 companies we have insight data on, and JP Morgan Chase leads with a readiness total of 2,667, ahead of Citi at 2,270 and Booz Allen Hamilton at 2,225. Then `get_company_insight`, the free preview for one company:

```json
{
  "slug": "jp-morgan-chase",
  "industry": "Financial Services",
  "sub_sector": "Banking",
  "source": "jobs+blogs",
  "confidence": "high",
  "readiness_total": 2667,
  "top_dimensions": [
    {"key": "data", "score": 273},
    {"key": "cloud", "score": 170},
    {"key": "operations", "score": 165}
  ],
  "sample_gap": {"dimension": "domainSpecialization", "score": 2},
  "quarters": ["q4-2026", "q1-2026"]
}
```

The preview gives you one gap as a sample, and it is a striking one. The biggest bank in our data scores 273 on data and 2 on domain specialization. It spends heavily on general data, cloud and operations, and barely shows up in the signal for domain-specific work.

I didn't want to stop there, because one number on its own can mislead. So I called `insights_dimensions`, the free market-wide view for q4-2026, to see how domain specialization looks for everyone else. It is the thinnest of all 41 dimensions. A total signal of 504 spread across 488 companies, roughly one point per company. Compare data at 52,312 across 1,245 companies, or operations at 36,753.

So here is the honest reading. JP Morgan Chase's score of 2 is low, but it is low on a dimension where almost everyone is low. Part of that gap is about the company, and part of it is about a dimension our sources barely pick up. That is exactly why the Pro tool ranks a company's gaps *relative to its peers* rather than by raw score. A raw sample gap tells you where to look. It doesn't tell you whether a bank is thin there compared to other banks.

While I was reading the dimension list I also noticed we publish one key as `developerExprience`, missing an "e". It is a typo in our own taxonomy, it is in the live API, and I'll fix it. But anyone matching on that key today needs to know it is spelled that way.

## What that makes possible

- **Pitch where the budget isn't yet.** If you sell API tooling, the strong dimensions tell you who already has a vendor. The thin ones, measured against peers, tell you where a company might be looking.
- **Partner with your eyes open.** Before integrating with a company, know which capabilities it is underinvesting in, so you don't build on the part of its platform that is likely to go quiet.
- **Read a job offer differently.** If you are weighing a role, the gaps show you where you would be building from scratch and where you would be joining a mature team.
- **Give an agent a target list.** An agent can call `find_company_insights` to narrow to an industry, then `company_gaps` on each company to find the ones thin in the capability you sell, and hand back a short list with reasons.

## Try it

`company_gaps` is a **Pro** tool. The preview (`get_company_insight`) and the market-wide views (`find_company_insights`, `insights_dimensions`) are free.

- MCP server: `https://mcp.apievangelist.com/mcp`, tool `company_gaps` (it is also on the lighter insights toolset at `https://mcp.apievangelist.com/mcp/insights`)
- REST:

```sh
curl -H "Authorization: Bearer $AE_API_KEY" \
  https://api.apievangelist.com/v1/insights/company/jp-morgan-chase/gaps
```

- Reference: [developer.apievangelist.com/api](https://developer.apievangelist.com/api)
- MCP docs: [developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server)
- Plans: [developer.apievangelist.com/plans](https://developer.apievangelist.com/plans/)

Start with the free preview on a company you care about. If the sample gap surprises you, that is the moment the peer-relative view is worth having.
