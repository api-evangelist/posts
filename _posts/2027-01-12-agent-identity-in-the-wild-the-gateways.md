---
published: true
layout: post
title: 'Agent Identity in the Wild: The Gateways'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-the-gateways.png
date: 2027-01-12 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - API Gateways
  - Standards
  - Agent Identity in the Wild
---

The Gartner First Take that started this series mentioned that AI gateway vendors took part in the OpenID Foundation interop, and Gartner has an AI Gateway Magic Quadrant on the way. That makes sense. If enterprises are going to enforce agent identity anywhere, it will be at the gateway, the same place they enforced API keys and OAuth for the last fifteen years. So for the last post in the series I asked a narrower question than "what can these products do": **which of the standards in [the scoreboard](/2026/12/22/agent-identity-in-the-wild-the-scoreboard/) do the gateway vendors serve on their own domains?**

It is a fair test of conviction. A vendor selling agent authorization has, in most cases, its own developer platform, API and MCP server that agents talk to. If the vendor has not put Protected Resource Metadata, CIMD or ID-JAG in front of its own front door, that tells you something about where the work is.

## How I looked

I took about ninety vendors from the APIs.io catalog across five groups: API gateways, AI and LLM gateways, MCP gateways and agent security, identity platforms, and the edge and integration platforms that increasingly act as gateways. For each one I used the same census as the rest of the series, run on 20 and 21 December: the provider's website host, plus every MCP, API and authorization-server host we know for it, with the metadata found [the way an MCP client finds it](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/).

## The API gateway vendors: content yes, auth no

This is the headline. Among the established API gateway and API management vendors, [Kong](https://apis.io/providers/kong/), [Apigee](https://apis.io/providers/apigee/), Azure API Management, AWS API Gateway, [MuleSoft](https://apis.io/providers/mulesoft/), [Tyk](https://apis.io/providers/tyk/), [Gravitee](https://apis.io/providers/gravitee/), [WSO2](https://apis.io/providers/wso2/), [Axway](https://apis.io/providers/axway/), IBM API Connect, Boomi, Software AG, TIBCO, Broadcom, F5 and NGINX, Akamai, Traefik, API7, Sensedia and [Solo.io](https://apis.io/providers/solo-io/), **none serves Protected Resource Metadata, Dynamic Client Registration, CIMD, ID-JAG, Token Exchange or CIBA on any host we know for them.** The one exception is a single Protected Resource Metadata document on MuleSoft's `omni.mulesoft.com`.

What most of them do serve is an `llms.txt`. The gateway vendors have done the step that makes their documentation readable to an AI, and not the step that lets an agent authenticate to them.

The AI and LLM gateways look the same. [Portkey](https://apis.io/providers/portkey/), [LiteLLM](https://apis.io/providers/litellm/), Helicone and the open-source agentgateway and kgateway projects serve `llms.txt` and nothing in the agent-auth stack. TrueFoundry serves an A2A agent card, the only agent-protocol document in the group.

I tried a handful of guessed MCP hosts for the biggest of these vendors as well. Most did not resolve, and a guessed hostname that does not exist proves nothing, so I am not counting it against anyone. If these vendors run MCP servers on hosts we do not know, I would like to add them.

## The ones that do

The vendors that do serve these documents on their own domains are, almost without exception, newer ones built around developers and agents:

- **[Zuplo](https://apis.io/providers/zuplo/)** is the outlier among API gateways. Across two hosts it serves Protected Resource Metadata, CIMD, ID-JAG, Token Exchange, CIBA and auth.md, the most complete set of any gateway vendor in our data.
- **[Cloudflare](https://apis.io/providers/cloudflare/)** runs a fleet of MCP servers, including one for its own AI Gateway: 13 hosts serve Protected Resource Metadata and 12 offer Dynamic Client Registration, and `mcp.cloudflare.com` advertises CIMD.
- **[ngrok](https://apis.io/providers/ngrok/)** serves Protected Resource Metadata and CIMD on its main website.
- **The MCP gateway and agent-security newcomers** do too. [Obot](https://apis.io/providers/obot/) serves Protected Resource Metadata, DCR and CIMD. The [Cequence](https://apis.io/providers/cequence/) AI Gateway, [Akto](https://apis.io/providers/akto/) and [Lasso Security](https://apis.io/providers/lasso-security/) each serve Protected Resource Metadata on their MCP hosts, most with DCR.
- **[Apollo GraphQL](https://apis.io/providers/apollo-graphql/)**, whose router is a gateway for a large share of GraphQL traffic, serves Protected Resource Metadata and DCR on its MCP server.
- **The edge platforms**, which are becoming gateways whether or not they use the word: Vercel and Supabase advertise ID-JAG, and Netlify serves Protected Resource Metadata and DCR.

## The identity vendors are split

The identity platforms are where most of the adoption in this series comes from, so you would expect them to lead here. Two do. [WorkOS](https://apis.io/providers/workos/) and [Descope](https://apis.io/providers/descope/) serve the whole stack on their own MCP hosts: Protected Resource Metadata, DCR, CIMD, ID-JAG and Token Exchange, plus CIBA from Descope and auth.md from WorkOS, which wrote it. Stytch serves Protected Resource Metadata on `mcp.stytch.dev`, a host we did not have in the catalog until this week.

Auth0 is the strange case. It powers 61 of the Token Exchange servers and 60 of the CIBA servers in [the long-tail post](/2027/01/05/agent-identity-in-the-wild-the-long-tail/), yet `auth0.com` itself serves none of these documents. Okta's MCP host answers with a 401, but we found no Protected Resource Metadata at any standard location. The products sell the capability while the vendors' own front doors don't show it.

## What this does not tell you

This measures what a vendor publishes for its own services, not what its product can do for customers. Several of the API gateway vendors document MCP and agent authorization features. The [plumbing post](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/) found one real deployment behind a hyperscaler gateway, Zillow's MCP server fronted by AWS Bedrock AgentCore and Cognito. A customer's gateway serving these documents on the customer's domain shows up in our census as the customer, not the vendor, so the vendors' influence is larger than their own row.

## Questions for the Magic Quadrant

If I were evaluating AI gateways for that report, or buying one, I would ask each vendor four things this data suggests:

1. Does your gateway publish Protected Resource Metadata for the MCP servers behind it, at the path the RFC defines, and point to it from the `WWW-Authenticate` header?
2. Can it accept CIMD clients, and ID-JAG assertions from the customer's identity provider, or only pre-registered clients?
3. Does it do Token Exchange and CIBA itself, or pass them through to an authorization server?
4. Do you run it in front of your own MCP server? If not, why not?

The last question is the one this census can answer today, and for most of the established vendors the answer is not yet.

## The end of the series

That is the last post. Seven posts and a week of measurement show where agent identity actually stands. The client-identification half has shipped to thousands of providers, mostly because identity platforms turned it on. The enterprise-managed half is live at 139 providers, mostly the work tools enterprises already run. The plumbing is wider than it first looks. The long tail is working out delegation and consent. AAuth is a serious restart measured at four. And the gateway vendors that most enterprises will use to enforce all of it are, on their own domains, mostly still serving documentation to agents rather than authenticating them.

The census runs every week, so all of this will move. The [measurements and adopters file](https://apis.io/standards/measurements/) are free to cite, by analysts or anyone else. If you are a gateway vendor and we have your hosts wrong, tell me which ones to probe.
