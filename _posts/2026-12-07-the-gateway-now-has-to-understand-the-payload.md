---
published: true
layout: post
title: 'The Gateway Now Has to Understand the Payload'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-gateway-now-has-to-understand-the-payload.png
date: '2026-12-07 20:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - AI Gateways
  - API Gateways
  - API Governance
  - Model Context Protocol
  - AI Agents
---
[Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill) of Gartner made a point at apidays Paris last week that I have not been able to put down. When he walked through what an AI gateway does that an API gateway does not, the list was LLM routing, semantic caching, and "being able to make decisions based on the content, the content of prompts." He also warned against the temptation to say an AI gateway is "just an API gateway." He is right, and I think the difference is bigger than a feature list. The gateway now has to understand the payload.

For most of the last fifteen years, the API gateway was proudly blind to what was inside a request. It looked at the envelope: the method, the path, the headers, the key, the identity, the quota. It might validate that a body matched a schema. But the meaning of the message was the backend's business. That was not an accident. It was a position the industry argued its way into.

## How we taught the gateway not to think

If you were around for SOA, you remember that gateways used to read everything. XML gateways, including the Vordel line that Mark co-founded and that lives on in [Oracle](https://docs.oracle.com/cd/E65459_01/dev.1112/e65461/content/common_xpath_config.html) and [Axway](https://axway-open-docs.netlify.app/docs/apim_policydev/apigw_polref/content_additional) documentation, ran XPath against message bodies, filtered content, and routed on what the message said. [Layer7](https://knowledge.broadcom.com/external/article/197763/xpath-configuration-example.html) did the same.

Then the API and microservices era pushed the other way. Lewis and Fowler gave us ["smart endpoints and dumb pipes"](https://martinfowler.com/articles/microservices.html). The Thoughtworks Technology Radar warned about [overambitious API gateways](https://www.thoughtworks.com/radar/platforms/overambitious-api-gateways) and [ESBs in API gateway's clothing](https://www.thoughtworks.com/radar/techniques/esbs-in-api-gateway-s-clothing): authentication and rate limiting are fine, domain smarts belong in the services. I repeated a version of this advice for years. Keep logic and scripts out of the gateway. Keep it thin, fast and predictable.

Reading back, I think the "no logic" consensus was a reaction to ESB-style orchestration more than to inspection. But the result was the same. We built a generation of gateways, and a generation of governance practice, around a gateway that does not interpret what it carries.

## What an AI gateway actually does now

Look at what the AI gateways document today. [Kong](https://developer.konghq.com/plugins/ai-semantic-cache/), [Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/llm-semantic-cache-lookup-policy), [Apigee](https://docs.cloud.google.com/apigee/docs/api-platform/reference/policies/semantic-cache-lookup-policy), [Traefik Hub](https://doc.traefik.io/traefik-hub/ai-gateway/overview), [Portkey](https://portkey.ai/docs/introduction/feature-overview.md) and [Zuplo](https://zuplo.com/docs/policies/ai-gateway-semantic-cache-inbound) all offer semantic caching, where two differently worded prompts that mean roughly the same thing get the same cached answer. Kong has an embedding-based [semantic prompt guard](https://developer.konghq.com/ai-gateway/policies/ai-semantic-prompt-guard/). [Tyk](https://tyk.io/docs/ai-management/ai-studio/guardrails), [Traefik](https://doc.traefik.io/traefik-hub/ai-gateway/middlewares/content-guard), [F5](https://aigateway.clouddocs.f5.com/processors/processors-overview.html), [LiteLLM](https://docs.litellm.ai/docs/mcp_guardrail) and [TrueFoundry](https://truefoundry.com/docs/ai-gateway/guardrails-overview) run guardrails that classify prompts and responses for PII, injection and policy violations. [MuleSoft](https://docs.mulesoft.com/gateway/latest/flex-agent-policies) has a prompt decorator, which means the gateway is now writing content the model sees. [Envoy AI Gateway](https://aigateway.envoyproxy.io/docs/capabilities/mcp/), [Gravitee](https://documentation.gravitee.io/apim/4.9/agent-mesh) and [agentgateway](https://agentgateway.dev/docs/about/introduction) mediate MCP and A2A, deciding which tools an agent can see and call. AWS's AgentCore Gateway even does [semantic search over tool descriptions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-semantic-search.html) to pick tools.

Every one of those features reads the payload and makes a decision about what it means. The gateway did not just get logic back. It got judgement.

## The judgement is probabilistic

Here is the part I think matters most for anyone who governs APIs. The configuration is still declarative, but the decision is handed to a model. Azure's semantic cache has a `score-threshold`. Tyk's guardrails default to a threshold of 0.5. Traefik's content guard example uses 0.85. A threshold is not a rule. It is a trade between false positives and false negatives that someone tuned, or did not.

And most of that judgement comes from the same handful of places. Presidio, Lakera, Bedrock Guardrails and Azure Content Safety sit behind a lot of what vendors call guardrails. So the decision about whether your customer's request is allowed, cached or rewritten is being made by a classifier you may not have picked, at a threshold you may not know, with a fail mode you may not have chosen. Tyk is unusually clear here: request filters fail closed and response filters fail open. Most documentation I read did not say.

The old gateway questions were deterministic. Is this key valid? Is this client over quota? Does this body match the schema? The new ones are not. Is this prompt close enough to a cached one? Is this response leaking PII? Is this tool relevant to this agent? Those answers have confidence scores, and a wrong one fails quietly. A wrong semantic cache hit serves a fast, confident answer to a question nobody asked.

## What this means for API governance

I do not think the answer is to tell the gateway to stop thinking. That ship sailed when the payload became a prompt. But if the gateway is going to understand content, we need to govern that understanding the way we learned to govern APIs:

- **Publish the thresholds.** Every semantic step should have a documented default, and the score that drove each decision should be logged.
- **Make fail modes a visible choice.** Fail open or fail closed is the most consequential AI gateway setting, and it is rarely discussed.
- **Name the model making the call.** Which embedding model or classifier, which version, and can I swap it?
- **Keep the policy portable.** Today it lives in XML policies, plugins, CRDs, JSON configs, CEL and Cedar. There is no portable way to express a semantic policy, a threshold or a guardrail verdict. That is a standards gap.
- **Scope the cache.** A semantic hit across tenants or system prompts is a data leak waiting to happen.

Gartner has published a [Market Guide for AI Gateways](https://www.gartner.com/en/documents/7051698), so the market is named. What we do not have yet is the governance vocabulary for a gateway that reads. That is work I am taking on, and I will have more on the economic side of Mark's argument, the token and dollar costs that came along with it, soon.

For years the gateway was the one part of the stack we could count on not to have an opinion. That is over. Now the question is whether we can see, audit and agree on the opinions it has.
