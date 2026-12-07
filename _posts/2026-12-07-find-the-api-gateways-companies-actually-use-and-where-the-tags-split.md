---
published: true
layout: post
title: 'Find The API Gateways Companies Actually Use, And Where The Tags Split'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-the-api-gateways-companies-actually-use-and-where-the-tags-split.png
date: 2026-12-07
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Gateways
  - Solutions
  - Tooling
---

When someone asks me which API gateway they should look at, the honest first answer is "which ones are the companies like you actually running?" That is a different question from "which gateways exist," and it is one I have been tracking for years in the API Evangelist solutions registry, 742 third-party API services and tools, from gateways and portals to testing and monitoring, each one counted against the companies we profile. Today's tool puts that registry in reach of an agent or a script: `find_solutions` on the API Evangelist MCP server, which is the `GET /solutions` operation on the API Evangelist API.

I went looking for API gateways with it, and the result told me two things. One is useful to you. The other is a mess in my own data that I need to clean up.

## What I gave it

No private input here, just the public registry, which you can browse at [solutions.apievangelist.com](https://solutions.apievangelist.com). I called it four ways:

1. Free text: `{"q": "api gateway", "limit": 10}`
2. No arguments at all, `{"limit": 3}`, to see the default shape of a record.
3. A single tag: `{"tags": ["gateways"], "limit": 100}`, then the same with `["api-gateway"]`.
4. Every gateway-ish tag at once: `{"tags": ["gateways", "api-gateway", "api-gateways", "gateway"], "limit": 100}`.

I used `fields` on the tag calls to keep the records down to slug, title, tags and `companyCount`.

## What came back

The free text search was the first lesson. "api gateway" matched **417 of the 742** solutions. Free text runs over the title, summary, tags and body, and "api" appears in almost everything in a registry of API tooling, so a two-word query is closer to browsing than searching. The top ten were sensible (Spring Cloud Gateway, Amazon API Gateway, kgateway, Apigee, Apinizer, APIIDA, Apache APISIX, Azure API Management, NGINX, Ambassador), but you are not going to walk 42 pages.

The default call shows what each record carries, and the field that matters is `companyCount`:

```json
{"meta": {"total": 742, "page": 1, "limit": 3, "pages": 248},
 "data": [
  {"slug": "activepieces", "title": "Activepieces", "companyCount": 0,
   "tags": ["Workflows"], "website": "https://www.activepieces.com"},
  {"slug": "adobe", "title": "Adobe", "companyCount": 401, ...},
  {"slug": "adobe-acrobat", "title": "Adobe Acrobat", "companyCount": 112, ...}
 ]}
```

Tags are where it gets precise, and where it gets embarrassing. The `gateways` tag returned 38 solutions. The `api-gateway` tag returned 3. Sorting each by `companyCount`:

```text
gateways (38)                      api-gateway (3)
  34  Broadcom                       309  Ambassador
  33  Vercel                         138  Kong
  31  Azure API Management            62  Apigee
  19  Orbital
  12  LiteLLM
   9  OpenRouter
   6  Axway, SAP API Management
   4  IBM API Connect
   3  Spring Cloud Gateway, Tyk, WSO2
```

The three most adopted gateways in the registry, Ambassador, Kong and Apigee, are not in the `gateways` tag at all. If you or your agent asked for "gateways" by tag, you would get a list whose leader is Broadcom at 34 companies, and you would never see the gateway sitting at 309. Kong's own record carries 24 tags, including "Gateway", "API Gateway", "API Gateways", "AI Gateways" and one "Goverance" spelled wrong. That is a taxonomy that grew one record at a time and never got reconciled, and that is on me.

Passing all four variants together with the default `match: any` fixed it: **41 solutions**, Ambassador, Apache APISIX, Apigee, APIIDA, Apinizer, Axway, Azure API Management and Bifrost at the top alphabetically. Twenty of those 41 have a `companyCount` of zero, which is its own honest signal: half the gateways I have catalogued are not showing up in any company I profile.

One more thing I noticed. The tool description says the registry is "ranked by adoption," but there is no sort by `companyCount`. The `sort` options are default, title and date, so I ranked the results myself. If adoption is the point, it should be a sort option, and I'll add it.

## What that makes possible

- **A shortlist grounded in usage, not marketing.** Pull a category by tag, sort by `companyCount`, and you have the gateways real companies run, with Ambassador, Kong and Apigee clearly ahead of the long tail.
- **A question an agent can answer reliably, once it knows the trick.** An agent that gets "what gateway should we evaluate" can query every tag variant at once and rank, rather than trusting a 417-result free text match.
- **Spotting the dead weight.** The 20 zero-adoption gateways are worth a second look before you put one on an RFP. Zero doesn't mean bad, but it means I have no evidence of anyone using it.
- **Holding my data to account.** Running the tool exposed the tag split in a way browsing the site never did. Consolidating "Gateways", "API Gateway", "API Gateways" and "Gateway" is now on my list.

## Try it

`find_solutions` is **free**: no key and no plan required.

- MCP server: `https://mcp.apievangelist.com/mcp` (tool `find_solutions`), or the lighter research toolset at `https://mcp.apievangelist.com/mcp/research`.
- REST:

```sh
curl "https://api.apievangelist.com/v1/solutions?tags=gateways,api-gateway,api-gateways,gateway&limit=100&fields=slug,title,companyCount"
```

- API reference: [developer.apievangelist.com/api](https://developer.apievangelist.com/api)
- MCP docs: [developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server)
- Getting started: [developer.apievangelist.com/getting-started](https://developer.apievangelist.com/getting-started)

When you find a solution you want the whole story on, `get_solution` takes the slug and returns the full record. That is a story for another day.
