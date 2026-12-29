---
published: true
layout: post
title: 'Search Copart And IAAI Vehicle Auctions And VIN History With Apibara.tech'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/search-copart-and-iaai-vehicle-auctions-and-vin-history-with-apibara-tech.png
date: 2026-12-28 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Apibara.tech
  - Data & Reference Information Services
  - Automotive
  - Vehicle Auctions
---

If you buy, resell, ship or finance used and salvage vehicles, you probably spend a lot of time clicking through Copart and IAAI listings, looking up a VIN to see whether a car has been through auction before, and copying prices into a spreadsheet. [Apibara.tech](https://apis.io/providers/apibara-tech/) does that work through an API, which is a way for software, or an AI assistant acting for you, to ask for the same auction data and get clean, structured answers back without anyone clicking through pages.

## What Apibara.tech does

[Apibara.tech](https://apibara.tech/en) is an independent developer platform that provides structured vehicle auction data. It normalizes current and historical auction records from Copart and IAA/IAAI into consistent JSON, covering vehicle search, VIN and lot details, photos, prices, sale history, filter metadata, auction locations, shipping calculation and an image proxy. It offers a REST API and a hosted, read-only MCP server, which is the plug that lets AI assistants call it directly. One note so you don't get confused: it is not affiliated with the similarly named apibara.com blockchain indexer.

The catalog breaks it into focused APIs, including the [Vehicles API](https://apis.io/apis/apibara-tech/apibara-tech-vehicles-api/), the [Vehicle History API](https://apis.io/apis/apibara-tech/apibara-tech-vehicle-history-api/), the [Shipping API](https://apis.io/apis/apibara-tech/apibara-tech-shipping-api/) for auction-to-port delivery prices, and the [Change Stream API](https://apis.io/apis/apibara-tech/apibara-tech-change-stream-api/) for keeping your own copy in sync.

## What you can get done

### [Data & Reference Information Services](https://apis.io/capabilities/data-reference-information-services/)

The business outcome here is simple: know what a vehicle is, where it is being sold and what has happened to it at auction before, without manual research. A dealer can screen inventory before bidding, a shipper can quote from real lots, and a lender or inspector can check a VIN's auction past before signing off.

- `GET /vehicles` searches auction vehicles across Copart and IAAI, with filters like location, running condition and damage type.
- `GET /vehicles/{slugVin}` pulls the details for one vehicle: specs, photos, pricing and the lots tied to its VIN.
- `GET /vehicles/{slugVin}/history` returns the auction history a vehicle has had, so you can see if it has been sold before and for how much.

Around those, the other APIs fill in the edges: filter metadata so your search screens offer the right choices, auction facility locations, related and similar vehicles, resolving a vehicle straight from an auction URL, and checking your own usage against plan limits.

## Workflows that put it together

A workflow is a recipe of several API calls done in order, so a piece of software can complete a whole job instead of one step. Apibara.tech has two published as Arazzo workflows:

- [VIN auction research](https://apis.io/arazzos/apibara-tech/apibara-tech-vin-research.arazzo/) retrieves a supported vehicle record and then its retained auction history, which is the "tell me everything about this car" job.
- [Incremental vehicle-auction synchronization](https://apis.io/arazzos/apibara-tech/apibara-tech-incremental-sync.arazzo/) retrieves recently updated Copart and IAAI records page by page, so your own inventory system stays current.

## Ask for it in plain language

We publish conversational overlays that map everyday questions to the operations above, so an assistant knows which call answers which question. These are the kinds of questions they cover:

- What cars are for sale at Copart and IAAI auctions near a ZIP code?
- Can I find vehicles with a running-condition filter or damage type?
- Can I look up a car's auction history by VIN?
- What are the sale history and reserve price for a vehicle?
- Can I see every lot with the same VIN?

You can browse one of them, the [Change Stream API phrasing overlay](https://apis.io/overlays/apibara-tech/apibara-tech-change-stream-api-phrasing-overlay/), to see how the mapping works.

## Getting started

Access is freemium with self-serve signup, and the plans are laid out in the [pricing section of the APIs.io profile](https://apis.io/providers/apibara-tech/#pricing), which lists a Test plan at USD 0 monthly. The [API documentation](https://apibara.tech/en/products/vehicle-auction-data-api/docs) covers the REST side, and the [MCP server page](https://apibara.tech/en/vehicle-auction-mcp-server) explains how to connect an AI assistant. Start from the [Apibara.tech profile on APIs.io](https://apis.io/providers/apibara-tech/), then look at the [Vehicles API](https://apis.io/apis/apibara-tech/apibara-tech-vehicles-api/) and [Vehicle History API](https://apis.io/apis/apibara-tech/apibara-tech-vehicle-history-api/) pages.

If you look up auction vehicles by hand every week, sign up for the free test plan and run one VIN through the history call to see what you have been missing.
