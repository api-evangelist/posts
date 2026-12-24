---
published: true
layout: post
title: 'Check Whether An API Governance Certificate Still Holds Before You Trust It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/check-whether-an-api-governance-certificate-still-holds-before-you-trust-it.png
date: 2026-12-24
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Governance
  - Trust
  - OpenAPI
---

Somebody hands you an API and a badge that says it passed governance. Maybe it's a vendor in a procurement review, maybe it's a team inside your company, maybe it's an agent deciding whether to wire itself to a tool it just found. The badge is only worth something if you can check it yourself, against the API as it exists today, without taking the word of the person holding it. That is the job of `verify_certificate` on the API Evangelist MCP server, and the REST operation behind it, `POST /governance/verify`.

The idea is simple. A governance certificate is issued for one specific API description. Verification takes the certificate and the API, recomputes what the certificate should be from the API, and tells you whether they still match. If the API drifted after the certificate was issued, or the certificate was made up, it fails. It is the consumer side of certification, and it is free.

## What I gave it

Issuing a real certificate is done by `certify_api`, which is a Pro capability. I called it to see, and it said so plainly: "The certify_api tool requires the API Evangelist Pro tier." So I don't have a genuine certificate to show you today, and I'm not going to fake one. What I can show you is the more interesting half of the story for a consumer: what happens when someone hands you a certificate that isn't real.

For the API I used the OpenAPI Initiative's [Petstore example](https://raw.githubusercontent.com/OAI/learn.openapis.org/main/examples/v3.0/petstore.yaml) from learn.openapis.org, passed by URL. Then I called `verify_certificate` three times with three forgeries of increasing effort:

1. An object that looks like a certificate: a version, a subject of `petstore`, a perfect score of 100, and a signature of `deadbeef`.
2. A bare string, `AEGC-petstore-2026`, the kind of ID someone might paste into a spreadsheet as "proof."
3. An object with a `sha256` hash, an issued date, an expiry date of June 1, 2026 (already past), and a score of 92.

## What came back

All three came back with the same verdict. Here is the first one:

```json
{
  "verdict": "malformed",
  "integrity": false,
  "expired": false,
  "recomputed": "",
  "cert": {
    "version": "1",
    "subject": "petstore",
    "score": 100,
    "signature": "deadbeef"
  },
  "daysLeft": null
}
```

The string version and the hashed-and-dated version returned the identical shape: `verdict: malformed`, `integrity: false`, an empty `recomputed`, and `daysLeft: null`. A perfect score written into the certificate counts for nothing. The fields that matter are `verdict` and `integrity`, and neither moved.

Two honest observations. First, the tool fails closed, which is what you want: it doesn't give partial credit to something that looks official. Second, the third forgery carried an expiry date six months in the past, and the response still says `expired: false`. That isn't the tool calling it current. It stops at "this isn't a certificate we issued" before it ever reads the dates, so `expired` is just a default. If you're building on this, branch on `verdict` first and only read `expired` and `daysLeft` when the verdict says the certificate is well formed. I'd rather the response left `expired` null in the malformed case, and I'm noting that for the roadmap.

The empty `recomputed` field tells you something too. On a genuine certificate, that's where the tool puts the value it computed fresh from the API you passed. Comparing that against the certificate is how drift gets caught: change one operation in the spec after certification and the two stop matching. With a forgery there's nothing to compare against, so it stays empty.

## What that makes possible

- **Procurement that checks rather than trusts.** When a vendor claims their API meets your governance bar, ask for the certificate and their current OpenAPI, and run the check yourself. It takes one call, and the vendor can't influence the answer.
- **An agent gate.** An agent can call `verify_certificate` before it adopts a new tool, and refuse anything that comes back with anything other than a valid verdict. It is read-only and has no side effects, which is what you want an agent calling on its own.
- **Drift alarms in CI.** Keep the certificate next to the spec in the repo and verify on every merge. The day someone changes the contract without re-certifying, the build tells you.
- **A trust badge that means something.** A certificate on a developer portal is decoration until a reader can verify it. This is the operation that lets them.

## Try it

`verify_certificate` is free. On the MCP server it lives at `https://mcp.apievangelist.com/mcp` (also on the lighter governance toolset at `https://mcp.apievangelist.com/mcp/governance`). Over REST:

```sh
curl -X POST https://api.apievangelist.com/v1/governance/verify \
  -H 'Content-Type: application/json' \
  -d '{"api":"https://raw.githubusercontent.com/OAI/learn.openapis.org/main/examples/v3.0/petstore.yaml",
       "certificate":"AEGC-petstore-2026"}'
```

The operation reference is in the [Governance API docs](https://developer.apievangelist.com/governance-api), and the MCP setup is in the [MCP server docs](https://developer.apievangelist.com/mcp-server). Issuing certificates with `certify_api` is Pro, and the [plans page](https://developer.apievangelist.com/plans/) covers that. Verifying them is free on purpose: whoever is asked to trust a certificate should be able to check it without paying.
