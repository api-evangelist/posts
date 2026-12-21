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

On 20 and 21 December 2026 we probed 46,899 provider website hosts, of which 44,957 answered, and 4,948 MCP server, API and authorization-server hosts. The second set matters more than I expected: most companies put agent authentication on their MCP server host (`mcp.notion.com`, not `notion.com`), so on those hosts we look for the Protected Resource Metadata the way an MCP client does, at the host root, at the path under the server's endpoint, and wherever the server's `WWW-Authenticate` header points, and follow it to the authorization server it names. A standard counts only when the document is served with the right shape: OAuth authorization server metadata (RFC 8414) or an OpenID discovery document carrying the field the specification defines. Every host is also checked against a path that should never exist, and a host that answers 200 there is not believed.

| Standard | What we look for | Website hosts | MCP and API hosts | Providers |
|---|---|---|---|---|
| [Protected Resource Metadata](https://apis.io/standards/protected-resource-metadata/) (RFC 9728) | `/.well-known/oauth-protected-resource` with a `resource` | 5,068 | 2,397 | 7,788 |
| [Dynamic Client Registration](https://apis.io/standards/dynamic-client-registration/) | `registration_endpoint` in the metadata | 3,329 | 1,910 | 4,895 |
| [Client ID Metadata Document](https://apis.io/standards/client-id-metadata-document/) | `client_id_metadata_document_supported: true` | 2,425 | 920 | 3,914 |
| [auth.md](https://apis.io/standards/auth-md/) | an `agent_auth` block in the metadata | 431 | — | 432 |
| [Token Exchange](https://apis.io/standards/token-exchange/) (RFC 8693) | the token-exchange grant type | 88 | 223 | 299 |
| [ID-JAG](https://apis.io/standards/id-jag/) | the ID-JAG grant profile or token type | 26 | 121 | 139 |
| [CIBA](https://apis.io/standards/ciba/) | `backchannel_authentication_endpoint` | 13 | 91 | 102 |
| [AAuth](https://apis.io/standards/aauth/) | `/.well-known/aauth-*.json` with an `https` issuer | 3 | 1 | 4 |

The trend comes from the website census, which we have run the same way for weeks, comparing root documents only. Between 7 and 20 December, as a share of the hosts that answered, Protected Resource Metadata went from 9.8% to 11.1%, Dynamic Client Registration from 6.1% to 7.4%, CIMD from 4.9% to 5.4%, and ID-JAG from 0.04% to 0.06%. Every row grew.

## What the table says

**The client-identification half of the interop scenario has shipped.** CIMD is advertised by 3,914 providers. It is not one vendor's default, either. Shopify issues the metadata for 510 of the website hosts, about a fifth, and most of the rest issue their own. That is the half of the story Gartner called important, identifying an agent without pre-registering it, and it is already out in the world.

**The enterprise-managed half is further along than a lab.** ID-JAG, where the enterprise identity provider issues the assertion an agent exchanges for access, is advertised by 139 providers, about one for every 28 that advertise CIMD. Look only at websites and you find 26; 121 of the 147 hosts are MCP servers. And the names are the workplace tools an enterprise would want governed first: Notion, Asana, Linear, Miro, monday.com, Datadog, Figma, Canva, ClickUp, Mixpanel, PostHog, Postman, Ramp, Navan, Brex, PagerDuty, Vercel and WorkOS among them. That is the Gartner scenario, IdP to agent to MCP server, already advertised in production by the SaaS your employees use.

**The MCP plumbing underneath is the widest layer.** Protected Resource Metadata at 7,788 providers and Dynamic Client Registration at 4,895 are what the MCP authorization specification asks for today. CIMD is how the next revision avoids registering every client with every server, and you can watch that move happening in these numbers.

## What these numbers are not

They are a floor. We only see what a provider publishes at its own public domain, so an internal IdP, a private gateway or an enterprise tenant on someone else's domain is invisible to us. An advertised capability is also not the same as a production integration. Some of the CIMD count is a platform default rather than a decision a provider made. I would rather say that plainly than let a big number do the work.

What the numbers do have is names, dates and a history. Every count links to the providers behind it on APIs.io, and the census runs every week, so the next post can say what moved.

## The series

Over the next few weeks I am going to go through the table one standard at a time: who is behind CIMD, the 139 ID-JAG providers, the MCP authorization plumbing, the long tail of Token Exchange, CIBA and auth.md, and AAuth, the newest of them, where two of the four deployers we can find are APIs.io and API Evangelist. Then the gateways, since Gartner has an AI Gateway Magic Quadrant on the way: which of these documents do the gateway vendors serve on their own domains?

The data is free. The probe results are published every week at [apis.io/standards/measurements/](https://apis.io/standards/measurements/), and the [adopters file](https://apis.io/standards/measurements/adopters.json) is there for anyone who wants to cite it, analysts included. If you run one of these and we missed you, tell me and I will add the host to the probe.
