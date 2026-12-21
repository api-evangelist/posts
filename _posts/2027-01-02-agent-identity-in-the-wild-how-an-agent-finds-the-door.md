---
published: true
layout: post
title: 'Agent Identity in the Wild: How an Agent Finds the Door'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-how-an-agent-finds-the-door.png
date: 2027-01-02 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Standards
  - Agent Identity in the Wild
---

[CIMD](/2026/12/26/agent-identity-in-the-wild-who-is-behind-cimd/) and [ID-JAG](/2026/12/29/agent-identity-in-the-wild-the-id-jag-early-movers/) get the attention, because they are the parts the OpenID Foundation interop and Gartner wrote about. Neither one works unless an agent can first answer three duller questions about the server it is talking to: where is this server's authorization metadata, which authorization server do I talk to, and how do I get a client identity there. The [MCP authorization specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) answers all three with existing OAuth standards. This post is about how well the servers in the wild actually answer them, and about how I got it wrong the first time.

## Walking up to every door

On 21 December I took every hosted MCP endpoint in the APIs.io catalog, 7,590 of them on 7,510 hosts, and did what an MCP client does. Send an anonymous `initialize`. If the server says 401, read the `WWW-Authenticate` header for a `resource_metadata` pointer. Fetch that [Protected Resource Metadata](https://apis.io/standards/protected-resource-metadata/) (RFC 9728), or look for it at the locations the RFC defines. Follow its `authorization_servers` entry to the authorization server's own metadata (RFC 8414 or OpenID discovery), and read what registration it offers.

- **7,365** endpoints answered.
- **4,363** returned 200 to the anonymous `initialize` without asking for credentials. Many of these are open servers with public tools; some are web pages sitting at the URL. Either way, there was no door to find.
- **2,339** returned 401, the start of the OAuth dance. **2,032** of those named their metadata in the `WWW-Authenticate` header, which is what the spec asks for.
- **3,666 hosts, belonging to 3,634 providers,** served Protected Resource Metadata somewhere a client could find it.

## The metadata is mostly not where I was looking

This is the part I got wrong. The weekly census looked for Protected Resource Metadata at one place, the root of the host: `/.well-known/oauth-protected-resource`. Of the 3,666 hosts, only **1,291** publish it there. **2,229** publish it under the endpoint's path, `/.well-known/oauth-protected-resource/mcp`, which RFC 9728 explicitly allows for a resource that lives at a path. Sentry, Cloudflare, PayPal, Atlassian, Supabase, Zapier and Airwallex all do it that way, and a root-only probe reported every one of them as absent.

Another **146** point somewhere else entirely. Zoom's MCP server at `mcp.zoom.us` sends clients to metadata on `zoom.us`. Zillow's sends them to an AWS Bedrock AgentCore gateway with a Cognito user pool behind it. A client following the header gets there fine. Our census deliberately does not count metadata on a different host, because a header pointing at someone else's document is not the server vouching for itself, and I would rather undercount than credit the wrong party.

The fix is in the probe now: root, then the path, then the header, the way a client does it. It moved every number in this series. Protected Resource Metadata went from 7,361 to 7,912 providers, CIMD from 3,763 to 3,945 and ID-JAG from 112 to 142. The earlier posts carry the corrected figures. If you build a scanner for this, start from the `WWW-Authenticate` header and not from a well-known path, and you will skip my mistake.

## Then the authorization server

From the 3,666 metadata documents, 3,552 led to authorization server metadata I could read. The rest named an authorization server that did not answer at the standard locations, or named none at all. Some of that is surely my probe guessing the wrong form of an issuer URL with a path, so I will not call them all broken, but a client would be standing there with the same problem.

Who runs those authorization servers? For **83%** of the hosts, the authorization server is on the provider's own domain. The platforms behind the rest:

- **Shopify**, 260 hosts: storefront MCP servers, the same commerce rollout that drives a fifth of CIMD.
- **Supabase**, 85: products built on Supabase Auth's OAuth server.
- **WorkOS AuthKit**, 38.
- **Google**, 32: Google's own MCP servers for BigQuery, Calendar, Gmail, Drive, Sheets and the rest of its catalog.
- **Auth0**, 13. **Microsoft Entra**, 11. **Cloudflare Access**, **Descope** and **Amazon Cognito**, 5 each. **Okta**, 4.

The "own domain" share is an upper bound on independence. A provider that puts `auth.example.com` in front of Auth0 or WorkOS with a custom domain looks self-hosted from the outside, so the identity platforms' real share is larger than what is listed here.

## Then the client identity

The last question is how an agent gets a `client_id`. Across the 3,552 authorization servers:

- **1,814** offer only [Dynamic Client Registration](https://apis.io/standards/dynamic-client-registration/): the agent registers itself on the spot.
- **921** offer both DCR and [CIMD](https://apis.io/standards/client-id-metadata-document/).
- **621** offer only CIMD: the agent's URL *is* its identity, and nobody registers anything.
- **196** offer neither: the client has to be registered with the provider ahead of time.

That last group is short and full of names you know. **Google** (31 hosts) and **Microsoft** (Microsoft 365, Sentinel, Power BI, Dynamics 365) both run MCP servers with proper Protected Resource Metadata and require a client registered with them in advance. So do [HubSpot](https://apis.io/providers/hubspot/), Box, Zoom, X, Azure DevOps, Cisco Webex, Confluent, MuleSoft, Esri and Getty Images. Slack and Asana are in it too, and that is the most interesting pairing in the data: neither lets an unknown client register itself, and both advertise [ID-JAG](/2026/12/29/agent-identity-in-the-wild-the-id-jag-early-movers/). They are betting on the enterprise-managed path, where the customer's identity provider vouches for the agent, rather than on open registration.

For everyone building agents, those 196 are where "it works with any MCP server" stops being true. Your client needs an app registration at each one, and a user's IT department may have to approve it.

## 200 locked doors with no sign

One more number. **200** endpoints answered 401 with no `resource_metadata` in the header and no Protected Resource Metadata at any location a client would try. A human reading the docs can get in. An agent following the spec cannot, because the server never says where the authorization server is. If you run one of these, that is a one-header fix, and it is the cheapest agent-readiness improvement in this whole series.

## What this does not tell you

I did not authenticate to anything, so none of this says the flows work end to end, only that the servers describe them. The 200 responses are not all MCP servers; some are web pages at a URL our catalog recorded as an endpoint. And these are the MCP servers we know about, not every MCP server there is.

What it does tell you is that the plumbing under the interesting standards is wider than any single number in this series suggested, and it lives under paths and behind headers that a quick root check never sees. The per-provider documents are at [apis.io/protected-resource-metadata/](https://apis.io/protected-resource-metadata/) and [apis.io/dynamic-client-registration/](https://apis.io/dynamic-client-registration/), linked to the exact URL we read. Next in the series: the long tail of Token Exchange, CIBA and auth.md.
