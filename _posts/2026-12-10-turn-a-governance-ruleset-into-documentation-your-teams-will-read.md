---
published: true
layout: post
title: 'Turn A Governance Ruleset Into Documentation Your Teams Will Read'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/turn-a-governance-ruleset-into-documentation-your-teams-will-read.png
date: 2026-12-10
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Governance
  - Rulesets
  - OWASP
  - Problem Details
---

Every API governance program I've worked with hits the same wall. Somebody writes a ruleset, it goes into the pipeline, and builds start failing. The developers whose builds fail have never read the ruleset, because it's a YAML file full of JSONPath and JSON Schema written for a linter, not for people. So governance comes across as a wall of red messages from a machine, not a set of agreements the team can read, argue with and adopt.

The API Evangelist `document_ruleset` tool, behind `POST /governance/ruleset-docs`, goes after that gap. You give it a ruleset, or the name of one of the curated profiles (`owasp`, `problem-details`, `fhir`, `api-authorization`), and it returns Markdown documentation for every rule: severity, formats, what it checks, the message a developer will see, where in the document it applies, and a reference link. It's free.

## What I gave it

I ran it twice today against two curated profiles, with no ruleset of my own, so anyone can reproduce it:

- `{"profile": "owasp"}`: our rules mapped to the [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/).
- `{"profile": "problem-details"}`: our rules for [RFC 9457 Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457), the standard shape for error responses.

## What came back

The OWASP call returned a document titled "OWASP API Security Top 10" with **31 rules**: 10 at `error`, 16 at `warn` and 5 at `info`. The Problem Details call returned "RFC 9457 Problem Details for HTTP APIs" with **16 rules**: 5 errors, 7 warnings and 4 info. Each rule gets its own section. Here is one from the Problem Details output, unedited:

```markdown
### `problem-details-429-retry-after`

**Severity:** warn · **Formats:** oas3

RFC 6585 Section 4 and RFC 9110 Section 10.2.3. A 429 response should
tell the client how long to wait, via Retry-After. A problem detail that
says "you have exceeded the rate limit" without it leaves the client to
guess, which is how retry storms start.

**Message:** {{path}} — 429 response does not document a `Retry-After` header

**Applies to:** `$.paths[*][get,put,post,delete,options,head,patch,trace].responses[429]`

**Check:** `headers` schema {"schema":{"type":"object","anyOf":[{"required":["Retry-After"]},{"required":["retry-after"]}]}}

More: https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3
```

That's the part I care about. The description explains *why* the rule exists ("which is how retry storms start"), not only what it checks. The message is exactly what a developer will see in their build. The "Applies to" line tells a reviewer where to look. A developer who hits that warning can read one paragraph and understand it, without reverse engineering the JSONPath.

The OWASP output reads the same way. Each rule carries its Top 10 category in the description and links to the matching OWASP page, which makes it useful when a security team asks how the API program maps to OWASP. You can see the coverage straight away: API2 (Broken Authentication) gets eight rules across OpenAPI 3 and Swagger 2.0 variants, covering declared security schemes, API keys kept out of the URL, no HTTP Basic, and HTTPS OAuth URLs. API9 (Improper Inventory Management) gets six. API1 (Broken Object Level Authorization) gets one, and the rule admits it's a "static proxy": it checks that every operation declares `security`, then tells you to "confirm the actual object-ownership check in code/review." I like that honesty. You can't prove object-level authorization from a contract, and the documentation says so rather than implying coverage it doesn't have.

Two things in the output fall short of the tool's own description, and I'd rather say so here than have you find them yourself:

- **It isn't really grouped by topic.** Both documents say "1 group(s)" and put every rule under a single `## general` heading. The OWASP rule names already carry their category (`owasp-api2-auth-...`, `owasp-api8-misconfig-...`), so grouping by API1 through API10 would be easy and much easier to read. Right now it's one long list of 31.
- **There's no separate "how to fix" section.** The description promises one, but neither document has a fix heading. Most of the guidance is in the description paragraph ("API keys belong in a header or (with care) a cookie"), and that's often enough, but it isn't the structured fix the description describes. If you want the fix for one rule, `describe_rule` is still the better call.

The "Check" lines also show raw JSON Schema. That's fine for the engineer maintaining the ruleset and noise for everyone else. Overall the output is a solid first draft of a governance handbook, but it still needs an editor before you publish it to a portal.

## What that makes possible

- **Publish your governance next to your portal.** Generate the Markdown for your organization's ruleset in CI and publish it with your developer docs, so the rules developers are judged by are the rules they can read, and the two never drift apart.
- **Answer the security review with a document.** When someone asks how your API program addresses the OWASP API Top 10, hand them the OWASP output: 31 rules, their categories, their severities and links back to OWASP, including the honest note about what a static check can't prove.
- **Give your agent the rules in prose.** An agent writing or changing an OpenAPI does better with "a 429 should carry Retry-After, or clients retry blindly" than with a JSONPath expression. Put the generated Markdown into its context before it writes a line.
- **Review a ruleset before you adopt it.** Before you turn on a curated profile like `problem-details`, read all 16 rules as a document and decide which severities fit your program, then use `test_ruleset` to see what it actually flags.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp` (or the lighter governance toolset at `https://mcp.apievangelist.com/mcp/governance`), call `document_ruleset` with `{"profile": "owasp"}` or with your own `ruleset`.

Over REST:

```sh
curl -X POST https://api.apievangelist.com/v1/governance/ruleset-docs \
  -H "Content-Type: application/json" \
  -d '{"profile": "problem-details"}'
```

The operation is documented in the [Governance API reference](https://developer.apievangelist.com/governance-api), the MCP server is covered in the [MCP docs](https://developer.apievangelist.com/mcp-server), and [getting started](https://developer.apievangelist.com/getting-started) walks through keys and setup. A ruleset nobody can read gets treated as an obstacle, and one people can read has a chance of being adopted.
