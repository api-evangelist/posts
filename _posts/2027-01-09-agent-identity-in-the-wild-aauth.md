---
published: true
layout: post
title: 'Agent Identity in the Wild: AAuth, Measured at Four'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-aauth.png
date: 2027-01-09 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Standards
  - Agent Identity in the Wild
---

Every standard in this series so far is OAuth, extended. [CIMD](/2026/12/26/agent-identity-in-the-wild-who-is-behind-cimd/) changes how a client is identified, [ID-JAG](/2026/12/29/agent-identity-in-the-wild-the-id-jag-early-movers/) and [Token Exchange](/2027/01/05/agent-identity-in-the-wild-the-long-tail/) change where its tokens come from, and the [plumbing](/2027/01/02/agent-identity-in-the-wild-how-an-agent-finds-the-door/) tells it where to go. [AAuth](https://apis.io/standards/aauth/) starts somewhere else. It comes from Dick Hardt, one of the authors of OAuth 2.0, and it begins from the position that an agent is not a pre-registered client at all.

In AAuth every agent has its own key pair and a portable identifier, `aauth:local@domain`. It authenticates to a resource it has never seen by signing the HTTP request itself, with HTTP Message Signatures over Ed25519. There is no client secret and no registration. Four well-known documents describe the parties: the *agent* provider that vouches for an agent, the *resource* being called, the *access* server that issues tokens, and the *person* server that acts for the human. When a resource needs more than identity mid-task, it answers with a 401 carrying an `AAuth-Requirement` header, and a person can approve the access while the agent keeps running.

This is the last row of [the scoreboard](/2026/12/22/agent-identity-in-the-wild-the-scoreboard/), and the smallest.

## Four deployers, and two of them are us

On 20 and 21 December we probed all four `/.well-known/aauth-*.json` paths on 46,899 website hosts and 4,948 MCP, API and authorization-server hosts, and counted a document only when it carried an `https` issuer. Four providers served one.

- **[IPinfo](https://apis.io/providers/ipinfo/)**, on its MCP server at `mcp.ipinfo.io`, publishes agent and resource metadata. The resource document offers IP geolocation and ASN data *without an IPinfo account*, with an access mode of `person-token`. That is AAuth's pitch in one line: no signup, no API key, the agent's own identity plus a person's say-so. The server is [open source](https://github.com/ipinfo/mcp).
- **get4agent.com**, an agent marketplace built on the [Regent Protocol](https://docs.regentprotocol.org/), publishes agent and resource documents. Its resource document already uses the [Budgets](https://openid.github.io/aauth-budgets/main.html) extension, which the working group only split out in December: spending is declared in USD with a usage endpoint and a revocation endpoint. That is the first place I have seen an agent's spending ceiling described in machine-readable metadata in production.
- **APIs.io** publishes a resource document pointing at its OpenAPI and MCP surfaces.
- **API Evangelist** publishes an agent document for the agents we operate, with the policy at [apievangelist.com/kya/](https://apievangelist.com/kya/).

I am disclosing the last two because they are mine, and they are why I say *two third parties*, not four. Nobody in the catalog serves an `aauth-access.json` or an `aauth-person.json`. There is no access server and no person server among the 50,000-plus providers we track, so the parts of AAuth that put a human in the loop are not deployed anywhere we can see.

## Measured at four, built by many more

Four is not the whole story, because the engineering around AAuth is out of proportion to its deployment. There are SDKs in TypeScript, Go and .NET under [aauth-dev](https://github.com/aauth-dev). Christian Posta has Python and Go libraries and a Keycloak extension. There are Rust and Ruby ports, and an Envoy and agentgateway ext-authz resource. And in November the [OpenID Foundation formed an AAuth Working Group](https://openid.net/wg/aauth/), which in December published the work as seven editor's drafts: [Protocol](https://openid.github.io/aauth-protocol/main.html), Bootstrap, Budgets, Events, Supervision, R3 and OpenID Signature Keys.

So AAuth is where agent identity was a year ago for MCP authorization: a specification with serious authors, a working group, libraries in every language that matters, and almost no production servers. The question is whether it follows the same curve.

## Why four and not four thousand

The comparison with the other rows explains the number better than anything I could say about AAuth itself.

CIMD reached 3,914 providers and ID-JAG 142 largely because each one is a field in an OAuth metadata document that Auth0, WorkOS, Descope, Supabase and Shopify can turn on for every customer at once. A provider gets them by being on a current identity platform. AAuth gives you nothing that way. A resource has to verify HTTP Message Signatures on every request, an agent has to sign them, and the person and access servers have to exist for the consent half to work. No identity platform in our data has shipped AAuth as a checkbox yet, and until one does, adoption will be counted one provider at a time.

The two third-party deployers also show where it fits first. IPinfo is an open data API that wants agents to use it without creating accounts. get4agent is a marketplace that needs to know which agent is spending whose money. Both are cases where *which agent is this, and who stands behind it* matters more than *which registered app is this*, and that is the case OAuth was never designed for.

## What this does not tell you

We only see documents at public well-known paths on hosts in our catalog. AAuth running inside an enterprise, between agents and internal resources, or on hosts we do not know about, is invisible to this census, and early-stage protocols tend to live exactly there. Publishing metadata also does not prove a resource verifies signatures correctly.

## The series so far

Five posts, one week of measurement. The client-identification half of the Gartner scenario has shipped to thousands of providers. The enterprise-managed half is live at 142, most of them the work tools enterprises already run. The plumbing underneath is wider than any single number, once you look under paths and behind headers. The long tail is where delegation, asynchronous consent and identity without a human are being worked out. And AAuth, the one that starts over, is measured at four.

The census runs every week, and the [adoption numbers for every standard here](https://apis.io/standards/measurements/) are free to cite. The last post in the series turns to the gateways: Gartner has an AI Gateway Magic Quadrant on the way, so which of these documents do the gateway vendors serve on their own domains? If you run AAuth and we missed you, tell me the host and it goes in the probe.
