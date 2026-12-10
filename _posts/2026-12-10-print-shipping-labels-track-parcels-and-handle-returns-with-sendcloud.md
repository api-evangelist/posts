---
published: true
layout: post
title: 'Print Shipping Labels, Track Parcels And Handle Returns With Sendcloud'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/print-shipping-labels-track-parcels-and-handle-returns-with-sendcloud.png
date: 2026-12-10 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Sendcloud
  - Logistics Operations Management
  - Shipment Tracking Management
  - Post-Purchase
  - Order Fulfilment Management
  - Shipping
  - E-Commerce
---

If you sell online in Europe, the work that piles up after the "buy" button is shipping: pulling in orders, picking a carrier, printing the label, telling the customer where their parcel is, and dealing with the returns that come back. [Sendcloud](https://apis.io/providers/sendcloud/) can do all of that through an API, which is a way for your software, or an AI assistant working for you, to ask Sendcloud to do the job directly instead of you clicking through a dashboard for every parcel.

## What Sendcloud does

Sendcloud is a shipping platform for e-commerce, headquartered in Eindhoven in the Netherlands. Sendcloud describes itself as Europe's leading shipping platform, connecting merchants to carriers like DHL, DPD, UPS, GLS, FedEx, PostNL and Royal Mail, along with commerce, warehouse and marketplace integrations across the UK, the Netherlands, Belgium, France, Germany, Austria, Italy and Spain. Its APIs cover the whole fulfilment lifecycle, from orders to shipments, tracking, documents and returns. You can read more on the [Sendcloud website](https://www.sendcloud.com).

## What you can get done

### [Ship orders and get labels](https://apis.io/capabilities/logistics-operations-management/)

This is the heart of it. You hand Sendcloud a shipment and it announces it to the carrier, meaning it tells the carrier the parcel is coming and gets a label back. Your own shipping rules can choose the method for you, and you can check an address before you spend money on a label.

- `POST /shipments/announce` creates a shipment and announces it, returning the result in the same response.
- `POST /shipments` does the same thing in the background, so your system can carry on with other work.
- `POST /shipments/announce-with-shipping-rules` applies your shipping rules and defaults, then announces.
- `POST /addresses/validate` checks a shipping address before you create a label.
- `GET /shipments` lists the shipments you have created or imported.

### [Bring orders in from your shop](https://apis.io/capabilities/order-fulfilment-management/)

If your orders live in your own system, you can push them into Sendcloud so they are ready to ship, and keep them up to date when something changes.

- `POST /orders` creates or updates orders in a batch.
- `GET /orders` lists orders, filtered by things like status and date.
- `PATCH /orders/{id}` fixes a few fields on an order, such as the shipping address.
- `DELETE /orders/{id}` removes an order that was cancelled in your shop.

### [Tell customers where their parcel is](https://apis.io/capabilities/shipment-tracking-management/)

"Where is my order?" is the question every shop answers too often. Sendcloud can give you the tracking history for a parcel, and can even track parcels you shipped outside of Sendcloud.

- `GET /parcels/tracking/{tracking_number}` returns the latest tracking events for a parcel.
- `POST /parcels/tracking` registers an external parcel so Sendcloud can track it.
- `GET /tracking/{tracking_number}` returns the full status history of a parcel.

### [Handle returns](https://apis.io/capabilities/post-purchase/)

Returns are part of selling online. Sendcloud lets you create a return, check on it, and cancel it when the customer changes their mind.

- `POST /returns/validate` tests whether a return would be accepted, without creating it.
- `POST /returns` creates a return for a customer.
- `GET /returns` lists returns, for example the ones created in the last two weeks.
- `PATCH /returns/{id}/cancel` asks for a return to be cancelled.

### [See how your carriers are performing](https://apis.io/capabilities/operational-performance-management/)

Once you are shipping, you want to know which carriers actually deliver on time. Sendcloud reports measured transit times, the days it really takes a parcel to arrive.

- `GET /analytics/transit-times/carriers` returns transit-time statistics for a carrier.
- `GET /analytics/transit-times/shipping-options` does the same for one shipping option.
- `GET /insights/shipping-methods/transit-times` returns the average delivery time of a shipping method.

## Workflows that put it together

A workflow is a recipe: several API calls run in a set order to finish one job. These are written in Arazzo, an open format for describing those recipes, and here are a few for Sendcloud:

- [Announce a Shipment with Label](https://apis.io/arazzos/sendcloud/sendcloud-announce-shipment-with-label-workflow/) announces a shipment, verifies it and reads the link to its label.
- [Bulk Print Labels for Recent Parcels](https://apis.io/arazzos/sendcloud/sendcloud-bulk-print-labels-workflow/) finds parcels by status and requests one PDF of all their labels.
- [Create a Parcel and Track its Shipment](https://apis.io/arazzos/sendcloud/sendcloud-create-parcel-track-shipment-workflow/) creates a labelled parcel and checks tracking until it is on its way.
- [Announce a Shipment and Get its Return Portal URL](https://apis.io/arazzos/sendcloud/sendcloud-announce-shipment-return-portal-workflow/) ships a parcel and gets the link customers use to start a return.
- [Cancel a Shipment with Confirmation](https://apis.io/arazzos/sendcloud/sendcloud-cancel-shipment-workflow/) looks up a shipment, cancels it, and handles whether that happened right away or was queued.
- [Create a Return and Cancel It If Cancellable](https://apis.io/arazzos/sendcloud/sendcloud-create-return-cancel-if-cancellable-workflow/) only cancels a return while it still can be.

## Ask for it in plain language

You do not have to know any of the calls above. We publish a conversational overlay for Sendcloud that maps plain questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions it maps:

- "Where is my parcel right now?"
- "Can I check that a shipping address is valid before I create a label?"
- "How long does a carrier typically take to deliver my parcels?"
- "Which returns were created in the last two weeks?"
- "Can I insert many orders at once and update existing ones?"

You can see one of them in the [Sendcloud Address API phrasing overlay](https://apis.io/overlays/sendcloud/sendcloud-address-api-phrasing-overlay/).

## Getting started

Sendcloud is freemium with self-serve signup, and it is a hosted service, so you call their endpoint rather than running anything yourself. The [pricing section on APIs.io](https://apis.io/providers/sendcloud/#pricing) lists the plans, starting with a Free plan at €0/mo. The developer documentation covers [shipments](https://sendcloud.dev/api/v3/shipments/), [orders](https://sendcloud.dev/api/v3/orders/) and [shipping an order](https://sendcloud.dev/api/v3/ship-an-order/). On APIs.io you will find the full [Sendcloud profile](https://apis.io/providers/sendcloud/), plus the [Orders API](https://apis.io/apis/sendcloud/sendcloud-orders-api/), [Parcel Tracking API](https://apis.io/apis/sendcloud/sendcloud-parcel-tracking-api/) and [Labels API](https://apis.io/apis/sendcloud/sendcloud-labels-api/).

If shipping is eating your afternoons, start with the free plan and have your shop, or your assistant, announce one shipment through Sendcloud.
