---
published: true
layout: post
title: 'Connect Your App To Patreon And See Who Your Members Are'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/connect-your-app-to-patreon-and-see-who-your-members-are.png
date: 2026-12-17 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Patreon
  - Creator Monetisation
  - Creator Economy
  - Membership
---

If you make things for a paying audience, whether that is a podcast, a video series, a newsletter or artwork, and you use Patreon to collect membership money, you eventually want that membership to reach beyond Patreon. You want your website, your Discord, your course platform or your own app to know who is paying you and at what level, so members get what they paid for without you checking a list by hand. Patreon makes that possible through an API, a way for software, or an AI assistant working for you, to ask Patreon directly. I keep a profile of what they offer on [APIs.io](https://apis.io/providers/patreon/).

## What Patreon does

[Patreon](https://www.patreon.com/) is a membership platform that lets creators build income through tiered subscriptions, exclusive posts, community engagement and built-in payment processing. It serves video producers, podcasters, writers and visual artists, among others. Its API exposes campaigns, members, posts, tiers, benefits and webhooks, which are notifications Patreon sends to your system when something changes. It uses OAuth 2.0, the standard "sign in with" flow where a person approves your app without handing over their password.

## What you can get done

### [Link Patreon accounts and read your membership](https://apis.io/capabilities/creator-monetisation/)

The business outcome here is simple: your other tools can recognise your patrons and treat them accordingly. A fan clicks a button on your site, approves the connection on Patreon, and from then on your site knows who they are. On the creator side, the same connection lets you pull your campaigns and the members of each one, so you can unlock content, send a thank you, or reconcile who is paying.

- `GET /oauth2/authorize` starts the flow where a person approves your app's access to their Patreon account.
- `POST /api/oauth2/token` exchanges the approval for an access token, and refreshes it when it expires.
- `GET /api/oauth2/v2/identity` fetches the profile of the person who approved your app.
- `GET /api/oauth2/v2/campaigns` lists the campaigns you own.
- `GET /api/oauth2/v2/campaigns/{campaign_id}` gets the details of one campaign.
- `GET /api/oauth2/v2/campaigns/{campaign_id}/members` lists the members of a campaign, page by page.

Put those together and the most common creator integration falls out on its own: someone signs in with Patreon on your site, you check their identity against your campaign's members, and you show them what their tier includes.

## Ask for it in plain language

We publish a conversational overlay for this API, which maps everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of things you can ask:

- "What Patreon campaigns do I own?"
- "Who are the members of a Patreon campaign?"
- "How do I get a user's Patreon account linked to my app?"
- "Which Patreon account is my access token signed in to?"
- "Can I refresh an expired Patreon access token?"

You can read the mapping in the [Patreon OAuth2 phrasing overlay](https://apis.io/overlays/patreon/patreon-oauth2-api-phrasing-overlay/).

## Getting started

Patreon's API is a hosted service with self-serve signup on a freemium model; you register a client in your creator account and call their endpoints. Start with the [Patreon documentation](https://docs.patreon.com/) and the [OAuth section](https://docs.patreon.com/#oauth), which walks through the sign-in flow above. Cost details are in the [pricing section of their APIs.io profile](https://apis.io/providers/patreon/#pricing). On APIs.io you can browse the [Patreon API v2](https://apis.io/apis/patreon/patreon-api-v2/) and the [Patreon OAuth2 API](https://apis.io/apis/patreon/patreon-oauth2-api/), from the [Patreon profile](https://apis.io/providers/patreon/).

If you only build one thing, build the "sign in with Patreon" button: it is the piece every other member perk depends on.
