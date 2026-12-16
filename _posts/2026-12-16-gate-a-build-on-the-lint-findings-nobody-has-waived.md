---
published: true
layout: post
title: 'Gate A Build On The Lint Findings Nobody Has Waived'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/gate-a-build-on-the-lint-findings-nobody-has-waived.png
date: 2026-12-16
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Governance
  - Linting
  - Waivers
---

Every API governance program I've watched reaches the same point. The linter is on, the build is gated, and a team has a finding they can't fix this sprint and won't fix next sprint. Someone with authority says "fine, waive it." Most teams then turn the rule off, add a disable comment, or keep a spreadsheet nobody reads. Six months later nobody knows which exceptions were sanctioned, which ran out and which point at code that no longer exists.

The fix is a waivers file: a list of sanctioned violations, each with a rule, a location, a reason and an expiry date, reconciled against the linter's output on every build. That's the job of `reconcile_waivers` on the API Evangelist MCP server, and of `POST /governance/waivers` on the REST API. It takes the waivers and the lint output and returns the effective failing set your build should gate on. I called it live today, and it did half of its job well. The other half needs work, and I'll show both.

## What I gave it

For lint output I used real findings. I ran `validate_api` against the [OpenAPI Initiative's Petstore example](https://raw.githubusercontent.com/OAI/learn.openapis.org/main/examples/v3.0/petstore.yaml) with the default catalog ruleset: 469 rules, 0 errors, 8 warnings and 234 info findings. I took four of the warnings: `info-contact` and `info-description` on `info`, plus `operation-description` and `operation-tag-defined` on `GET /pets`.

Then I wrote a waivers file with four entries, each built to test a different case:

- `info-contact`, expiring 2027-06-30: an ordinary active waiver.
- `info-description`, expiring 2026-11-30: already expired as of today.
- `operation-tag-defined`, expiring 2026-12-23: a week out, so it should show as expiring.
- `operation-operationId` on `POST /pets`, expiring 2027-03-31: a rule that didn't fire, so the waiver is stale.

`operation-description` has no waiver, so it should stay live.

## What came back

The row-level reconciliation, which decides what the build gates on, matched each finding to its waiver by rule and path:

```text
info-contact            waived
info-description        waived
operation-description   live
operation-tag-defined   waived

counts: total 4, waived 3, live 1, expiredResurfaced 0
```

`operation-description` is the one live finding, and that part is right. A build can gate on `live` and let a sanctioned exception through without turning off a rule for the whole estate.

The waiver health report is wrong in every case:

```text
info-contact          active  daysLeft 106  matched 3  stale false
info-description      active  daysLeft 106  matched 3  stale false
operation-tag-defined active  daysLeft 106  matched 3  stale false
operation-operationId active  daysLeft 106  matched 3  stale false

health: active 4, expiring 0, expired 0, stale 0
```

The `info-description` waiver expired on November 30th but is reported as active, and its finding is still marked waived instead of resurfacing as live. The waiver that expires next week isn't marked as expiring. Every waiver reports the same 106 days left and the same 3 matches, whatever its date or match. The `operation-operationId` waiver matched nothing but isn't reported as stale. It looks like the tool computes one value and copies it into every row.

I found two smaller problems. The schema accepts `waivers` as an object, but when I wrapped the list as `{"waivers": [...]}` I got a `500` with `waivers2.forEach is not a function` instead of a helpful `400`. Passing a bare array works. And the expiry key has to be `expires`. With `expiry`, `until` or `expiresAt`, every waiver silently became `permanent`, which is the opposite of what a governance team wants when a field name is wrong.

All of this needs fixing on our side. The expiry and stale checks are the reason to keep waivers in a file instead of a spreadsheet, so they have to be right.

## What that makes possible

The matching is already useful:

- **Gate on `live`, not on everything.** A CI step can lint, reconcile and fail only on findings nobody has signed off on, without anyone disabling a rule.
- **Keep exceptions next to the reason.** Each waiver carries who said yes and why, in the repository, in review, instead of in someone's inbox.
- **Let an agent reconcile before it reports.** An agent running `validate_api` can pass its findings through `reconcile_waivers` and tell a team only what's new, which keeps the noise down.

Once the expiry bookkeeping works, the fourth use follows: a weekly report of what's about to expire and what's gone stale, so exceptions keep getting decided instead of drifting.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp` (or the lighter `https://mcp.apievangelist.com/mcp/governance`), call `reconcile_waivers` with `waivers` as an array and `violations` as your lint output. Over REST:

```sh
curl -X POST https://api.apievangelist.com/v1/governance/waivers \
  -H 'Content-Type: application/json' \
  -d '{"waivers":[{"rule":"info-contact","path":["info"],"reason":"No owning team","expires":"2027-06-30"}],
       "violations":[{"code":"info-contact","severity":"warning","path":["info"]}]}'
```

The [Governance API reference](https://developer.apievangelist.com/governance-api) covers the operation, and the [MCP server docs](https://developer.apievangelist.com/mcp-server) cover wiring it into your agent. Until the expiry fix ships, use it for the waived and live split and check your dates yourself.
