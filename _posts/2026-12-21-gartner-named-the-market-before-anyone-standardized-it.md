---
published: true
layout: post
title: 'Gartner Named the Market Before Anyone Standardized It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/gartner-named-the-market-before-anyone-standardized-it.png
date: '2026-12-21 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Standards
  - API Commons
  - API Governance
  - OpenLint
---
This is the last post in a run I started after [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill)'s talk at apidays Paris, where he drew the line between API gateways and AI gateways. I have written about [the gateway reading the payload](/2026/12/07/the-gateway-now-has-to-understand-the-payload/), [what providers publish](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/), [confidence scores](/2026/12/10/your-gateway-policy-now-has-a-confidence-score/), [fail modes](/2026/12/12/fail-open-or-fail-closed-is-the-setting-nobody-talks-about/), [semantic caching](/2026/12/13/the-wrong-answer-served-fast/), [prompt decoration](/2026/12/14/the-gateway-is-writing-your-prompts/), [tool authorization](/2026/12/16/tool-level-authorization-is-the-new-oauth-scope/) and [outsourced classifiers](/2026/12/18/everyone-outsources-the-judgement/). Every one of those posts ended in roughly the same place. There is no common way to write any of it down.

## The market has a name

Gartner has published a [Market Guide for AI Gateways](https://www.gartner.com/en/documents/7051698) and a later [Market Overview for AI Gateways](https://www.gartner.com/en/documents/7855181), and there is a [Peer Insights category](https://www.gartner.com/reviews/market/ai-gateways) for reviews. Vendors are already citing their inclusion. When an analyst firm names a market, buyers start writing RFPs against it, and those RFPs start to define what the product is.

That is useful. It is also early. The market got a name before it got a shared vocabulary, and the vocabulary is what governance runs on.

## The policy lives in a dozen dialects

Look at how a single idea, "block prompts that look like this," or "reuse an answer if the question is close enough," is expressed today:

- **Azure API Management**: XML policies such as [`llm-semantic-cache-lookup`](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy), with a `score-threshold` where lower is stricter.
- **Google Apigee**: XML policies with a [`<Threshold>`](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy) whose direction depends on the distance measure.
- **Kong**: plugin configuration for its [AI policies](https://developer.konghq.com/ai-gateway/).
- **Zuplo**: a [`semanticTolerance`](https://zuplo.com/docs/policies/ai-gateway-semantic-cache-inbound) in policy config.
- **Envoy AI Gateway, now Agent Router**: rules matched by target, source and [CEL](https://aigateway.envoyproxy.io/docs/capabilities/mcp/) expressions.
- **TrueFoundry**: [Cedar and OPA](https://truefoundry.com/docs/ai-gateway/guardrails-overview) alongside enforcement strategies named Enforce, Enforce But Ignore On Error and Audit.
- **Portkey**: guardrail JSON sent to a [REST API](https://portkey.ai/docs/product/mcp-gateway/guardrails), with a `deny` action on fail.
- **MuleSoft**: declarative [Omni Gateway policies](https://docs.mulesoft.com/gateway/latest/flex-agent-policies) for MCP and A2A.

None of these can be translated into another without a person reading both. A threshold of 0.2 is strict at Azure and loose at Zuplo. "Fail open" is a sentence in one vendor's docs, a strategy name in another's, and unstated in most. A guardrail verdict from Bedrock, Azure Content Safety or Presidio comes back in its own shape.

## Nobody is standardizing it yet

The protocols around the gateway are moving. MCP and A2A are now things gateways validate against. OAuth has the MCP Authorization specification. The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) gives everyone a shared list of risks to map to.

But the policy itself, the threshold, the fail mode, the classifier, the verdict, has no standard. The closest thing I found at the IETF is an individual draft, [draft-agent-gw](https://datatracker.ietf.org/doc/draft-agent-gw/), from researchers at Tsinghua and Beijing University of Posts and Telecommunications. It proposes an Agent Communication Gateway with semantic routing and working memory. It has no formal standing, and while it talks about egress, ingress and cross-domain policy, its policy fields are illustrative, and it requests no IANA actions. Nobody has written the format, and nobody has written a conformance test that tells you whether two gateways do the same thing with the same policy.

## This is the work I know how to do

I have spent fifteen years watching this exact pattern with APIs. Every vendor had its own way of describing an API until OpenAPI gave us one. Every organization had its own style guide until rulesets made them executable. The value moved from the format to the rules you could write against it.

The same opening exists here, and it fits work already underway:

- **A descriptor for every semantic step.** A small, vendor-neutral document that says which model or classifier makes the decision and which version, the score and which direction is stricter, the threshold, the fail mode for errors and timeouts, the cache partition, and whether the score is logged. That is the checklist from every post in this series, in one place. It belongs alongside the other elements in [API Commons](https://apicommons.org), and it can be referenced from APIs.json the same way we reference an OpenAPI or a plans file.
- **Rules that check it.** Once the descriptor exists, it can be linted. A rule that fails when a guardrail has no documented fail mode. A rule that warns when a semantic cache has no per-user or per-tenant partition. A rule that flags a threshold with no named model behind it. That is exactly what Spectral-style rulesets do for OpenAPI, and the ruleset format now has [its own specification through OpenLint](/2026/11/05/the-dutch-government-now-runs-on-openlint/), which developer.overheid.nl and the community carried forward.
- **A conformance suite.** A shared set of prompts and expected outcomes that any gateway can run, so "fails closed on request filters" or "does not serve cross-tenant cache hits" is something you can test, not just read.
- **Provider metadata the gateway can consume.** Scopes, operation descriptions, cacheability, idempotency, reversibility and pricing, published by the provider and scored in the Kin Score and Agent Readiness on [APIs.io](https://apis.io). The less the gateway has to guess, the less there is to standardize at the gateway.

I am not trying to pick a winner among the gateway vendors. I am trying to make sure that whichever one you choose, you can read what it is doing, check it against a rule, and take your policy with you if you leave.

Gartner named the market. The next step is for those of us who care about governance to give it a shared language, before each vendor's dialect hardens into the default. If you are building an AI gateway, running one, or writing policies for one, I would like to hear what you would put in that descriptor. That is where I am heading in the new year.
