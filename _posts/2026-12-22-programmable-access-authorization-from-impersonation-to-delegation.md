---
published: true
layout: post
title: 'Programmable Access: Authorization, From Impersonation To Delegation'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-authorization-from-impersonation-to-delegation.png
date: 2026-12-22 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - Authorization
  - OAuth
  - Agents
  - APIs.io
---

The fourth area on [Programmable Access](https://programmable-access.apievangelist.com/) is [authorization](https://programmable-access.apievangelist.com/authorization/): deciding what an authenticated caller may do. Which grant, on whose behalf, with how much access, approved by whom, and for how long.

Authentication says who is calling. Authorization says what they get, and for agents that is the harder problem. An agent acts for a person, through a client someone else built, against an API that was designed with a person at a browser in mind.

## Five shifts

- **From impersonation to delegation.** An MCP server or agent forwarding the user's token upstream is an antipattern. Exchange it (RFC 8693) for one that records "agent acting for user," and use transaction tokens inside the call chain.
- **From scopes to operations.** Scopes are too coarse, and an agent gets far more than its task needs. Rich Authorization Requests (RFC 9396) ask for something like "pay 45 EUR to this account," and AAuth uses OpenAPI operationIds as the vocabulary for per-operation grants.
- **From standing access to just-in-time.** Access is requested for the task, time-boxed and removed. Zero standing privileges.
- **From one consent screen to ongoing approval.** A person approves one risky call mid-task, through CIBA or step-up, rather than everything up front.
- **From code to policy.** Decisions move into policy engines like OPA and Cedar that can be audited and changed without a redeploy.

## Where OAuth already helps

Client credentials is the headless flow and the easiest for automation once a client exists. The device authorization grant lets a person approve on their phone while a CLI or agent waits. OAuth 2.1 makes PKCE required and drops the implicit and password grants. The building blocks are mostly there. What I rarely find is an API that documents how they apply to an agent acting for someone.

## Explore the map

The [authorization page](https://programmable-access.apievangelist.com/authorization/) has 21 terms, from consent records and UMA to ReBAC and fine-grained authorization, plus the providers, MCP servers, skills and standards behind them, and stories from WorkOS, Kong, AWS, Solo.io and others. The full map, [landscape](https://programmable-access.apievangelist.com/landscape/) and [vocabulary](https://programmable-access.apievangelist.com/vocabulary/) are at [programmable-access.apievangelist.com](https://programmable-access.apievangelist.com/).

Next up is key management, where all of these credentials have to be issued, rotated and revoked.
