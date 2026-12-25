---
published: true
layout: post
title: 'Receive, Retry And Route Webhooks Reliably With Hookdeck'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/receive-retry-and-route-webhooks-reliably-with-hookdeck.png
date: 2026-12-25 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Hookdeck
  - Webhook & Event Subscription Management
  - Tenant Provisioning & Lifecycle
  - Webhook
  - Event Infrastructure
---

If your business runs on tools like Stripe, Shopify, GitHub or Twilio, those services are constantly sending you notifications: an order was paid, a customer signed up, a shipment moved. Those notifications are called webhooks, and when one goes missing because your server was busy or down for a minute, an order never gets fulfilled or an invoice never gets marked paid. [Hookdeck](https://apis.io/providers/hookdeck/) catches, checks, queues and retries those messages for you, and everything it does can be driven through an API, a way for your own software, or an AI assistant acting for you, to set it up, watch it and fix it.

## What Hookdeck does

Hookdeck is a Toronto-based webhook and event-infrastructure company. Its Event Gateway sits between the services sending webhooks and your own systems, and it receives, verifies, queues, retries, transforms, filters, routes and observes those events. Alongside the REST Admin API it offers a command-line tool for local development, SDKs in several languages, a Terraform provider, and Outpost, an open-source project for sending webhooks out to your own customers. More at [hookdeck.com](https://www.hookdeck.com/).

## What you can get done

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

This is the big one. Hookdeck thinks in sources (where events come from), destinations (where they need to go) and connections (the route between them, with rules for retries, filtering and so on). Every event it receives is recorded, and every try at delivering it is an attempt you can inspect. That means when a customer says "I paid but nothing happened", you can find the event, see what went wrong, and send it again.

- `GET /attempts` lists the delivery attempts made for an event, including only the failed ones for a destination.
- `GET /attempts/{attempt_id}` shows what happened when a destination tried to take an event, including its response.
- `POST /retry` resends a failed event to its destination.
- `POST /publish` publishes an event to a topic so it fans out to everyone subscribed, through Outpost.
- `POST /operator-events/destinations` sends operational events about the system itself to a webhook or another destination.

### [Tenant Provisioning & Lifecycle](https://apis.io/capabilities/tenant-provisioning-lifecycle/)

If you send webhooks to your own customers through Outpost, each customer is a tenant with their own destinations.

- `PUT /tenants/{tenant_id}` creates or updates a tenant before adding their destinations.
- `GET /tenants` lists your tenants.
- `GET /tenants/{tenant_id}/portal` gives you a link to send a customer's admin to their own portal.
- `GET /tenants/{tenant_id}/token` gets a token scoped to one tenant for use in a browser.
- `DELETE /tenants/{tenant_id}` deletes a tenant and its destinations.

## Workflows that put it together

A workflow is a recipe of several calls in order, written in a standard format called Arazzo so software can follow it step by step.

- [Bulk Retry Failed Events](https://apis.io/arazzos/hookdeck/hookdeck-bulk-retry-failed-events-workflow/) previews what a bulk retry will touch, starts it, and waits until it finishes, which is what you want after an outage.
- [Investigate Event Delivery Attempts](https://apis.io/arazzos/hookdeck/hookdeck-investigate-event-attempts-workflow/) finds an event, lists its delivery attempts and reads the latest response.
- [Create an Inline Connection](https://apis.io/arazzos/hookdeck/hookdeck-inline-connection-workflow/) sets up a connection with its source and destination in a single call.
- [Bookmark and Replay an Event](https://apis.io/arazzos/hookdeck/hookdeck-bookmark-and-replay-event-workflow/) saves a known event and replays it on demand for testing.
- [Cancel a Pending Event](https://apis.io/arazzos/hookdeck/hookdeck-cancel-pending-event-workflow/) finds a queued event and stops it from being delivered.

## Ask for it in plain language

Our conversational overlay maps everyday questions to the operation that answers them, so an assistant knows which call to make. These are the kinds of things you can ask:

- How do I resend a failed event to a destination?
- Can I list only failed attempts for one destination?
- What happened when a destination tried to deliver an event?
- How do I create a tenant before adding destinations?
- How do I send a tenant admin to the portal?

Each question points at one of the operations above, so the answer comes from a real call rather than a guess.

## Getting started

Access is freemium with self-serve signup, and it is a hosted service, so you call Hookdeck's endpoint. The Developer plan is always $0/month, and the other plans are in the [pricing section of the APIs.io profile](https://apis.io/providers/hookdeck/#pricing). Hookdeck's [API documentation](https://hookdeck.com/docs/api), plus its guides to [sources](https://hookdeck.com/docs/sources) and [destinations](https://hookdeck.com/docs/destinations), are the place to begin.

The [Hookdeck profile on APIs.io](https://apis.io/providers/hookdeck/) gathers it all, including the [Connections API](https://apis.io/apis/hookdeck/hookdeck-connections-api/), the [Events API](https://apis.io/apis/hookdeck/hookdeck-events-api/) and the [Sources API](https://apis.io/apis/hookdeck/hookdeck-sources-api/).

Point one webhook you depend on through Hookdeck first, and see what you have been missing.
