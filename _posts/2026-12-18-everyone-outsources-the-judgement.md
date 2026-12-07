---
published: true
layout: post
title: 'Everyone Outsources the Judgement'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/everyone-outsources-the-judgement.png
date: '2026-12-18 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Guardrails
  - AI Safety
  - Vendor Lock-In
  - API Governance
---
When an AI gateway blocks a prompt for containing personal data or a jailbreak attempt, it is tempting to think the gateway made that call. Most of the time it did not. It asked someone else.

I noted in [the payload post](/2026/12/07/the-gateway-now-has-to-understand-the-payload/) that a handful of classifiers sit behind a lot of what vendors call guardrails. This week I went back through the guardrail pages to see exactly who is being asked. The gateway market looks crowded. The judgement layer underneath it is much smaller, and the same names keep showing up.

## Who the gateways call

**Kong**'s [AI Gateway](https://developer.konghq.com/ai-gateway/) has its own regex and embedding-based guards, plus AI AWS Guardrails, AI Azure Content Safety and AI GCP Model Armor, to "enforce guardrails through a cloud vendor's own trust and safety service if you're already using one."

**MuleSoft**'s [Omni Gateway policies](https://docs.mulesoft.com/gateway/latest/flex-agent-policies) evaluate LLM prompts and responses against Azure AI Content Safety, Amazon Bedrock Guardrails, CrowdStrike Falcon AI Detection and Response, F5 AI Guardrails and Google Cloud Model Armor, with A2A versions of the Azure and Bedrock policies too.

**Tyk** AI Studio's [guardrails](https://tyk.io/docs/ai-management/ai-studio/guardrails) offer a built-in pattern library and two external providers, Lakera Guard and Bedrock Guardrails.

**LiteLLM**'s [MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail) name Presidio, AWS Bedrock guardrails, Lakera, Aporia, Noma Security and PANW Prisma AIRS, plus your own.

**Traefik Hub**'s [Content Guard](https://doc.traefik.io/traefik-hub/ai-gateway/middlewares/content-guard) uses Presidio, which you deploy separately.

**Cloudflare**'s [Guardrails in AI Gateway](https://blog.cloudflare.com/guardrails-in-ai-gateway) launched on Meta's Llama Guard 3 8B, hosted on Workers AI.

**Azure API Management**'s [semantic cache docs](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy) suggest adding its `llm-content-safety` policy with Prompt Shields.

**TrueFoundry**'s [guardrails overview](https://truefoundry.com/docs/ai-gateway/guardrails-overview) is the longest list I found: its own built-ins, then Akto, AWS Bedrock Guardrail, Azure Content Safety, Azure PII, Azure Prompt Shield, CrowdStrike, Cisco AI Defense, Google Model Armor, OpenAI Moderations, Palo Alto Prisma AIRS and many more.

Count it up. Bedrock Guardrails appears at Kong, MuleSoft, Tyk, LiteLLM and TrueFoundry. Azure Content Safety at Kong, MuleSoft, Azure and TrueFoundry. Google Model Armor at Kong, MuleSoft and TrueFoundry. Presidio at LiteLLM and Traefik. Lakera at Tyk and LiteLLM. The gateways compete on routing, config and developer experience. The decision about whether a piece of text is harmful is often made by one of the three hyperscalers.

## That is not automatically bad

I want to be fair here. Building a good content classifier is hard, and I would rather a gateway vendor plug in a classifier that a large safety team maintains than ship one of its own that nobody tests. Amazon's [ApplyGuardrail API](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html) is a good example of making that judgement reusable. It is "decoupled from foundational models," evaluates any text you send with `source` set to `INPUT` or `OUTPUT`, and returns `GUARDRAIL_INTERVENED` or `NONE` with a structured assessment. Every call names a `guardrailIdentifier` and a `guardrailVersion`, which is more than most gateway configs record about the model that made the call.

Outsourcing the judgement is a reasonable architecture. Not knowing you have outsourced it is the problem.

## What you inherit when you plug one in

When your gateway calls a classifier, you inherit all of its properties, whether or not you read about them.

**Its thresholds.** In [my post on confidence scores](/2026/12/10/your-gateway-policy-now-has-a-confidence-score/) I showed that Traefik's Presidio integration has a default `PERSON` recognizer that scores every name at a flat 0.85, so your threshold is either blocking every name or none of them. That is a property of Presidio, surfaced through a gateway.

**Its categories.** Bedrock's content filters report types such as `INSULTS`, `HATE`, `SEXUAL`, `VIOLENCE`, `MISCONDUCT` and `PROMPT_ATTACK`. Cloudflare's hazard categories come from Llama Guard. Your policy vocabulary is whatever the classifier vendor decided it should be.

**Its availability.** If the classifier is down, your gateway has to [fail open or fail closed](/2026/12/12/fail-open-or-fail-closed-is-the-setting-nobody-talks-about/), and Tyk tells you to set a timeout that matches your provider's latency.

**Its version history.** When the classifier vendor updates a model, your block rate changes without a single line of your config changing.

**Its data path.** Your prompts, and in some setups your tool arguments and results, are now sent to another service for inspection. That is another processor in your data flow.

## The questions I would ask

If I were running governance for an AI gateway rollout, I would want this written down for every guardrail:

- **Which classifier makes the decision**, by vendor, model and version, and is that version in the audit log?
- **Which categories does it detect**, and how do they map to our own policy language?
- **What does it see?** Prompts only, or responses, tool arguments and tool results too?
- **Can we swap it** without rewriting the policy, and would the same policy mean the same thing on a different classifier?
- **What happens when it is wrong**, and who do we tell?

That last one matters most. A guardrail is a judgement about content, and judgements have false positives and false negatives. Today, a wrong block or a missed leak is something the gateway operator discovers on their own, if at all. There is no shared way to report a classifier error, compare classifiers on the same traffic, or carry a verdict from one gateway to another.

This is the same pattern I see across [provider metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/). When nobody publishes the meaning in a portable form, a few large vendors become the de facto definition. That is how we end up with guardrails that look like a competitive market and behave like three or four shared services.
