---
published: true
layout: post
title: 'Shorten Links, Create QR Codes And Track Clicks With Bitly'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/shorten-links-create-qr-codes-and-track-clicks-with-bitly.png
date: 2026-12-05 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Bitly
  - Digital Marketing Management
  - Marketing Management
  - Webhook & Event Subscription Management
  - Marketing
  - Link Management
---

If you put links in front of customers, in an email, on a flyer, in a social post or printed on a package, you probably want two things: a link that is short and looks like it belongs to your brand, and a way to know who clicked it and where they came from. Bitly does both, and it does it through an API, which means your own software, or an AI assistant working for you, can create those links and read the results directly instead of someone copying and pasting in a dashboard. I keep a profile of what Bitly offers on [APIs.io](https://apis.io/providers/bitly/), and this is the version for the business reader.

## What Bitly does

Bitly describes itself as a link management platform for creating, branding, routing and measuring short links, QR Codes and link-in-bio pages at scale. In plain terms, you hand it a long, ugly web address and get back a short one, ideally on your own branded short domain rather than bit.ly. You can turn links into QR Codes for print, group links into campaigns and channels so you know which effort drove which clicks, and see clicks and scans sliced by country, city, device, operating system, browser and referrer (the site that sent the visitor). Bitly's v4 API covers 94 operations, and it publishes its own OpenAPI definition, a machine-readable description of that API. You can find it at [bitly.com](https://bitly.com).

## What you can get done

### [Digital Marketing Management](https://apis.io/capabilities/digital-marketing-management/)

This is the everyday work of creating links and knowing what they did. With the API, a new product page, a newsletter or an order confirmation can get its short link automatically the moment it is published, and you can fix a link after it is already printed by changing where it points.

- `POST /shorten` shortens a long URL, on bit.ly or your own branded domain.
- `POST /bitlinks` creates a short link with a title, tags and other options in one step.
- `PATCH /bitlinks/{bitlink}` changes where an existing short link sends people, or archives it.
- `GET /bitlinks/{bitlink}` looks up a link's title, tags, destination and when it was created.
- `POST /expand` tells you what long URL a short link points to, without opening it.
- `DELETE /bitlinks/{bitlink}` removes a short link created by mistake, where Bitly allows it.

The [Bitlinks API](https://apis.io/apis/bitly/bitly-bitlinks-api/) also reads per-link click metrics by country, city, device and referrer, and the [QR Codes API](https://apis.io/apis/bitly/bitly-qr-codes-api/) creates dynamic and static QR Codes and reads their scans.

### [Marketing Management](https://apis.io/capabilities/marketing-management/)

Campaigns are how you answer the question "did the spring promotion work, and which channel carried it?" Bitly groups links into campaigns, and campaigns into channels such as email or social, so the clicks roll up to the effort that produced them.

- `POST /campaigns` creates a campaign to organize links across channels.
- `GET /campaigns` lists the campaigns you have set up.
- `PATCH /campaigns/{campaign_guid}` renames a campaign or changes its channels.
- `POST /channels` creates a channel and can put specific links into it.
- `GET /channels` lists the channels you can assign links to.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message Bitly sends to an address you choose when something happens, so your other systems hear about engagement without having to keep asking. This is how click activity can flow into a CRM or a reporting tool on its own.

- `POST /webhooks` sets up a webhook pointed at your own URL.
- `POST /webhooks/{webhook_guid}/verify` sends a test ping to confirm it is receiving events.
- `PATCH /webhooks/{webhook_guid}` changes the destination or pauses the webhook.
- `GET /organizations/{organization_guid}/webhooks` lists every webhook across your organization.
- `DELETE /webhooks/{webhook_guid}` removes one you no longer need.

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

If you or a partner build an app that connects to Bitly on behalf of users, `GET /apps/{client_id}` looks up that OAuth app's details from its client ID.

## Ask for it in plain language

Bitly is one of the providers where we have published conversational phrasing overlays. An overlay maps plain-language questions to the API operations that answer them, so an AI assistant knows which call to make when you ask it something. These are the kinds of questions the overlay connects to the operations above:

- How do I change where an existing short link redirects to?
- Can I shorten a link on my own branded domain instead of bit.ly?
- What long URL does a bit.ly short link point to?
- How do I create a campaign to organize links across channels?
- How do I get notified at my own URL when an event happens in Bitly?
- How can I test that my webhook endpoint is receiving events?

You can see how this works in the [Bitlinks API phrasing overlay](https://apis.io/overlays/bitly/bitly-bitlinks-api-phrasing-overlay/).

Bitly also runs its own [official MCP server](https://apis.io/apis/bitly/bitly-mcp-server/) with 25 tools. MCP, the Model Context Protocol, is a standard way for AI assistants to use a service's tools, so you can connect an assistant to your Bitly account and ask it to make links, build QR Codes or pull analytics for you.

## Getting started

Bitly is listed as freemium with self-serve signup, and it is a hosted service, so you call their endpoint rather than running anything yourself. Its pricing includes a Free With Ads plan at $0/month, and you can see the rest in the [pricing section of the Bitly profile](https://apis.io/providers/bitly/#pricing).

The [Bitly API reference](https://dev.bitly.com/api-reference) is the place to start building, and the [Bitly MCP documentation](https://dev.bitly.com/bitly-mcp/) covers connecting an assistant. On APIs.io, start from the [Bitly profile](https://apis.io/providers/bitly/), then the [Bitlinks API](https://apis.io/apis/bitly/bitly-bitlinks-api/), the [Campaigns API](https://apis.io/apis/bitly/bitly-campaigns-api/) and the [Groups API](https://apis.io/apis/bitly/bitly-groups-api/).

Pick the one link you share most often, put it on your own branded domain inside a campaign, and let the click data tell you where your customers really come from.
