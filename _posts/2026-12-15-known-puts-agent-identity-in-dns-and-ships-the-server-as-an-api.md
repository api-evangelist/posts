---
published: true
layout: post
title: 'Known Puts Agent Identity In DNS And Ships The Server As An API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/known-puts-agent-identity-in-dns-and-ships-the-server-as-an-api.png
date: 2026-12-15 16:30:00 +0000
author: Kin Lane
tags:
  - Agents
  - Identity
  - DNS
  - Open Source
  - Standards
  - Known
---
I get a steady stream of agent identity announcements, and most of them want to be the place every agent goes to get a name. [Known](https://dnsid.ai/) sent me one this week that takes a different route, and it is one I have more time for. Its [DNSid Developer Kit](https://www.globenewswire.com/news-release/2026/12/10/3419025/0/en/known-advances-open-infrastructure-for-ai-agent-accountability-with-dnsid-developer-kit.html) puts an agent's identity where we already put the identity of everything else on the web: in DNS, under the domain of whoever is responsible for it.

The idea is easy to explain. An agent gets a name under a domain an organization controls, something like `billing-agent.acme.example`. A TXT record at `_dnsid.billing-agent.acme.example` starts with `v=DNSid1`, borrowing the tag-and-value style of DKIM and DMARC, and points to the agent's keys, its current status, and an append-only log of everything that has happened to it — issued, keys rotated, retired, revoked. The record is signed by the organization's key, and DNSSEC strengthens it when it is there. A service receiving a request from an agent can check the signature on the request, look up the record, and see who stands behind the agent and whether it is still active. It is written up as an [IETF Internet-Draft](https://datatracker.ietf.org/doc/draft-ihsanullah-dnsid/), an individual submission for now, not something a working group has adopted.

What I like most is how little it tries to do. The draft lays out eight layers of agent identity, from ICANN and DNSSEC at the bottom to MCP and A2A at the top, and claims exactly one: the durable link between an agent and the organization accountable for it. It explicitly is not an authentication protocol, not a workload identity system, and not an authorization engine. OAuth, SPIFFE, OPA and the rest keep their jobs. That is the right instinct. Every agent standard I have watched fail tried to own the whole stack.

The kit is real, and it is on [GitHub under the Apache 2.0 license](https://github.com/dnsid-ai). There are [Python](https://github.com/dnsid-ai/dnsid-py), [Go](https://github.com/dnsid-ai/dnsid-go) and [TypeScript](https://github.com/dnsid-ai/dnsid-ts) SDKs, a [cookbook](https://github.com/dnsid-ai/dnsid-cookbook) of runnable recipes, a [cross-SDK conformance kit](https://github.com/dnsid-ai/dnsid-sdk-compliance), and the [Open DNSid Server](https://github.com/dnsid-ai/server), written in Go, that issues identities, publishes the signed records, and writes every lifecycle change to a C2SP tiled transparency log. It runs on your laptop beside CoreDNS with one `make up`. There is even a [plugin for the Claude Agent SDK](https://github.com/dnsid-ai/agent-sdk-plugin) that checks another agent's identity before every call and denies it unless the peer is active, which is where this gets interesting for anyone building agents today.

Since this is API Evangelist, I went and read the contract. The server publishes an [OpenAPI 3.0 document](https://github.com/dnsid-ai/server/blob/main/api/openapi.yaml) and serves it at `/openapi.json`. The lifecycle is all there: register an agent, read its status, prepare a log entry for issuance or a key rotation, submit a signed entry, and retire, revoke or cancel. Twelve operations, which is the right size for something meant to be boring infrastructure. Better still, the project's own decision records say the document is the source of truth: the server's handlers are generated from it, every request is validated against it, and a change to the API starts as a change to the document. That is contract-first, written down and enforced, which is what I keep asking everyone in the agent space to do.

My caveats are about the early days, not the design. The server is an early preview, and in the only mode it supports today the server holds the organization's signing key, so the accountable entity is trusting the registry it runs on. The draft is a single author's submission, and it shares the space with other DNS-based efforts like [DNS-AID](https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/) and [AID](https://datatracker.ietf.org/doc/draft-nemethi-aid-agent-identity-discovery/), so how they fit together is still to be worked out in the open. Known also spun out of Identity Digital, a domain registry, and a registry has an obvious interest in identity living in DNS. None of that makes it wrong. DNS is already the most widely deployed, most widely understood naming and delegation system we have, and building on it is a far better bet than one more proprietary agent directory.

I will be watching for the first organizations that publish `_dnsid` records for agents they actually run, and I will start looking for those records across the providers we track on [APIs.io](https://apis.io). If you build agents, run the server locally and walk the conformance suite. It is the quickest way to see what it would take for an agent of yours to prove who it works for.
