---
published: true
layout: post
title: 'Let Your Data Models Stand on Their Own'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/let-your-data-models-stand-on-their-own.png
date: '2026-12-24 13:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - JSON Schema
  - Data Models
  - Fix Kits
---
Inside almost every OpenAPI there's a data model. Customer, Invoice, Order, Shipment. Each one is carefully described, typed and documented. And each one is locked inside a document that also holds every path, parameter and response in your API.

That's fine if the only thing you want to do with your Invoice schema is read the API reference. It isn't fine if you want to validate a payload in a queue consumer, generate a type in another language, reference the same Invoice from an AsyncAPI document, or hand an agent the one schema it needs to build one valid object. Every one of those has to load your whole contract and dig the schema out.

## One file per resource

The fix is simple. Pull each resource schema out into its own JSON Schema file, with its own `$id`. Now anyone can point at it directly. Your events, your second API and your partner's integration can all share the same definition. And publishing one file per resource shows that your data model is decomposed, not one catch-all blob.

The JSON Schema checks in the APIs.io Kin Score look for exactly that. Does at least one API on your profile point to a JSON Schema? Does one API point to two or more, one per resource? Together they're worth 10 check points, and they're credited by who wrote the schemas.

## Where the market is

Of the providers these checks apply to, effectively 100% miss both as their own work. Our pipeline extracts schemas from many providers' OpenAPI documents, which is useful, but it's our extraction, not your publication. The credit goes further when the schemas come from you.

## What good looks like

[Tradeshift](https://apis.io/providers/tradeshift/) is the clearest example I found. It publishes JSON Schema for the OASIS UBL business documents its API exchanges, invoices, credit notes, orders and more, in its own public tradeshift-ubl-jsonschema repository. Our pipeline found them there. Anyone building against Tradeshift can validate an invoice against the same schema Tradeshift uses, without touching the API contract at all.

That's what standing on their own means. The schemas are useful even to someone who never calls the API.

## What the kit gives you

The [JSON Schema fix kit](https://kits.apievangelist.com/kits/json-schema/) covers both checks. It explains exactly what the scorer reads, why the pointer type has to be spelled just so, how schemas have to be grouped per API, and how authorship is decided, including a quirk with JSON files that the kit tells you how to handle. It includes an extraction script to pull schemas out of your OpenAPI, shows you how to publish and point to them, and includes a check script that tests your profile the way the scorer does.

It's an afternoon with the extraction script. Buying the kit doesn't move your score. Publishing the schemas does, when the public pipeline reads them.

Your data models are good. Let them be used on their own. [Start here](https://kits.apievangelist.com/kits/json-schema/).
