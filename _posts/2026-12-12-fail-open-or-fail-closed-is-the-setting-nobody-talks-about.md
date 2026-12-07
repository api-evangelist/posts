---
published: true
layout: post
title: 'Fail Open or Fail Closed Is the Setting Nobody Talks About'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/fail-open-or-fail-closed-is-the-setting-nobody-talks-about.png
date: '2026-12-12 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - API Gateways
  - Guardrails
  - Reliability
  - API Governance
---
Every semantic step in an AI gateway depends on something else answering in time. A semantic cache needs an embedding model and a vector store. A guardrail needs a classifier, often a separate service run by a separate vendor. When that dependency is slow or down, the gateway has to make a choice. Let the request through without checking it, or refuse it. Fail open or fail closed.

I said in [my first post on this](/2026/12/07/the-gateway-now-has-to-understand-the-payload/) that this is the most consequential AI gateway setting, and that it is rarely discussed. I went back through the vendor docs this week to see who actually tells you what happens. A few are very clear. Most say nothing.

## The vendors that wrote it down

**Tyk** is the best example I found. Its [AI Studio guardrails](https://tyk.io/docs/ai-management/ai-studio/guardrails) documentation says, "On request filters, the default is to block," and "On response filters, the default is to let the content through." Tool-argument filters count as request filters and tool-result filters count as response filters. The page spells out the trade: fail closed blocks requests while the provider is unavailable, fail open does not examine content, so sensitive content can pass. It recommends a timeout that matches your provider's latency, and it records a `guardrail.error` compliance event when a provider fails.

Tyk also documents two edges I would never have guessed. In the Community Edition, the guardrail lets all content through and logs a warning, because guardrails run only in the Enterprise, self-managed edition. And Edge Gateways older than 2.3.0 block all traffic that a guardrail examines. So the fail mode you get depends on your edition and your version, not only your config.

**TrueFoundry** makes it a named choice. Its [guardrails overview](https://truefoundry.com/docs/ai-gateway/guardrails-overview) lists three enforcement strategies. *Enforce* blocks on a violation and blocks on a guardrail error. *Enforce But Ignore On Error* blocks on a violation and lets traffic through on an error, including a timeout or provider outage. *Audit* lets everything through and logs. It recommends starting with Audit, moving to Enforce But Ignore On Error, and using full Enforce when strict compliance is required. I like this a lot, because the error case gets its own name instead of hiding inside "enabled."

**Zuplo**'s [semantic cache](https://zuplo.com/docs/policies/ai-gateway-semantic-cache-inbound) says it in five words: "The cache always fails open." If a lookup, match or store fails, the request goes to the provider. That is the right default for a cache.

## The vendors that tell you sideways

**Azure API Management** does not use the words, but the [semantic cache lookup](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy) page recommends putting a rate limit policy "immediately after any cache lookup," to keep your backend from getting overloaded "if the cache isn't available." That tells you the cache fails open, and that the bill for failing open lands on your model backend.

**Kong** documents a failure that is all closed. Its [AI Semantic Prompt Guard](https://developer.konghq.com/ai-gateway/policies/ai-semantic-prompt-guard/) warns that if the policy is global and its embedding `upstream_url` points back through the same AI Gateway, "every request fails with an HTTP `500` error because of a circular embedding loop." A safety feature, misconfigured, takes the whole gateway down.

**LiteLLM** shows that even "blocked" is ambiguous. In its [MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail), a block by default goes back to the model as the tool result, and the request returns HTTP 200. Set `mcp_block_behavior: raise` and you get an HTTP 400 instead. If your monitoring counts errors by status code, the default block is invisible.

**Portkey** returns a JSON-RPC error, code `-32446`, "Request blocked by guardrail," when an [MCP guardrail](https://portkey.ai/docs/product/mcp-gateway/guardrails) denies a call. That is a clean, machine-readable block. The page does not say what happens if its webhook check times out.

**Traefik Hub**'s [Content Guard](https://doc.traefik.io/traefik-hub/ai-gateway/middlewares/content-guard) needs its own Presidio deployment. The page does not say whether requests fail open or closed when Presidio is unavailable. Its troubleshooting section starts with, "If you receive HTTP 500 errors when using the Presidio engine," which suggests an answer, but I would not want to infer a security posture from a troubleshooting tip.

## Why this one setting matters so much

Think about what each choice means in practice.

Fail closed on a PII guardrail, and a classifier outage becomes your outage. Every customer request is refused because a dependency you may not run is having a bad afternoon.

Fail open on the same guardrail, and the outage is silent. Requests flow, customers are happy, and for those minutes the thing you bought to keep personal data from reaching a model is not running. Nobody notices unless someone is reading the error events.

Fail open on a semantic cache is usually fine for safety, but it moves cost. The traffic you expected the cache to absorb goes to the model provider, which is why Azure tells you to put a rate limit behind it.

None of these is wrong. Each is a trade between availability, safety and cost. What is wrong is making that trade by accident, by accepting whatever the default is without knowing it exists.

## What governance should ask for

This is squarely API governance work, and it fits the same checklist I would use for any production API:

- **Document the default fail mode for every semantic step**, request and response separately, the way Tyk does.
- **Name the error case** separately from the violation case, the way TrueFoundry does.
- **Emit an event when it happens**, like Tyk's `guardrail.error`, so a fail-open window shows up somewhere.
- **Use status codes that mean what they say.** A blocked call returning 200 should be a choice, not a surprise.
- **Treat edition and version as part of the policy**, because at Tyk both change what happens.

If I were reviewing an AI gateway rollout, this is the first question I would ask, before thresholds, before models, before cost. What happens when the judge does not show up? If nobody in the room knows, that is the answer.

In my [last post](/2026/12/10/your-gateway-policy-now-has-a-confidence-score/) I looked at the thresholds behind these decisions. Next, I want to look at the feature that fails open by design and gets sold on savings, the semantic cache, and the correctness bill that comes with it.
