---
published: true
layout: post
title: 'Tool-Level Authorization Is the New OAuth Scope'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/tool-level-authorization-is-the-new-oauth-scope.png
date: '2026-12-16 18:00:00 +0000'
author: Kin Lane
tags:
  - AI Gateways
  - OAuth
  - Model Context Protocol
  - Authorization
  - Agent Readiness
---
OAuth scopes were supposed to answer a simple question. What is this token allowed to do? A provider defines `read:invoices` and `write:invoices`, a user grants one or both, and the API checks the token. It took us more than a decade to get even partway there, and we never really finished.

Now agents call tools through MCP, and the AI gateways sitting in front of those tools are answering the same question again. Which tools can this agent see? Which can it call? With what arguments? Every vendor is building the answer in its own policy language. It is scopes, reinvented per tool, and mostly without the provider's help.

## How the gateways are doing it

**MuleSoft** has an [MCP Attribute-Based Access Control](https://docs.mulesoft.com/gateway/latest/flex-agent-policies) policy that "controls access to tools, resources, and prompts based on user information such as Tiers, IP, Headers, or Claims," plus an **MCP Global Access** policy that "restricts which MCP tools are exposed by defining Allow and Block rules."

**Envoy AI Gateway**, whose docs now open as **Agent Router**, "formerly Envoy AI Gateway" and an Agentic AI Foundation project according to its [MCP gateway page](https://aigateway.envoyproxy.io/docs/capabilities/mcp/), evaluates rules in order. "The first rule that matches the request (Target, Source, and CEL) determines the action (Allow/Deny)." Target rules match backend and tool names. Source rules match JWT scopes and claims. A CEL expression can look at the HTTP method, headers, the parsed JWT, and the MCP method, backend, tool and parameters. If nothing matches, a `defaultAction` applies. It also protects the gateway with OAuth following the MCP Authorization specification.

**TrueFoundry** offers "fine-grained access control for MCP tools using Cedar policy language with default-deny security," according to its [guardrails overview](https://truefoundry.com/docs/ai-gateway/guardrails-overview), and lists OPA guardrails alongside Cedar.

**Lunar.dev**'s MCPX had a [tool-level access control list](https://docs.lunar.dev/mcpx/access_control_list) page. When I re-checked it this week, it redirected to Boomi's AI Gateway documentation, which says the MCP gateway "controls which tools and methods are accessible to which agents," without describing ACLs by name.

**LiteLLM**'s [MCP guardrails](https://docs.litellm.ai/docs/mcp_guardrail) can hide a blocked tool from `tools/list` and refuse it on call. **Gravitee**'s [Agent Mesh](https://documentation.gravitee.io/apim/4.9/agent-mesh) converts each OpenAPI operation of a v4 proxy API into an MCP tool, with agent traffic "subject to the access control and security measures provided by the Gravitee Gateway."

That is attribute rules, CEL, Cedar, allow and block lists and gateway-wide controls. All of them reasonable, and none of them portable. A policy written for one cannot be read by another.

## The part that should come from the provider

Notice what every one of these is keyed on. Tool names. JWT scopes and claims. The gateway operator writes rules that say this group may call `create_refund` and that one may only call `get_order`. Where did the operator learn which tools are dangerous, which ones write, which ones cost money, and which scopes map to which tools?

In a healthy API ecosystem, that comes from the provider. The provider defines OAuth scopes in their OpenAPI, attaches them to operations, and says what each one means. A gateway can then translate those scopes to tool permissions instead of inventing its own.

The data says most providers are not doing that. In the catalog measurement I described in [my post on provider metadata](/2026/12/08/your-ai-gateway-is-only-as-smart-as-the-providers-published-metadata/), taken December 7 from an October snapshot of our local provider cache on Kin Score rubric 0.25.0, only 8.7% of providers fully enumerate their OAuth scopes. For providers in AI-related tags, it was 5.5%. If the provider never said what its scopes mean, the gateway has nothing to translate.

The live Agent Readiness numbers on [APIs.io](https://apis.io), which I pulled December 7 across 52,321 scored providers, tell the same story from the agent side:

| Agent Readiness dimension | Share of providers |
|---|---|
| Delegated identity | 19.4% |
| OAuth protected resource metadata (RFC 9728) | 16.8% |
| Dynamic client registration | 16.6% |
| Consent identity | 8.1% |

Fewer than one in five providers publish the pieces an MCP client and gateway need to discover the authorization server and get a properly scoped token on behalf of a user. The MCP Authorization specification Agent Router follows depends on exactly that metadata being there.

## What a scope for a tool should look like

I do not think we need a new authorization model. We need to finish the one we have and carry it through to tools:

- **Providers enumerate scopes**, describe them in plain language, and attach them to every operation in their OpenAPI. That is basic API governance, and it is the check most providers fail.
- **Tools inherit scopes from operations.** When an operation becomes an MCP tool, as Gravitee does automatically, its scopes should come with it in the tool definition.
- **Providers mark risk.** Read or write, reversible or not, costs money or not. These are properties a gateway can use as attributes, and they belong to the provider, not the operator.
- **Gateways consume, then refine.** ABAC, CEL and Cedar are good for local rules on top. They should not be the only place the meaning of a tool is written down.
- **Policies get a portable form.** If one gateway's tool rules cannot be expressed in another's, you are locked in at the most sensitive layer you have.

This is why the Kin Score checks whether scopes are enumerated and Agent Readiness checks for protected resource metadata. An agent's permissions should not depend on which gateway its operator happened to buy. They should depend on what the provider said each tool does, and what the user agreed to let it do.

If you are deploying an MCP gateway this year, start by asking every upstream provider for their scopes. If they do not have them, you are about to write them yourself, and so is everyone else.
