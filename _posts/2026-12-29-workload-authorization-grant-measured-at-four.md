---
published: true
layout: post
title: 'The Workload Authorization Grant, Measured at Four'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/workload-authorization-grant-measured-at-four.png
date: 2026-12-29 14:00:00 +0000
author: Kin Lane
tags:
  - OAuth
  - Identity
  - AI Agents
  - MCP
  - Standards
  - APIs.io
---

Most APIs can't tell you which agent made a call. They can tell you which API key or which OAuth `client_id` made it, and when a platform runs a thousand agents behind one key, that's the same thing as not knowing. You can't scope one agent, audit one agent or revoke one agent without touching all of them.

The [Workload Authorization Grant](https://standards.apievangelist.com/store/workload-authorization-grant/) (WAG) is an attempt to fix that. It's an [individual IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/), now at revision -02 from November, with authors from Anthropic, OpenAI, Okta, Defakto Security and Ping Identity. The idea is simple. A platform runs a Workload Identity Provider. An administrator at a third party's authorization server registers that provider once. From then on, the provider signs a short JWT naming one specific workload, the workload trades that JWT for an access token using the ordinary [RFC 7523](https://standards.apievangelist.com/store/private-key-jwt/) JWT bearer grant, and the authorization server decides what it gets by its own policy. There's no client registration per agent, and the server doesn't turn a workload away just because it hasn't seen it before.

It matters for MCP in particular. MCP's experimental [Workload Identity Federation](https://standards.apievangelist.com/store/mcp-workload-identity-federation/) extension is built on WAG, and agentgateway's repository already ships a WAG example. So we added WAG to the census this week, and the first pass is in.

## How I measured it

WAG has a discovery hook, which is what makes it measurable at all. An authorization server that supports it should list `urn:ietf:params:oauth:grant-profile:wag` in the `authorization_grant_profiles_supported` field of its [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) metadata, and then must also list the JWT bearer grant in `grant_types_supported`. That field comes from the [ID-JAG](https://standards.apievangelist.com/store/id-jag/) draft, WAG's sibling for acting on behalf of a user.

We already collect authorization server metadata for the catalog's agent onboarding work. I checked the 4,965 hosts that publish it, and followed the authorization servers named by 3,397 MCP servers in their protected resource metadata. A host counts when its metadata lists the WAG profile. Then I fetched each hit live, again, before writing this.

## Four, all self-run

Four authorization servers advertise WAG today:

- **[LogBrew](https://logbrew.co)**, an observability platform that pitches itself as agent-first: error tracking, APM and logs "your AI agent reads to fix bugs."
- **[Wayza](https://wayza.com)**, which offers to "give your AI a front door, for people and AIs." It is the only one of the four that also advertises ID-JAG, and it lists the JWT DPoP grant type next to the plain JWT bearer one.
- **[Sapiens Sintéticos](https://www.sapiensinteticos.com)**, a Brazilian AI learning and prototyping studio. Its metadata lives on `www`, so the bare domain redirects there.
- **[TextQL](https://textql.com)**, the one found through MCP. Its protected resource metadata at `app.textql.com` names `app.textql.com` as its authorization server, and that server lists WAG.

Each of the four lists the WAG profile and the JWT bearer grant together, the way the draft asks. Each runs its own authorization server. That's worth saying because the last time I measured an OAuth extension, [DPoP](https://apis.io/dpop/), one platform default accounted for most of the count. There's nothing like that here. No identity vendor has switched WAG on for its tenants, so every hit is somebody choosing to add it.

## What four means, and doesn't

This is a count of advertisements, not of working integrations. I didn't present a WAG grant to any of these servers, and the metadata saying a profile is supported is a claim, not proof. The census also only sees authorization servers on hosts the catalog knows about, so an adopter we don't track would be missed.

And it's early. WAG isn't a working group document. It was presented to the WIMSE working group, but it's still an individual draft, and its details can change between revisions. Anyone implementing it now is implementing a moving target.

Still, four is more than I expected for a draft that's two months past its latest revision. And look at who they are: small companies building for agents, three of them with MCP-shaped authorization already in place. That's exactly the population the MCP extension is aimed at. The big identity providers whose people co-wrote the draft don't show up yet. When one of them turns it on, this number will move in a step rather than a slope, the way DPoP did.

## Where to follow it

The count lives at [apis.io/workload-authorization-grant](https://apis.io/workload-authorization-grant/), listed under Agent Onboarding next to ID-JAG, and it refreshes with the weekly census. The page publishes even when the count is zero, because zero is a measurement too. The standard itself, with links to the draft, the editor's copy and the MCP extension, is in the [standards catalog](https://standards.apievangelist.com/store/workload-authorization-grant/).

If you run an authorization server that supports WAG and we missed you, publish the metadata and tell us where it lives. I'll add you to the next run.
