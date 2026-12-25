---
published: true
layout: post
title: 'See Every Repository Behind A Standard Before You Bet On It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/see-every-repository-behind-a-standard-before-you-bet-on-it.png
date: 2026-12-25
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Standards
  - AsyncAPI
  - Open Source
---

When a team decides to adopt a specification, they usually look at one repository: the spec itself. They check the star count, maybe skim the open issues, and move on. But a standard is not one repository. It is the parser you will depend on, the generator that makes your docs, the CLI in your pipeline, the bindings for your broker. If one of those is struggling, you will find out in production, not on the spec's landing page. I want the whole footprint in one call before I bet on a standard, and that is what the `standard_repositories` tool on the API Evangelist MCP server does. Behind it is the REST operation `GET /standards/{slug}/repositories`, which returns every repository a standards body publishes, with maturity, stars, forks, open issues and archived status.

## What I gave it

I picked [AsyncAPI](https://github.com/asyncapi), because it is one of the 14 standards bodies we measure (I got the slug from `find_measured_standards`) and because event-driven APIs is where I see teams make the most dependency bets they never revisit. The arguments were simple:

```json
{ "slug": "asyncapi", "limit": 12, "page": 1 }
```

The tool caps a page at 100, but I walked it in three pages of 12, which says something I'll come back to.

## What came back

Thirty-six repositories. None archived. Together they hold 9,690 stars and 648 open issues. Here are the top of the list, sorted by open issues rather than stars:

```text
repo          stars  forks  open_issues  archived
cli             272    371          111     false
website         716  1,237           85     false
saunter         227     63           60     false
generator     1,070    393           46     false
spec          5,271    383           44     false
modelina        444    239           39     false
parser-js       144    135           29     false
studio          210    139           28     false
...
vs-asyncapi-preview 60  48            0     false
```

A few things jump out. The spec repository holds more than half of all the stars (5,271 of 9,690), but it is only fifth in open issues. The repository with the most open issues is the `cli`, with 111, which is the thing most likely to sit in your CI pipeline. The `website` has more forks (1,237) than anything else, which tells me it is where newcomers make their first contribution. And `saunter`, the code-first generator for .NET, carries 60 open issues against 227 stars, a ratio worth knowing about if you are a .NET shop.

The long tail matters too. Parsers for Avro, Protobuf and OpenAPI schemas, a Kotlin and a Java library, a VS Code preview, an IntelliJ plugin, a technology compatibility kit (`tck`) with 12 stars. That is the real surface area of adopting AsyncAPI, and most of it never shows up in an evaluation.

Now the honest part. The `maturity` field came back `unclassified` for 35 of the 36 repositories. The only one classified is `.github`, labeled `governance`. So the field exists, but for this body we have not done the work to say which repositories are core, which are tooling and which are experiments. Today you get the counts, and you have to bring the judgement. That is a gap in our data, not in AsyncAPI, and it's on my list.

## What that makes possible

- **Dependency due diligence.** Before you wire `parser-js` or `generator` into a build, you can see its open issue load next to the spec's, and decide whether you need a fallback or a contribution plan.
- **Find where to help.** If your company depends on a standard, the issue counts show you where your engineering time would matter most. For AsyncAPI that's clearly the CLI.
- **Watch for decay over time.** An agent can call this weekly and flag when a repository you rely on goes archived or its issue count climbs, which is how you find out a tool is abandoned before your upgrade breaks.
- **Compare standards fairly.** Run it on `json-schema`, `mcp` or `ogc` and you compare footprints, not landing pages.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp`, call `standard_repositories` with a slug. Over REST:

```sh
curl "https://api.apievangelist.com/v1/standards/asyncapi/repositories?limit=25&page=1"
```

The [API reference](https://developer.apievangelist.com/api) documents the operation, the [MCP server docs](https://developer.apievangelist.com/mcp-server) cover connecting an agent, and [getting started](https://developer.apievangelist.com/getting-started) walks you through a key. If you want to go one step further, `standard_adoption` tells you which providers actually use a standard, which is the other half of the bet.
