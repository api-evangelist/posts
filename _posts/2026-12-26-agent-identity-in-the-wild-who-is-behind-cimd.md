---
published: true
layout: post
title: 'Agent Identity in the Wild: Who Is Behind CIMD'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-who-is-behind-cimd.png
date: 2026-12-26 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Standards
  - Agent Identity in the Wild
---

In [the scoreboard](/2026/12/22/agent-identity-in-the-wild-the-scoreboard/) I counted 3,914 providers advertising [Client ID Metadata Documents](https://apis.io/standards/client-id-metadata-document/) (CIMD), the part of the OpenID Foundation interop that Gartner singled out: a way to identify an AI agent without pre-registering it with every server it calls. My first count was 2,406 website hosts, and the reason it was too low is the most interesting thing I learned putting this series together. It was too low twice, in fact.

## The first count looked in the wrong place

The weekly census reads OAuth authorization server metadata from each provider's **website** host. The companies you would expect to lead on agent identity mostly do not put it there. They run a separate MCP server on its own host, `mcp.notion.com`, `mcp.twilio.com`, `mcp.canva.com`, and that host's [Protected Resource Metadata](https://apis.io/standards/protected-resource-metadata/) points to the authorization server that does the work. Look only at `notion.com` and you find nothing.

So on 21 December I probed the 4,948 MCP, API and authorization-server hosts that APIs.io knows about, following each Protected Resource Metadata document to the authorization server it names. The same negative control applied: 21 hosts answered 200 on a path that should not exist and were dropped.

Then I found the second hole. My first pass looked for that metadata only at the root of each host. Many servers publish it under their endpoint's path instead (`mcp.sentry.dev/.well-known/oauth-protected-resource/mcp`), as RFC 9728 allows, and tell clients where it is in the `WWW-Authenticate` header of a 401. That is how an MCP client finds it, so it is now how we do: root, path, and header.

- **Website hosts advertising CIMD:** 2,406
- **MCP and API hosts advertising CIMD:** 920 more
- **Providers in the APIs.io catalog advertising CIMD on at least one host:** **3,914**, up from 3,164 counted by website root alone

Measuring only the website root missed about one provider in five, and it missed the biggest names. The weekly census now reads MCP hosts the same way, so this is the number going forward.

## Who they are

On MCP hosts alone, the list reads like the SaaS stack of a modern company: [Twilio](https://apis.io/providers/twilio/), [Notion](https://apis.io/providers/notion/), [MongoDB](https://apis.io/providers/mongodb/), [Postman](https://apis.io/providers/postman/), [PostHog](https://apis.io/providers/posthog/), [Canva](https://apis.io/providers/canva/), [LaunchDarkly](https://apis.io/providers/launchdarkly/), [Klaviyo](https://apis.io/providers/klaviyo/), [Airtable](https://apis.io/providers/airtable/), [ClickUp](https://apis.io/providers/clickup/), [Amplitude](https://apis.io/providers/amplitude/), [Braze](https://apis.io/providers/braze/), [Greenhouse](https://apis.io/providers/greenhouse/), [ElevenLabs](https://apis.io/providers/elevenlabs/), [Nylas](https://apis.io/providers/nylas/), [Lucid](https://apis.io/providers/lucid/) and Checkout.com among them, plus Sentry, Cloudflare, PayPal, Atlassian, Autodesk, Brex, Carta, Deel, PagerDuty and ShipStation, which only showed up once we looked under the path. On website hosts it is a different crowd: Hugging Face, drchrono, Stedi, Scalar, Loops, Dust, Zuplo, Exa, Matomo, Better Stack, G2, Apify, Laravel and Vercel.

Then there is the long tail. Of the website-host adopters, 1,018 sit in our *minimal* band and 622 in *emerging*: small companies, many of them a few months old, that shipped an MCP server with OAuth on a modern auth stack and got CIMD with it. CIMD is not something only the large vendors are doing. It is what you get by default if you build agent auth in 2026.

## Who issues it

I grouped every adopter by the `issuer` in its authorization metadata, to see whether a few platforms account for the whole number.

- **Shopify** issues the metadata for 510 website hosts and roughly a hundred more store hosts on the MCP side. These are Shopify stores, and 506 of the 510 also serve a [Universal Commerce Protocol](https://apis.io/standards/universal-commerce-protocol/) profile. That is Shopify turning on agent checkout across its merchants, and CIMD comes along with it.
- **WorkOS AuthKit** is the next largest identifiable issuer, at about 40 hosts, followed by Descope, Okta and a handful of others with two or three each.
- **Everyone else issues their own.** 1,828 of the 2,406 website hosts publish metadata under their own domain.

So the honest summary is: about a fifth of CIMD is one commerce platform's default, and the rest is broad, self-hosted, and growing.

## It is moving fast

Between the 7 and 20 December website censuses, 614 hosts started advertising CIMD and 63 stopped. As a share of the hosts that answered, it went from 4.87% to 5.35% in two weeks.

Two more things stand out:

- **CIMD is skipping a step.** 1,336 of the 2,406 website hosts advertise CIMD but no Dynamic Client Registration endpoint. Nobody is pre-registered and nobody self-registers; the client's URL *is* its identity. That is exactly the shift the MCP authorization work has been pushing toward.
- **It rides on MCP.** 2,152 of those hosts, 89%, also serve Protected Resource Metadata, the document an MCP client reads first.

## What this does not tell you

Advertising `client_id_metadata_document_supported: true` means the authorization server says it will fetch and trust a client's metadata document. It does not tell you what policy it applies once it has it, which is the part enterprises actually care about, and the part the [ID-JAG](https://apis.io/standards/id-jag/) half of the interop is for. That is the next post: the 139 providers that advertise ID-JAG, from Notion and Asana to Linear and Datadog, by name.

Every CIMD adopter is listed, with a link to the document we read, at [apis.io/client-id-metadata-document/](https://apis.io/client-id-metadata-document/). If you advertise CIMD and we missed you, tell me which host to look at.
