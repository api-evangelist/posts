---
published: true
layout: post
title: 'The Machine Payments Protocol, Measured at Seven'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/machine-payments-protocol-measured-at-seven.png
date: 2026-12-24 14:00:00 +0000
author: Kin Lane
tags:
  - Payments
  - AI Agents
  - Machine Payments Protocol
  - x402
  - Standards
  - APIs.io
---

The [Machine Payments Protocol](https://mpp.dev/) is the newest answer to a question that keeps coming up in agent commerce: how does an API tell a machine what a call costs and take the money before doing the work? MPP's answer is an HTTP authentication scheme called `Payment`. The server answers `402 Payment Required` with a `WWW-Authenticate: Payment` header that says who is charging, which payment method to use, and what kind of payment it is. The client pays and retries with a credential. The specifications are [Internet-Drafts in a public repository](https://github.com/tempoxyz/mpp-specs), with a discovery extension that puts `x-payment-info` on the paid operations in an `/openapi.json`.

We had MPP in [the standards directory](https://apis.io/standards/machine-payments-protocol/) but were not measuring it. As of this week we are. Here is what the first pass found.

## How I measured it

I did not crawl 27,000 providers to find a handful. I probed the providers most likely to have adopted it: the 17 that tag themselves MPP, machine payments or Tempo, plus the 180 that tag themselves x402, the older protocol for payments over 402. That came to 196 distinct providers once I took out the one that appears in both groups.

For each one I called the operations its own OpenAPI documents, preferring the ones the spec marks as paid. No credentials and no payment. A provider counts as an adopter only when the response is a 402 *and* carries a `Payment` challenge with all four parameters the spec requires: `id`, `realm`, `method` and `intent`. A bare 402 doesn't count; plenty of APIs send one for billing reasons that have nothing to do with any protocol. Then every hit got a negative control, a request to a path that cannot exist on that host. A host that sends a payment challenge for nonsense is challenging everything, and that is not adoption.

I also fetched `/openapi.json` on each API host and looked for operations carrying `x-payment-info`. That is a declaration, not proof. A document can say a payment exists. Only a challenge shows it is being enforced. So I count those separately.

## Seven live, two declared

Seven providers answered with a valid MPP challenge, and all seven returned an ordinary 404 on the control path:

| Provider | Probed operation | Method |
|---|---|---|
| [PostalForm](https://apis.io/providers/postalform-com/) | `POST /api/machine/mpp/orders` | stripe |
| [Emboss](https://apis.io/providers/getemboss-ai/) | `POST /pay/fax`, `POST /pay/fill` | stripe |
| [Delx](https://apis.io/providers/delx-ai/) | `POST /api/v1/x402/gcd` | tempo |
| [Merit Systems](https://apis.io/providers/merit-systems/) (AgentCash) | `GET /api/organizations`, `POST /api/search` | tempo |
| [Counterparty Check](https://apis.io/providers/counterpartycheck-com/) | `POST /v1/check`, `POST /v1/screen` | tempo |
| [SCVD General Store](https://apis.io/providers/scvd-store/) | `GET /api/buy/pack` | evm |
| [Agent Ready](https://apis.io/providers/agent-ready-dev/) | `GET /api/x402/scan` | evm |

Two more, [LVL LTD CO](https://apis.io/providers/lvlltd-com/) and [Kann KI das?](https://apis.io/providers/kannkidas-de/), publish `x-payment-info` on an operation in their `/openapi.json` but did not challenge me when probed. Nothing answered with a payment challenge on every path.

## What the seven say

**The tag tells you very little.** Of the 17 providers that tag themselves MPP, machine payments or Tempo, one served it: PostalForm. The other six adopters came out of the x402 group. Saying you do machine payments is not the same as returning a challenge an agent can pay. This is the same gap I found with x402 itself: the tag shows interest, and the 402 shows adoption.

**MPP is landing on top of x402, not instead of it.** Six of the seven are providers already working with x402, and two of the paid routes still have `x402` in the path. Providers who built a pay-per-call endpoint for one protocol are adding the other to the same endpoint. For an API provider that is the sensible reading of where things stand: two challenge formats in front of the same paid operation, so that whichever client arrives can pay.

**The methods are already split three ways.** Three providers settle on Tempo, two on Stripe and two on an EVM chain. That is the part of MPP worth noticing. The challenge is the same for all of them; the `method` parameter is what changes. A client that understands the `Payment` scheme can at least read every one of these offers, even if it can only pay with some of them.

**Every one of them is a charge.** All seven challenges use the `charge` intent, one payment per request. None offered a session, the pay-as-you-go intent the spec also defines. Per-call pricing is where everyone starts.

**Seven is small, and it's real.** The x402 count across the same catalog stands at 23 verified providers. MPP is younger and a third the size. But every one of the seven answered a real request with a challenge a client could act on, and none of them is a host that challenges everything. That is a better place to start counting from than a press release.

## What happens next

The [MPP standard page](https://apis.io/standards/machine-payments-protocol/) on APIs.io will carry the seven as verified adopters, the same way the [x402 page](https://apis.io/standards/x402/) carries its 23. The repository is now one of the specifications tracked weekly in The Specification Layer, next to x402. The probe runs again on the next pass, and the two declared providers are the first ones I will be watching for a live challenge.

If you run an API that answers with a `Payment` challenge and it isn't on this list, the likeliest reason is that the paid operation isn't in the OpenAPI we have for you, and the probe only calls documented paths. Send it over and I will probe it.
