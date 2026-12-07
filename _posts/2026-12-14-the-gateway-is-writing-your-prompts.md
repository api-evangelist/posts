---
published: true
layout: post
title: 'The Gateway Is Writing Your Prompts'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-gateway-is-writing-your-prompts.png
date: '2026-12-14 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - Prompt Engineering
  - Model Context Protocol
  - Provenance
  - API Governance
---
There is a line in the API gateway playbook that most of us never wrote down because it seemed too obvious. The gateway does not author content. It can reject a request, add a header, strip a field or transform a format. It does not decide what your message says.

AI gateways have crossed that line, and quietly. When I listed what AI gateways do in [the payload post](/2026/12/07/the-gateway-now-has-to-understand-the-payload/), the item that stuck with me was MuleSoft's prompt decorator. Looking more closely this week, it is not one vendor and it is not one feature. The gateway now writes, rewrites, trims and masks the text a model sees, and the text an agent sees about your tools.

## What the gateway adds

Kong's [AI Gateway](https://developer.konghq.com/ai-gateway/) overview lists an **AI Prompt Template** policy to "standardize prompts and default instructions across every team instead of each team writing their own." That is the gateway holding the canonical instructions that get wrapped around every request.

MuleSoft's [agent and MCP policies](https://docs.mulesoft.com/gateway/latest/flex-agent-policies) for Omni Gateway include an **A2A Prompt Decorator** that "decorates prompts with context information," and an A2A v1 version that adds "additional context information." The page does not say what context is injected or where it goes. That is my point. Something is being added to what your agent receives, and the reference page does not describe it.

## What the gateway changes

Kong also lists an **AI Prompt Compressor** to "shrink prompts before they reach the upstream provider to reduce token costs," and an **AI Sanitizer** to "redact PII before it reaches the upstream LLM provider."

MuleSoft goes further on the MCP side:

- **MCP Tool Mapping** "redefines tool names and descriptions to reduce prompt complexity and improve LLM comprehension."
- **MCP Payload Optimization** "reduces tool response token consumption," by removing structural noise, trimming oversized responses to fit the agent's intent, and compressing repeated structures into TOON.
- **MCP Tools Progressive Disclosure** exposes tools on demand through search, to reduce context window cost.
- **Model Proxy Request Compression** compresses message content and replayed tool results before they reach the upstream provider.

LiteLLM's [MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail) can act on tool descriptions during discovery. A blocked tool is hidden from `tools/list`, and a masked description "is listed with the masked text." Amazon's [ApplyGuardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html) example shows the same idea on content: a name becomes `{NAME}` before anything downstream sees it.

Every one of these can be a good idea. Redacting PII before it leaves your network is responsible. Shorter tool descriptions can make an agent pick the right tool more often. Trimming a giant JSON response saves real money. But add them up and the gateway is now a co-author of the conversation.

## Why that is a provenance problem

Here is what bothers me as someone who has spent years on API contracts. An API provider publishes an operation with a name, a description and a response schema. That is a promise. A consumer, human or agent, makes decisions based on it.

When a gateway rewrites the tool name and description, the agent is no longer reading what the provider published. When it trims a response "to fit the agent's intent," the agent is no longer reading what the provider returned. When it decorates the prompt, the model is no longer reading only what the user wrote. If the outcome is wrong, who wrote the words that caused it?

Today, in most of the docs I read, the answer is not recorded anywhere a consumer can see. There is no standard header that says "this prompt was decorated by policy X version Y." There is no field in an MCP tool listing that says "this description was rewritten by the gateway, here is the original." The model and the agent take the text as given.

## The provider side of this

There is an uncomfortable reason gateways rewrite tool descriptions. A lot of the originals are not good. In the catalog measurement behind [my post on provider metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/), done December 7 against an October snapshot of our local provider cache on Kin Score rubric 0.25.0, only 7.2% of providers with an OpenAPI had a description on every operation. For providers in AI-related tags it was 4.9%. If the provider does not describe the operation, the gateway operator will, and every operator will describe it differently.

That is why I do not think the answer is to forbid gateways from touching content. The answer is to make the provider's version good enough that the gateway does not need to, and to make any change the gateway does make visible.

## What I would want to see

A few things that would make gateway authorship governable:

- **Disclose the decoration.** Any policy that adds to a prompt should be documented with what it adds and where, and that text should be versioned like code.
- **Keep the original.** When a tool name, description or response is rewritten, keep the provider's original reachable and record which policy changed it.
- **Mark it on the wire.** A response header or metadata field that lists the content-changing policies applied to a request, the same way we learned to expose cache status.
- **Treat templates as contracts.** A shared prompt template is effectively an API that every team calls. Review it like one.
- **Fix it upstream.** Use APIs.json and good OpenAPI descriptions so the provider's words are the ones worth keeping. This is what the Kin Score and Agent Readiness on [APIs.io](https://apis.io) push providers toward.

The gateway used to be the one hop in the stack that could not change your meaning. Now it can, and in some cases that is exactly why you deployed it. That is fine, as long as everyone downstream can tell which words were yours and which were the gateway's.
