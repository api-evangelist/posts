---
published: true
layout: post
title: 'Track Orders And Handle Customer Returns Automatically With parcelLab'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/track-orders-and-handle-customer-returns-automatically-with-parcellab.png
date: 2026-12-30 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - parcelLab
  - Post-Purchase
  - Returns and Reverse Operations Management
  - Shipment Tracking Management
  - E-Commerce
  - Logistics
---

If you sell online, the work does not stop when the customer clicks buy. People want to know where their order is, they want a delivery date before they check out, and some of them will want to send it back. Answering all of that by hand, one email at a time, does not scale. [parcelLab](https://apis.io/providers/parcellab/) handles this post-purchase side of retail, and it does it through an API, which is a way for your software, or an AI assistant working for you, to ask parcelLab to do the work directly instead of someone clicking through a dashboard.

## What parcelLab does

parcelLab is a post-purchase experience platform based in Munich. Its job is to turn delivery and returns into a branded part of the customer journey instead of a cost center. The platform is organized into modules for the delivery promise before checkout, the messages customers get after they buy, the returns portal, and analytics on top of it all. parcelLab says retailers including IKEA, Hugo Boss and Dyson use it. It also runs a Model Context Protocol server, which is a standard way for AI assistants to plug into a service. You can learn more on the [parcelLab website](https://parcellab.com).

## What you can get done

### Keep every order trackable

The core of [post-purchase](https://apis.io/capabilities/post-purchase/) work is knowing the state of every order and being able to show it to the customer. You send parcelLab your orders and their trackings, and it gives you back status you can put in front of the customer on your own order status page.

- `POST /v4/track/orders/` creates a tracking order for a new order.
- `PUT /v4/track/orders/` creates or updates a tracking order without resending everything.
- `GET /v4/track/orders/{unique_id}/` looks up one order by its identifier.
- `GET /v4/track/orders/info/` gets the tracking status to show a customer.
- `GET /v4/track/orders/info-widget/` returns an order status widget image you can embed.

### Answer "where is my order?" with shipment tracking

[Shipment tracking](https://apis.io/capabilities/shipment-tracking-management/) is the question every support inbox gets. With the tracking data flowing into parcelLab, you can list which orders are being tracked, find one by its external reference, and refresh status live. You can also push your own milestones into the timeline, like "packed in the warehouse," with `POST /v4/track/events/`, which falls under [event capture](https://apis.io/capabilities/event-capture-and-status-management/).

- `GET /v4/track/orders/` lists the orders set up for tracking.
- `POST /v4/track/events/` sends your own shop or warehouse event into the tracking timeline.

### Make returns painless

[Returns and reverse operations](https://apis.io/capabilities/returns-and-reverse-operations-management/) is where a lot of retail margin quietly leaks. parcelLab lets your systems register a return for a customer, look it up later, change it, and add shipping labels, so the returns portal and your back office stay in step.

- `POST /v4/returns/return-registrations/` registers a customer return so they can send a parcel back.
- `GET /v4/returns/return-registrations/` lists the return requests customers have filed.
- `PATCH /v4/returns/return-registrations/{external_id}/` changes the status of an existing return.
- `POST /v4/returns/return-registrations/{external_id}/add-label/` adds another label to a return.
- `GET /v4/returns/document-templates/` lists the templates for return labels and packing slips.

### Promise a delivery date before checkout

A clear delivery date at checkout helps people decide to buy. [ETA prediction](https://apis.io/capabilities/eta-prediction-management/) is a single call: `GET /v4/promise/prediction/predict/` predicts delivery promise dates for a shopper.

### Ask customers how it went

[Customer feedback](https://apis.io/capabilities/customer-feedback-management/) closes the loop. `GET /v4/survey/survey/{id}/` fetches a survey's questions, `POST /v4/survey/survey/{id}/answer/` submits a customer's answers, and `GET /v4/survey/survey/{id}/answer/` reads them back.

## Workflows that put it together

A workflow is a recipe of several API calls run in order to finish one job. parcelLab's are written in Arazzo, an open format for describing those recipes:

- [Predict Delivery and Create Order](https://apis.io/arazzos/parcellab/parcellab-predict-then-create-order-workflow/) gets a pre-checkout delivery prediction, then creates the order it describes.
- [PUDO Lookup and Register Return](https://apis.io/arazzos/parcellab/parcellab-pudo-lookup-and-register-return-workflow/) finds a nearby drop-off point, then opens a return for the order.
- [Register Return and Collect Survey](https://apis.io/arazzos/parcellab/parcellab-register-return-and-survey-workflow/) creates a return, then records a survey response tied to it.
- [Send Event and Refresh Status](https://apis.io/arazzos/parcellab/parcellab-send-event-and-refresh-workflow/) pushes a warehouse event into the timeline, then refreshes the order status.
- [Resolve Config and Register Return](https://apis.io/arazzos/parcellab/parcellab-resolve-config-and-register-return-workflow/) picks the right return configuration, then registers the return with it.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to parcelLab's operations, so an assistant knows which call answers which question:

- How do I show a customer the tracking status of their order?
- How do I register a customer return so they can send a parcel back?
- Which return requests have customers filed in my account?
- What delivery promise dates can I predict for a shopper's IP address?
- Can I send my own custom events to parcelLab for tracking?

You can see how the mapping works in the [parcelLab Campaign API phrasing overlay](https://apis.io/overlays/parcellab/parcellab-campaign-api-phrasing-overlay/).

## Getting started

parcelLab is an enterprise product, delivered as a hosted service you call. For what it costs, see the [pricing section of the parcelLab profile](https://apis.io/providers/parcellab/#pricing). The [developer documentation](https://docs.parcellab.com/docs/developers/readme) and the [authentication guide](https://docs.parcellab.com/docs/developers/getting-started/authentication) are the place to begin, and the [parcelLab MCP server repository](https://github.com/parcelLab/parcellab-mcp-server) covers the AI assistant side. On APIs.io, start with the [parcelLab profile](https://apis.io/providers/parcellab/), then the [Return Registration API](https://apis.io/apis/parcellab/parcellab-return-registration-api/), the [Order API](https://apis.io/apis/parcellab/parcellab-order-api/) and the [Promise API](https://apis.io/apis/parcellab/parcellab-promise-api/). If returns are where your team loses the most time, start with the return registration calls and work outward from there.
