---
published: true
layout: post
title: 'Agent Identity in the Wild: The ID-JAG Early Movers'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-identity-in-the-wild-the-id-jag-early-movers.png
date: 2026-12-29 18:00:00 +0000
author: Kin Lane
tags:
  - Identity
  - Authentication
  - AI Agents
  - MCP
  - Enterprise
  - Standards
  - Agent Identity in the Wild
---

[CIMD](/2026/12/26/agent-identity-in-the-wild-who-is-behind-cimd/) answers *who is this agent* without anyone pre-registering it. It does not answer the question an enterprise actually asks, which is *should this agent get in, on behalf of this employee, under our policy*. That is the job of the [Identity Assertion JWT Authorization Grant](https://apis.io/standards/id-jag/) (ID-JAG), the second half of the OpenID Foundation interop that Gartner wrote up this month. The company's identity provider issues a signed assertion saying this user, through this agent, may reach this application; the application's authorization server exchanges it for an access token. The employee never sees a consent screen, and the security team never loses the ability to turn it off.

Gartner called that scenario the key to AI agents in the enterprise. Here is who has turned it on.

## 142 providers, and they are the work tools

On 20 and 21 December, 150 hosts belonging to 142 providers in the APIs.io catalog advertised ID-JAG in their OAuth authorization server metadata, all but one as an `authorization_grant_profiles_supported` entry of `urn:ietf:params:oauth:grant-profile:id-jag`. Only 26 of those hosts are websites. **124 are MCP servers.** ID-JAG is being shipped as the way an enterprise lets agents into a product's MCP server, which is precisely the Gartner scenario.

Read the list and it is the software an enterprise already runs:

- **Where work gets planned and written:** [Notion](https://apis.io/providers/notion/), [Asana](https://apis.io/providers/asana/), [Linear](https://apis.io/providers/linear-app/), [ClickUp](https://apis.io/providers/clickup/), [monday.com](https://apis.io/providers/monday-com/), [Slack](https://apis.io/providers/slack/), Granola and Pitch.
- **Where work gets drawn and designed:** [Figma](https://apis.io/providers/figma/), [Canva](https://apis.io/providers/canva/), [Miro](https://apis.io/providers/miro/), [Lucid](https://apis.io/providers/lucid/), Whimsical and Frontify, plus [Dropbox](https://apis.io/providers/dropbox/) for the files.
- **Where products get measured and run:** [Datadog](https://apis.io/providers/datadog/), [PagerDuty](https://apis.io/providers/pagerduty/), [Amplitude](https://apis.io/providers/amplitude/), [Mixpanel](https://apis.io/providers/mixpanel/), [PostHog](https://apis.io/providers/posthog/), Statsig, Axiom and Checkly.
- **Where software gets built and shipped:** [Postman](https://apis.io/providers/postman/), [Vercel](https://apis.io/providers/vercel/), [Supabase](https://apis.io/providers/supabase/), [SonarQube](https://apis.io/providers/sonarqube/), Hygraph, Zuplo, Bitrise and Qovery.
- **Where money and travel get spent:** [Ramp](https://apis.io/providers/ramp/), [Brex](https://apis.io/providers/brex/), [Navan](https://apis.io/providers/navan/) and [MYOB](https://apis.io/providers/myob/).
- **Where revenue teams work:** Common Room, Crossbeam, LeadIQ, 6sense, Semrush, BrightEdge, AlphaSense and Harmonic.
- **Where security and compliance live:** Drata, Opal Security and Bold Security.
- **The infrastructure itself:** [Amazon Connect](https://apis.io/providers/amazon-connect/) through the AWS MCP server, [SPS Commerce](https://apis.io/providers/sps-commerce/), and the identity vendors that sell this capability to everyone else, [WorkOS](https://apis.io/providers/workos/) and [Descope](https://apis.io/providers/descope/).

The rest is a long tail of AI-native products, from Exa, Dust, Firecrawl and Lovable to legal, real estate and healthcare tools like Briefpoint, b.well and Flume Health. The full list, with a link to the document we read for each one, is at [apis.io/id-jag/](https://apis.io/id-jag/).

## Mostly built in-house

The issuer in each authorization metadata document says who actually runs the authorization server. Most of the large names run their own: Notion, Asana, Linear, Figma, Slack, Datadog and the rest each issue under their own domain. Where a platform is doing it, it is **Auth0** for 11 hosts, followed by **Descope** and **WorkOS**. That matters for adoption: if ID-JAG lands as a checkbox in Auth0, WorkOS and Descope, the long tail gets it for free, the same way CIMD spread.

## It comes as a package

ID-JAG rarely arrives alone. Of the 150 hosts:

- **102** also advertise OAuth Token Exchange (RFC 8693), the grant ID-JAG is built on.
- **102** also offer Dynamic Client Registration.
- **99** also advertise CIMD.

These providers are not picking one model. They support today's MCP client registration, tomorrow's URL-based client identity, and the enterprise-managed path, all at once, and let the client choose.

## Who is not here yet

The absences are as informative as the list. I checked the MCP servers of Atlassian, HubSpot, Stripe, Intercom, Box, Webflow and Zoom directly on 21 December, and none advertises ID-JAG; most of them serve Protected Resource Metadata and several offer Dynamic Client Registration or CIMD, so the plumbing is there. Salesforce and GitHub did not serve authorization metadata at the hosts I tried. And the two companies that sit at the center of most enterprise identity, Microsoft and Google, both publish Protected Resource Metadata for their MCP servers, but neither advertises ID-JAG; both require a client registered with them in advance. If the enterprise-managed model is going to be the default, the next names to watch are the ones that own the IdP side and the biggest systems of record.

## What advertising does not prove

A grant profile listed in metadata means the authorization server says it will accept an ID-JAG. It does not tell us which identity providers it trusts, whether an enterprise has to opt in per tenant, or how many customers have actually wired it up. The interop event tested that it works; this census shows where it is offered. Neither one shows how often it is used, and I would rather say that than imply more.

What I can say is that the enterprise-managed half of agent authorization is not a lab exercise. It is advertised in production by the tools most knowledge workers have open right now. The next post goes underneath it, to the Protected Resource Metadata and client registration plumbing every one of these servers is standing on.

Two catalog notes from this one: `mcp.slack.com` was filed under Screenhero, the company Slack acquired in 2015, and `mcp.spscommerce.com` under one of SPS Commerce's retail customers. Those were our mistakes, and both are fixed. And the first draft of this post counted 112 providers, because our probe only looked for metadata at the root of each host; 30 more publish it under their MCP endpoint's path or alongside a single-page web app that our probe used to distrust, Brex, PagerDuty and Supabase among them. If you advertise ID-JAG and we missed you, tell me which host to look at.
