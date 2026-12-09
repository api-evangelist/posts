---
published: true
layout: post
title: 'Your Best Docs Edit Disappears On The Next Build'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/your-best-docs-edit-disappears-on-the-next-build.png
date: '2026-12-27 21:00:00 +0000'
author: Kin Lane
tags:
  - OpenAPI
  - Overlays
  - Documentation
  - Fix Kits
---
Most OpenAPI documents are generated from code. That is a good thing for accuracy. The contract matches what the server does, because the server wrote it.

It is a bad thing for prose. Generated summaries come out as `Get Customers By Id`. Descriptions are blank or copied from a code comment nobody meant for the public. Examples are missing. So a technical writer, or a developer advocate, or someone like me, sits down and makes the contract readable. Better summaries. Real descriptions. Working examples.

Then the next build runs, and all of it is gone.

I have watched this happen at a lot of companies. The improvements get made by hand, in the published file, and the generator overwrites them a week later. Eventually people stop bothering. The contract goes back to being accurate and unreadable.

Agents read that contract more closely than any human ever did. An agent choosing between `Get Customers By Id` and `Get Customer By Id 1` has very little to go on. The words a writer added were exactly what it needed, and they lasted one release.

## What the catalog sees

In the [APIs.io](https://apis.io) scoring run of November 21st, effectively every provider the check applies to (100%, rounded) misses the check for publishing an OpenAPI Overlay. Nobody, in practice, is doing it yet.

That isn't a judgement on anyone. The Overlay specification is young. Most teams have never heard of it. But it solves exactly the problem above, and it is cheap to start.

## What good looks like

An OpenAPI Overlay is a separate, versioned file. It says: at these places in the contract, add this, change this, or remove that. A tool applies it to your generated document on every build.

So the generator stays the source of truth for structure. The overlay holds everything a human added for docs and for agents. Better summaries. Clear descriptions. Examples. Agent-facing hints. When the generator runs, the overlay runs after it, and your improvements are back in the published contract every single time.

It also gives those improvements a home of their own. They can be reviewed in a pull request. They can be owned by the docs team instead of the platform team. And they can be published, so a consumer can see exactly what was added on top of the generated contract.

## Why it matters

The check itself is worth 4 points on the Kin Score. The value is bigger than that. An overlay is the way most of the other fixes in this series survive. Error semantics, examples, rate-limit headers, distinct summaries. If your contract is generated, each of those fixes is safest as an overlay.

## The kit

The [OpenAPI Overlay fix kit](https://kits.apievangelist.com/kits/openapi-overlay/) is an afternoon of work. It gives you the exact rule the scorer runs and the pointer it reads. It walks through writing a first overlay against your own contract, applying it in your build, and publishing it where the catalog can find it. It includes a check so you know it passes before you publish.

A kit doesn't move a score. Publishing the overlay does, when the public pipeline reads it. Then request a re-check from your provider page.

If your docs team has stopped fixing the contract because it never sticks, this is the thing that makes it stick. [Start with the kit](https://kits.apievangelist.com/kits/openapi-overlay/).
