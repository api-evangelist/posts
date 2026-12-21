---
published: true
layout: post
title: 'Agent Identity in the Wild: The Scoreboard'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-the-scoreboard.png
date: 2026-12-22 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Standards
  - Agent Identity in the Wild
---

Gartner published a First Take this month on the OpenID Foundation's interoperability testing of OAuth 2.1, Client ID Metadata Documents (CIMD) and the Identity Assertion JWT Authorization Grant (ID-JAG), run inside the MCP Enterprise-Managed Authorization extension at the Gartner IAM Summit. Thirty-two participants, including foundation model providers and AI gateway vendors, proved the pieces work together. That is real progress, and Mark O'Neill and Erik Wahlström deserve the credit for arranging it. [The preview is here](https://lnkd.in/eMwzEKHh); the full report is for Gartner clients.

An interop event answers whether the standards *can* work together. It does not answer who has actually turned them on. That second question is the one I can answer, because every week APIs.io probes the public well-known documents of every provider in the catalog. This post is the scoreboard, and the start of a series that goes through it one standard at a time, by name.

## The numbers

On 20 December 2026 we probed 46,899 provider website hosts, of which 44,957 answered, plus 4,948 MCP server, API and authorization-server hosts. A standard counts only when the document is served with the right shape: OAuth authorization server metadata (RFC 8414) or an OpenID discovery document carrying the field the specification defines. Every host is also checked against a path that should never exist, and a host that answers 200 there is not believed.

| Standard | What we look for | Hosts | Share of reachable | Two weeks ago |
|---|---|---|---|---|
| [Protected Resource Metadata](https://apis.io/standards/protected-resource-metadata/) (RFC 9728) | `/.well-known/oauth-protected-resource` with a `resource` | 5,003 | 11.1% | 9.8% |
| [Dynamic Client Registration](https://apis.io/standards/dynamic-client-registration/) | `registration_endpoint` in the metadata | 3,311 | 7.4% | 6.1% |
| [Client ID Metadata Document](https://apis.io/standards/client-id-metadata-document/) | `client_id_metadata_document_supported: true` | 2,406 | 5.4% | 4.9% |
| [auth.md](https://apis.io/standards/auth-md/) | an `agent_auth` block in the metadata | 431 | 1.0% | 0.8% |
| [Token Exchange](https://apis.io/standards/token-exchange/) (RFC 8693) | the token-exchange grant type | 85 | 0.19% | 0.16% |
| [ID-JAG](https://apis.io/standards/id-jag/) | the ID-JAG grant profile or token type | 25 | 0.06% | 0.04% |
| [CIBA](https://apis.io/standards/ciba/) | `backchannel_authentication_endpoint` | 12 | 0.03% | 0.02% |
| [AAuth](https://apis.io/standards/aauth/) | `/.well-known/aauth-*.json` with an `https` issuer | 3 providers | — | 0 |

Two weeks ago is the 7 December census, when 38,068 hosts answered. I compare shares rather than raw counts, because more hosts answered this time. Every row grew as a share too.

## What the table says

**The client-identification half of the interop scenario has shipped.** CIMD is advertised by 2,406 hosts. It is not one vendor's default, either. Shopify issues the metadata for 510 of them, about a fifth, and 1,828 hosts issue their own. That is the half of the story Gartner called important, identifying an agent without pre-registering it, and it is already out in the world.

**The enterprise-managed half has barely left the lab.** ID-JAG, where the enterprise identity provider issues the assertion an agent exchanges for access, is advertised by 25 hosts. That is about one ID-JAG host for every hundred CIMD hosts. The 25 are worth naming, because they are the early movers: Figma, Dropbox, Vercel, WorkOS, Lovable, Zuplo, Exa, Firecrawl, Dust, SurrealDB, Context7, Unblocked, Orq, Baz, Circleback and a handful of smaller products, several of them running on WorkOS AuthKit.

**The MCP plumbing underneath is the widest layer.** Protected Resource Metadata at 5,003 hosts and Dynamic Client Registration at 3,311 are what the MCP authorization specification asks for today. CIMD is how the next revision avoids registering every client with every server, and you can watch that move happening in these numbers.

## What these numbers are not

They are a floor. We only see what a provider publishes at its own public domain, so an internal IdP, a private gateway or an enterprise tenant on someone else's domain is invisible to us. An advertised capability is also not the same as a production integration. Some of the 2,406 are a platform default rather than a decision a provider made. I would rather say that plainly than let a big number do the work.

What the numbers do have is names, dates and a history. Every count links to the providers behind it on APIs.io, and the census runs every week, so the next post can say what moved.

## The series

Over the next few weeks I am going to go through the table one standard at a time: CIMD and who is behind the 2,406, the 25 ID-JAG early movers, the MCP authorization plumbing, the long tail of Token Exchange, CIBA and auth.md, and AAuth, the newest of them, where APIs.io is one of only three deployers we can find. Then the gateways, since Gartner has an AI Gateway Magic Quadrant on the way: which of these documents do the gateway vendors serve on their own domains?

The data is free. The probe results are published every week at [apis.io/standards/measurements/](https://apis.io/standards/measurements/), and the [adopters file](https://apis.io/standards/measurements/adopters.json) is there for anyone who wants to cite it, analysts included. If you run one of these and we missed you, tell me and I will add the host to the probe.
