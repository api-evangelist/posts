---
published: true
layout: post
title: 'Survey The OpenAPI Toolchain And See Which Tools Companies Actually Run'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/survey-the-openapi-toolchain-and-see-which-tools-companies-actually-run.png
date: 2026-12-15
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - OpenAPI
  - Tooling
  - Linting
---
Anyone standing up an API program runs into the same question early: which open-source tools should we use around our OpenAPI? A linter, a mock server, docs, code generation. Lists of "awesome OpenAPI tools" are easy to find. What's harder to find is which of those tools companies are actually running. That's what `find_tools` is for. It's the API Evangelist open-source tooling registry as an MCP tool, backed by `GET /tools` on the API Evangelist API. Each record carries a summary, tags, a link, how many of the companies I track use it, and where it sits on my technology radar.

I called it live this morning to survey the OpenAPI toolchain. The answer was useful, and it also showed me where the registry is thin.

## What I gave it

Four calls against the [MCP server](https://mcp.apievangelist.com/mcp), all free:

1. No arguments, `limit: 3`, to see how big the registry is.
2. `tags: ["openapi"]`, `limit: 100`, `fields: ["slug","title","companyCount","radarRing"]`, to get the whole OpenAPI shelf in a compact form.
3. `q: "linter"`, to find the linters.
4. `q: "linting"`, the same question worded differently.

## What came back

The plain browse reported `"total": 527` tools. That's more than the tool's own description claims ("400+") and more than the REST operation's description claims (405). The registry has grown and its descriptions haven't caught up. I'll fix the copy, but the number to trust is the one the call returns.

Here's the OpenAPI tag, sorted by adoption:

```
meta: total 12
spectral            Spectral            companyCount 31  radar Established
specmatic           Specmatic           companyCount 1   radar -
microcks            Microcks            companyCount 0   radar Initial
oapi-codegen        oapi-codegen        companyCount 0   radar Initial
openapi-generator   OpenAPI Generator   companyCount 0   radar Initial
openapi-typescript  openapi-typescript  companyCount 0   radar Initial
prism               Prism               companyCount 0   radar -
redoc               Redoc               companyCount 0   radar Initial
redocly-cli         Redocly CLI         companyCount 0   radar -
scalar              Scalar              companyCount 0   radar -
swagger-ui          Swagger UI          companyCount 0   radar Initial
vacuum              vacuum              companyCount 0   radar -
```

Twelve tools, and the list itself is a solid starter kit: linting (Spectral, vacuum, Redocly CLI), mocking (Prism, Microcks), contract testing (Specmatic), code generation (OpenAPI Generator, oapi-codegen, openapi-typescript), and docs (Redoc, Swagger UI, Scalar). Each one links to its page on [tools.apievangelist.com](https://tools.apievangelist.com), for example [Spectral](https://tools.apievangelist.com/store/spectral/).

The adoption column needs a careful read. Spectral is the one tool with a measured footprint: 31 tracked companies and an "Established" radar placement. Specmatic has 1. The other ten show 0. That doesn't mean nobody uses Swagger UI. Swagger UI is everywhere. It means my adoption signal hasn't been matched to those tools yet, so a zero here means "not yet measured," not "not used." For comparison, Angular showed 260 companies on the first page of the plain browse. The counts are real where they exist, but on this shelf they cover only a couple of tools. If you're using `find_tools` to pick something, treat `companyCount` as evidence when it's present and as silence when it's zero.

The search contrast was the other surprise. `q: "linter"` returned Spectral and vacuum, whose summaries use that word: "The API style-guide linter..." and "An extremely fast OpenAPI linter written in Go, Spectral-ruleset compatible...". `q: "linting"` returned `"total": 0`. So does `q: "openapi linting"`. Search matches your words literally and doesn't stem, so "linting" won't find "linter." People and agents both phrase things in whatever form occurs to them, so that's a real weakness, and it's on my list. Until it's fixed, browse by tag (`tags: ["openapi"]`) instead of searching by verb. The tag call is the one that gave me the full picture.

## What that makes possible

- **A starting toolchain in one call.** One tag query gives a platform team a shortlist across linting, mocking, testing, codegen and docs, with links. That's a reasonable first draft of an internal "approved tools" page.
- **An agent that recommends tools with evidence.** An agent helping someone set up API governance can call `find_tools`, recommend Spectral, and cite "31 tracked companies, Established" instead of whatever it remembers from training data. It can also say plainly when a count is zero and not measured.
- **Cheap, compact queries.** Passing `fields` cut each record to four keys. That matters when an agent has to fit 12 or 100 records into its context.
- **A path to the next step.** Once you've picked Spectral, the governance tools on the same server, like `validate_api` and `test_ruleset`, take it from choosing a linter to running rules against your spec.

## Try it

`find_tools` is **free** and read-only.

- MCP: connect to `https://mcp.apievangelist.com/mcp` (or the lighter research toolset at `https://mcp.apievangelist.com/mcp/research`) and call `find_tools`.
- REST:

```sh
curl "https://api.apievangelist.com/v1/tools?tags=openapi&limit=100&fields=slug,title,companyCount,radarRing"
```

- Reference: [developer.apievangelist.com/api](https://developer.apievangelist.com/api)
- MCP docs: [developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server)
- Getting started: [developer.apievangelist.com/getting-started](https://developer.apievangelist.com/getting-started)
- Browse the registry: [tools.apievangelist.com](https://tools.apievangelist.com)

Start with a tag, not a verb. And when a count says zero, read it as "not measured yet."
