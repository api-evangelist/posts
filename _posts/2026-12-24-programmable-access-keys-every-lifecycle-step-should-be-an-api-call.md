---
published: true
layout: post
title: 'Programmable Access: Keys, Every Lifecycle Step Should Be An API Call'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/programmable-access-keys-every-lifecycle-step-should-be-an-api-call.png
date: 2026-12-24 16:30:00 +0000
author: Kin Lane
tags:
  - Programmable Access
  - API Keys
  - Secrets
  - Security
  - APIs.io
---

The fifth area on [Programmable Access](https://programmable-access.apievangelist.com/) is [key management](https://programmable-access.apievangelist.com/key-management/): issuing, scoping, rotating, revoking and auditing credentials as API calls rather than tickets and calendar reminders. I [wrote recently](https://apievangelist.com/2026/11/28/key-and-token-rotation-needs-an-api-in-an-agentic-age/) that rotation via API is becoming mandatory. This area of the map is the fuller picture.

## The credential explosion

Once automation can sign itself up and authenticate, the number of credentials explodes: one per agent, per task, per environment. A shared key copied into a prompt or a config file is the most common failure I find. Rotation that needs a person, and revocation that waits for business hours, don't scale to that.

## What good looks like

- **Every lifecycle step is an API call.** Issue, scope, rotate, revoke and audit, with no console.
- **Rotation without downtime.** Overlapping keys, published JWKS and versioned secrets, so two keys work while clients switch.
- **Nothing long-lived to steal.** Short-lived, sender-constrained or keyless credentials: SPIFFE, `private_key_jwt`, DPoP, OIDC-backed signing.
- **The agent never holds the secret.** Credential brokers and vault injection keep the real secret out of the agent's context.
- **Leaks are handled automatically.** Secret scanning, automatic revocation and Shared Signals.

## The tooling is there

APIs.io holds more than fifty secrets, key management, workload identity and non-human identity providers, and a dozen of them ship MCP servers, including 1Password, Aembit, CyberArk, Britive and Azure Key Vault. The gap is on the other side: the APIs agents call still mostly hand out long-lived keys from a dashboard. I am also seeing providers move in the right direction, like Shopify letting apps opt in to expiring Admin API tokens early.

## Explore the map

The [keys page](https://programmable-access.apievangelist.com/key-management/) has 28 terms, the largest of the eight areas, covering issuance, dual active keys, revocation (RFC 7009), introspection (RFC 7662), certificate lifecycle, dynamic secrets and just-in-time access, along with the providers, skills and stories behind them. The whole map is at [programmable-access.apievangelist.com](https://programmable-access.apievangelist.com/), with the [landscape](https://programmable-access.apievangelist.com/landscape/) and [vocabulary](https://programmable-access.apievangelist.com/vocabulary/).

Next up is payment, the checkout form that is the next wall an agent hits.
