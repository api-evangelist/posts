---
published: true
layout: post
title: 'Your Gateway Policy Now Has a Confidence Score'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-gateway-policy-now-has-a-confidence-score.png
date: '2026-12-10 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - API Gateways
  - API Governance
  - Semantic Caching
  - Guardrails
---
When I wrote that [the gateway now has to understand the payload](/2026/12/07/the-gateway-now-has-to-understand-the-payload/), the line I kept coming back to was that a threshold is not a rule. I wanted to go back to the vendor documentation and look at the actual numbers. What is the default? Which way does the number point? Who tells you, and who leaves it to you to figure out? The answers are all over the map, and I think that is a governance problem hiding in plain sight.

For fifteen years, gateway policy was a yes or a no. The key is valid or it is not. The client is over quota or it is not. The body matches the schema or it does not. You could read a policy and know what it would do. A semantic policy does not work like that. It compares an embedding, or asks a classifier, and gets back a score. Then a number someone typed into a config file decides what happens next.

## The same idea, measured five different ways

Here is what I found when I re-read the pages this week.

**Azure API Management** requires you to pick a number. The [`llm-semantic-cache-lookup`](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy) policy has a `score-threshold` that is required, with no default. It ranges from 0.0 to 1.0, and lower values require *higher* similarity to match. Microsoft tells you to "start with a low value such as 0.05," and warns that a threshold above 0.2 "may lead to cache mismatch."

**Google Apigee** goes the other way. Its [semantic cache lookup](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy) uses a `<Threshold>` element with a default of 0.9, which "suits `DOT_PRODUCT_DISTANCE`." With dot product, a match must be at least the threshold. With cosine, squared L2 or L1 distance, it must be at most the threshold. So the direction of the number flips depending on a second setting. The page also notes that on earlier versions the measure element is "accepted and silently ignored," and the threshold is compared as if it were dot product.

**Zuplo** calls it tolerance. Its [AI Gateway semantic cache](https://zuplo.com/docs/policies/ai-gateway-semantic-cache-inbound) has a `semanticTolerance` that defaults to 0.2, and a match needs a similarity of at least one minus that, so 0.8 by default.

**Kong**'s [AI Semantic Prompt Guard](https://developer.konghq.com/ai-gateway/policies/ai-semantic-prompt-guard/) example uses `threshold: 0.5` with cosine distance, but the page does not state a default. It does add a warning I appreciated: similarity scores can vary by language, so test the embedding model with the languages your users actually send. Kong's [AI Semantic Cache](https://developer.konghq.com/plugins/ai-semantic-cache/) page did not state a threshold or a default at all when I read it.

**Traefik Hub**'s [Content Guard](https://doc.traefik.io/traefik-hub/ai-gateway/middlewares/content-guard) uses Presidio for PII detection. Its `scoreThreshold` defaults to 0, which means it acts on every detection. The example sets 0.85, "Ignore detections Presidio scores below 85% confidence." Then comes the detail that should worry anyone: the default `PERSON` recognizer scores every name match at a flat 0.85. At or below 0.85, every detected name is blocked. Above 0.85, the name rule is effectively off. There is no setting in between.

**AWS Bedrock Guardrails** does not give you a float for its content filters. The [ApplyGuardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html) response reports a `confidence` and a `filterStrength` of NONE, LOW, MEDIUM or HIGH. Its contextual grounding check does return a numeric `threshold` and `score`.

That is five vendors, and the number means something different at each one. 0.2 is a cautious ceiling at Azure and a fairly loose default at Zuplo. 0.9 is Apigee's default, but only if you are using the measure the default was picked for. 0.85 at Traefik is either a sensible confidence floor or a switch that silently turns off name detection.

## Who tells you what happened

A threshold is half the story. The other half is whether you can see the score that drove each decision.

Zuplo is the clearest. A cache hit carries an RFC 9211 `Cache-Status` header and an `x-ai-gateway-cache-similarity` header with the score for that hit. Kong's semantic cache reports `X-Cache-Status` as Hit, Miss, Bypass or Refresh, which tells you that a hit happened but not how close it was. Bedrock returns only what it detected by default, and you can set `outputScope` to `FULL` to see the entries that did not trip, which is exactly what you want when tuning. Most of the other pages I read did not say whether the per-decision score is logged.

If you cannot see the score, you cannot tune the threshold. You can only guess, wait for complaints, and guess again.

## What I would want from every vendor

Looking at this through an API governance lens, I would ask every AI gateway to document four things for every semantic step:

- **The default, or the fact that there is none.** Azure making you choose is honest. A page with only an example is not.
- **The direction.** Does a higher number mean stricter or looser? Does it depend on the distance metric?
- **The model behind the score.** A threshold tuned against one embedding model is meaningless against another, and Kong's language note shows it can even vary by input.
- **The score in the response or the log**, for every decision, so it can be audited after the fact.

None of this needs a new technology. It needs the same discipline we eventually brought to rate limits and error codes: write it down, in a consistent form, where machines and people can both read it.

## A confidence score is a product decision

I keep thinking about who sets these numbers. In most organizations, it will be whoever configured the gateway, probably on a Tuesday, probably by copying the example. That number then decides which customers get a cached answer, which prompts get blocked and which names get redacted. That is a product decision being made in infrastructure config, with no review.

The fix is not to avoid semantic policy. The fix is to treat the threshold like any other contract: documented, versioned, reviewed, and observable. I will be digging into the next part of this, what happens when the thing producing the score is slow or down, in my next post. And I will keep tying this back to [what providers publish](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/), because a gateway with a well-documented threshold is still guessing if the operations it is matching against were never described.
