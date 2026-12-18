---
published: true
layout: post
title: 'Turn Lint Findings Into A Governance Report People Will Open'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/turn-lint-findings-into-a-governance-report-people-will-open.png
date: 2026-12-18
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Governance
  - Spectral
  - Reporting
---

A linter is good at producing findings and bad at getting anyone to read them. The output is a wall of JSON or a scroll of terminal lines, and the people who need to act on it, the product owner, the team lead, the person who signs off on a release, are not going to open a terminal. Most governance programs I've seen stall right here. The rules run, and nobody looks at what they found.

The `governance_report` tool on the API Evangelist MCP server, also available as `POST /governance/report`, takes Spectral findings and gives back one self-contained HTML file. It includes a pass or fail banner, a severity summary, the rules that fire most, and findings you can group by rule, file or severity. You can attach it to a pull request, drop it in a shared folder or email it.

## What I gave it

I needed real findings, so I started with a public spec: the [Tic Tac Toe example](https://github.com/OAI/learn.openapis.org/blob/main/examples/v3.1/tictactoe.yaml) from the OpenAPI Initiative's learn site, 236 lines of OpenAPI 3.1. I linted it with `validate_api` on the default catalog ruleset (469 rules), then passed the `diagnostics` array straight into `governance_report` as `results`. That's the only required argument.

I did it twice. The first time I used `validate_api` as it comes out of the box. The second time I added `detail: true`. That difference turned out to be the story.

## What came back

The default lint returns a summary of every finding but only the first 60 diagnostics, with a note saying so: "Showing all 0 errors + 60 of 246 warnings. Pass detail:true for all 246." I passed those 60 into the report and got a 37 KB HTML page. The text of its header reads:

```
API Governance Report
60 issues across 1 source
PASS  No errors. 60 non-blocking findings to review.
0 Errors   2 Warnings   58 Info   0 Hints
Top offending rules
  response-include-ratelimit-header      3
  path-cors-support-options-preflight    2
  path-include-version                   2
  operation-use-ref                      2
Top offending files
  (no source)                           60
```

Then I ran it with all 246 findings and got a 102 KB page:

```
API Governance Report
246 issues across 1 source
PASS  No errors. 246 non-blocking findings to review.
0 Errors   2 Warnings   244 Info   0 Hints
Top offending rules
  response-include-ratelimit-header     24
  response-ratelimit-header              8
  response-ratelimit-policy              8
  response-return-correlation-id         8
  operation-security-use-defined-scheme  6
  schema-names-pascal-case               6
Top offending files
  document                             246
```

Both pages are well made. They have a light and dark theme, filters, and the full data embedded so you can still see everything with JavaScript turned off. But they tell two different stories about the same API. The 60-finding version says the problems are spread thinly across CORS, versioning and `$ref` use. The full version says this API has one main gap: it never tells a client anything about rate limits. Twenty-four responses are missing a rate limit header, and the ratelimit header and policy rules add another sixteen findings. The truncated version doesn't show that at all.

I want to be honest about this because it's our own pipeline. The report draws whatever you give it, and `validate_api` cuts its output to 60 diagnostics by default so it fits in an agent's context window. If you chain the two tools without `detail: true`, you get a report that looks complete and isn't. The "(no source)" label is another sign of the same thing: the trimmed diagnostics drop the `source` field, so the report can't say which file each finding came from. The rule for now is to always pass `detail: true` when the findings are going into a report.

The other thing to read is what the banner means. Both reports say PASS, and that's correct, because there are no errors. Only two findings rise to warning level: the spec has no `servers` array and no `info.contact`. It's an example spec, so both make sense. The report frames 244 info-level findings as things to review, not failures, and that's how it should be. A report that turns every info finding red teaches people to ignore it.

## What that makes possible

- **A CI step people will read.** Lint on every pull request, render the report, and attach it as a build artifact. Reviewers open one HTML file instead of reading a log.
- **A conversation that starts with a theme.** "Top offending rules" turns 246 lines into one discussion: let's add rate limit headers. That's a backlog item a team can take on.
- **An agent that hands people something they can use.** An agent that has just linted a spec can return this page to a human instead of dumping JSON into the chat.
- **SARIF for code scanning.** The same operation returns SARIF 2.1.0 with `?format=sarif`, which loads into GitHub code scanning. That format is a Pro feature. The HTML report is free.

## Try it

It's free. On MCP, connect to `https://mcp.apievangelist.com/mcp` (or the smaller governance toolset at `https://mcp.apievangelist.com/mcp/governance`) and call `governance_report` with `results` set to the diagnostics from `validate_api`, using `detail: true`. Over REST:

```sh
curl -s -X POST https://api.apievangelist.com/v1/governance/report \
  -H 'content-type: application/json' \
  -d '{"results": [{"code":"info-contact","message":"Info object must have \"contact\" object.","severity":"warning","path":["info"],"source":"document"}]}' \
  > report.html
```

The [Governance API reference](https://developer.apievangelist.com/governance-api) documents the operation, the [MCP server docs](https://developer.apievangelist.com/mcp-server) cover connecting, and the [plans page](https://developer.apievangelist.com/plans/) explains what's included in Pro, SARIF output among it. The report is built by `@api-common/spectral-reporter`, an API Commons tool, and powered by Spectral.
