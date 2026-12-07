---
published: true
layout: post
title: 'The Wrong Answer, Served Fast'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-wrong-answer-served-fast.png
date: '2026-12-13 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Semantic Caching
  - Cost
  - API Governance
---
Semantic caching is the easiest AI gateway feature to sell. Two people ask roughly the same question, the gateway notices the prompts are close enough in meaning, and the second person gets the first person's answer without a model call. Fewer tokens, lower latency, smaller bill. Nearly every AI gateway I surveyed for [the payload post](/2026/12/07/the-gateway-now-has-to-understand-the-payload/) has a version of it.

What gets less attention is that a semantic cache hit is, by definition, an answer to a different question. Usually a similar one. Sometimes not similar enough. It is a cost product with a correctness bill, and the savings and the bill land on different people.

## How it gets sold

The pitch is economic, and the economics are real. Gartner's [August press release](https://www.gartner.com/en/newsroom/press-releases/2026-08-17-gartner-predicts-ai-inference-costs-per-agentic-workflow-will-increase-more-than-fivefold-through-2028) predicts that inference costs per agentic workflow will rise more than fivefold through 2028, even as per-token prices fall. Anything that skips an inference call looks attractive against that, and I wrote about why [agent native pays for every step](/2026/12/11/cloud-native-scaled-for-free-agent-native-pays-for-every-step/).

The vendor pages lean into it. Kong's [AI Gateway](https://developer.konghq.com/ai-gateway/) overview describes its AI Semantic Cache as a way to "serve repeated or near-duplicate prompts from cache instead of calling the upstream LLM again." Traefik Hub's [AI Gateway overview](https://doc.traefik.io/traefik-hub/ai-gateway/overview) says its Semantic Cache "stores and replays responses when a new request is semantically similar, cutting token spend and latency." Zuplo's [semantic cache](https://zuplo.com/docs/policies/ai-gateway-semantic-cache-inbound) puts it plainly: "A hit skips the provider call." Kong's semantic cache is part of the [AI Gateway Enterprise offering](https://developer.konghq.com/plugins/ai-semantic-cache/), so this is a feature people are paying for.

It is worth noting that not everyone does it semantically. Cloudflare's [cost control guidance](https://developers.cloudflare.com/use-cases/ai/control-costs) describes caching "identical queries to avoid redundant inference calls." Exact match only. An exact-match cache can serve a stale answer, but it cannot serve an answer to a question you did not ask.

## The warning is in the docs

Microsoft deserves credit for saying the quiet part on the page. The Azure API Management [`llm-semantic-cache-lookup`](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy) reference carries this note:

> Because semantic caching returns responses based on similarity (not exact match), it can surface responses that are incorrect, outdated, or unsafe for the current request. Evaluate this feature carefully for your workload and include safeguards.

Kong's [semantic cache page](https://developer.konghq.com/plugins/ai-semantic-cache/) has its own version: when exact caching is enabled, the plugin "may still return results for queries that are similar but not identical."

Think about what "similar" means for an API consumer. "What is the refund policy for orders over $500" and "what is the refund policy for orders under $500" are about as close as two sentences get. So are the same question asked by a customer in two different jurisdictions. An embedding model can place them a hair apart, and a threshold someone tuned for hit rate will call that a match. In [my post on thresholds](/2026/12/10/your-gateway-policy-now-has-a-confidence-score/) I showed how differently vendors define that number. Azure itself warns that a threshold above 0.2 "may lead to cache mismatch."

## The leaks are a scoping problem

A wrong answer is one risk. Someone else's answer is worse.

Azure gives you a `vary-by` element to partition the cache and tells you to "control cross-user access to cache entries" with user or group identifiers. That is opt-in. It also has an `ignore-system-messages` attribute, recommended `true`, which removes system messages before assessing similarity. That makes sense for hit rate, but it means two requests with different system instructions can be compared as if they were the same.

Zuplo takes the stricter default. Applications are isolated by configuration ID, and a match also requires the endpoint format, model, system context and non-conversation parameters to match exactly. It skips caching for non-200 responses and for requests carrying images, files, audio or tool content. It even warns about topic drift in deep conversations and offers a `maxConversationLength` guard. That is what a vendor looks like when it has thought about the correctness bill.

## Who saves, and who pays

Here is the part I keep turning over. The savings go to whoever runs the gateway. The wrong answer goes to whoever asked the question. Their own logs show nothing unusual. They got a fast 200 with a confident, well-formed response.

Some gateways at least tell them. Zuplo returns an RFC 9211 `Cache-Status` header and an `x-ai-gateway-cache-similarity` header with the score for that hit. Kong returns `X-Cache-Status`. That is useful for the operator, but a hit header says *that* the answer was reused, not *what question* it was originally for. Nobody downstream can check whether the match was right.

And the economics have a second-order cost of their own. Azure recommends putting a rate limit right after the cache lookup, in case the cache is unavailable, because then all that absorbed traffic goes straight to the model. Zuplo tells you to place the cache after its Metering policy so hits "still count toward application request limits." The cache does not remove demand. It hides it until it fails.

## What I would ask before turning it on

If you run an API program and someone wants to put a semantic cache in front of your AI traffic, this is the checklist I would bring:

- **Which operations are safe to cache by meaning?** Read-only, general knowledge, no user-specific data. Pricing, eligibility, account state and anything regulated probably are not.
- **What is the partition?** Per user, per tenant, per system prompt, per model. Make it the default, not a remembered option.
- **Is the hit visible?** Hit status and similarity score on every response, and logged.
- **What is the threshold, and who tuned it against what?**
- **Who is accountable for a wrong hit?** I did not find a single vendor page that answers this.

This also connects to [what providers publish](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/). A gateway cannot know which operations are safe to cache by meaning unless someone describes them. Cache semantics, idempotency and reversibility are all things a provider can declare. Very few do.

Semantic caching is not a bad idea. It is a trade between cost and correctness that is currently marketed as only one of those. Before you take the savings, make sure you know who is paying the other half.
