---
published: true
layout: post
title: 'Look Up A Governance Rule And Get The Fix In The Same Call'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/look-up-a-governance-rule-and-get-the-fix-in-the-same-call.png
date: 2026-12-08
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Governance
  - Rules
  - OpenAPI
---

Every governance program eventually produces a report full of rule ids. `info-require-license`. `operation-operationId`. Somebody on a team, or an agent working on their behalf, gets a pull request comment with one of those ids in it and has to figure out three things: what the rule actually checks, how much it matters, and what to change so it stops firing. Usually that means digging through a ruleset file or a style guide wiki. I wanted that to be one lookup, so the API Evangelist MCP server has `describe_rule`, which sits on top of `GET /governance/describe-rule` in the API Evangelist Governance API.

You give it a rule id. It gives you back the rule: its description, severity, where in the document it looks (`given`), what it checks (`then`), its tags, a reference link, and a remediation prompt, which is written instructions for fixing the thing it flags.

## What I gave it

I called it four times today, live, against the production server:

1. `{"rule": "info-require-license"}`, a rule from the [API Commons rules catalog](https://apicommons.org/rules/#openapi-info-require-license).
2. `{"rule": "operation-operationId"}`, one of the built-in OpenAPI rules every Spectral-style linter ships.
3. `{"rule": "info-license"}`, the built-in cousin of the first one.
4. `{"rule": "require-license"}`, an id that does not exist, the kind of half-remembered name people actually type.

## What came back

The catalog rule came back with everything:

```json
{
  "id": "info-require-license",
  "origin": "catalog",
  "title": "Info Require License",
  "description": "Having a license defined in the info object clarifies the terms under which the API can be used. Analysis shows only 44.4% of APIs define a license, but it is essential for API governance and compliance.",
  "message": "Info MUST Have License",
  "severity": "info",
  "given": "$.info",
  "then": { "field": "license", "function": "truthy" },
  "tags": ["format:openapi", "spec:info", "experience:governance", "experience:documentation"],
  "reference": "https://apicommons.org/rules/#openapi-info-require-license",
  "remediation": "You are editing an OpenAPI document to satisfy the API governance rule 'info-require-license' ... To fix: Ensure `license` is present and non-empty at each matching location. This rule is evaluated at the JSONPath `$.info` ... Make the smallest change that satisfies the rule, leave all unrelated content, key order, comments, and formatting unchanged, and keep the document valid OpenAPI. Return only the complete corrected document, with no commentary."
}
```

That `remediation` field is the part I care most about. It is not documentation for a human, it is a prompt you can hand to a model along with the offending document. It tells the model what the rule wants, exactly where to look, and, importantly, to make the smallest change and leave everything else alone. That last instruction is what keeps an agent from "fixing" a license warning by reformatting your entire spec.

The unknown id was the second-best result. `require-license` came back as a 404, but not an empty one:

```json
{
  "error": "bad_request",
  "message": "No rule named \"require-license\".",
  "detail": {
    "suggestions": ["info-require-license", "skill-license", "info-license",
                    "operation-require-response", "schema-array-property-require-max-items"]
  }
}
```

The right answer is first. An agent that guessed wrong can correct itself without a second search tool.

Now the honest part. The two built-in rules came back thin. `operation-operationId` returned its one-line description ("Operation must have \"operationId\"."), a severity of `warn`, a `given` of `#OperationObject`, an empty tag list, and `"remediation": null`. `info-license` was the same shape, with a severity of `off (not recommended)`. So the rules people hit most often, the ones baked into the linter, are the ones with no fix prompt and no tags. The catalog rules, which we wrote with remediation in mind, are rich; the inherited ones are not yet. That is a gap in our tool, and this lookup is how I found it.

The other thing worth noticing is that two rules cover the same ground. `info-license` (built-in, off by default) and `info-require-license` (catalog, severity `info`) both check that a license exists. If you are assembling a ruleset, `describe_rule` is a quick way to spot that you are about to enforce the same thing twice under two names.

## What that makes possible

- **Turn a lint finding into a fix in one hop.** An agent that gets a diagnostic from `validate_api` can call `describe_rule` on the rule id and pass the `remediation` prompt plus the document to a model, instead of guessing at what the rule meant.
- **Explain findings to the people who own the API.** The description, the `reference` link and the severity are what goes in the pull request comment, so a developer gets a reason, not just an id.
- **Audit your own ruleset.** Walk every rule id you enforce through `describe_rule` and list the ones with `remediation: null` or no tags. Those are the rules your teams will argue about, because nobody told them how to comply.
- **Recover from typos.** The suggestions list means a half-remembered rule name still lands on the right rule.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp` (or the lighter governance toolset at `https://mcp.apievangelist.com/mcp/governance`), call `describe_rule` with `{"rule": "info-require-license"}`. Over REST:

```sh
curl "https://api.apievangelist.com/v1/governance/describe-rule?rule=info-require-license"
```

There is also a POST form that takes `{ "rule": "..." }` for clients that only POST. The operation is documented in the [Governance API reference](https://developer.apievangelist.com/governance-api), the MCP server in the [MCP docs](https://developer.apievangelist.com/mcp-server), and if you want to know why a rule fired on a specific document rather than what it means in general, that is the job of [`explain_rule_result`](https://apievangelist.com/2026/11/30/find-out-why-a-governance-rule-did-or-did-not-fire-on-your-openapi/).
