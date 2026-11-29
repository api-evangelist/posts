---
published: true
layout: post
title: 'Take Restaurant Orders And Dispatch Local Deliveries With Uber Eats'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/take-restaurant-orders-and-dispatch-local-deliveries-with-uber-eats.png
date: 2026-11-29 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Uber Eats
  - Quick & Local Commerce
  - Logistics Operations Management
  - Food Delivery
  - Last Mile Delivery
---

If you run a restaurant, a grocery shop, or any business that sells things people want delivered today, you probably know the routine. Orders arrive on a tablet, someone retypes them into the register, the menu on the delivery app drifts out of sync with the one in the kitchen, and when you want to send a delivery from your own website you end up calling around for a driver. Uber Eats can take a lot of that off your plate, and it offers APIs for it. An API is a way for your own software, your point-of-sale system, or an AI assistant acting for you, to ask Uber Eats to do something directly, without anyone tapping through a tablet. I keep a profile of Uber Eats on [APIs.io](https://apis.io/providers/uber-eats/), and this is what it lets you get done.

## What Uber Eats does

Most people know Uber Eats as the app they order dinner from. Behind it, Uber publishes a family of developer APIs through the Uber Developer Portal that let restaurants, marketplace platforms, point-of-sale (POS) providers and logistics partners connect directly to Uber Eats and to Uber Direct. The Uber Eats side covers getting a store set up, its status and hours, menus, incoming orders, delivery, promotions and reporting. Uber Direct is the other half: it opens Uber's courier network to your business for on-demand, same-day delivery of your own orders, with quotes, tracking, proof of delivery and refunds. You can read more on the [Uber Eats website](https://www.ubereats.com/).

## What you can get done

### [Run your store and menu on Uber Eats from your own systems](https://apis.io/capabilities/quick-local-commerce/)

This is the restaurant side. Instead of keeping two menus in sync by hand and pausing the store from a tablet when the kitchen gets slammed, your POS or back-office software can do it. When you sell out of an item, it can come off the menu everywhere at once. When you change a price, it changes on Uber Eats too. A "store" here is one of your locations as Uber Eats sees it, and "upsert" just means create it if it is not there, or replace it if it is.

- `GET /eats/stores` lists the stores connected to your integration.
- `GET /eats/stores/{store_id}` returns the details for one store.
- `POST /eats/store/{store_id}/status` opens or pauses a store, for example during a rush.
- `GET /eats/stores/{store_id}/menus` retrieves the menu Uber Eats is currently showing.
- `PUT /eats/stores/{store_id}/menus` uploads your full menu in one go.
- `POST /eats/stores/{store_id}/menus/items/{item_id}` changes a single item's price, marks it sold out, or sets when it is available.

Incoming orders are handled by the [Order API](https://apis.io/apis/uber-eats/order-api/), which lets your system accept or deny an order, update its status and handle cancellations, so orders land in your kitchen system instead of on a separate screen.

### [Send your own deliveries with Uber's couriers](https://apis.io/capabilities/logistics-operations-management/)

This is Uber Direct, and it matters even if your customers never touch the Uber Eats app. If someone orders from your website, your phone line or your own app, you can ask Uber for a courier to carry it across town. "Last-mile delivery" is the industry phrase for this final trip from your door to the customer's. A "quote" is the price and timing Uber offers before you commit.

- `POST /customers/{customer_id}/delivery_quotes` asks what a delivery would cost and how long it would take.
- `POST /customers/{customer_id}/deliveries` books the delivery and sends a courier.
- `GET /customers/{customer_id}/deliveries` lists your deliveries.
- `GET /customers/{customer_id}/deliveries/{delivery_id}` checks where one delivery stands.
- `POST /customers/{customer_id}/deliveries/{delivery_id}` updates a delivery, such as a changed drop-off note.
- `POST /customers/{customer_id}/deliveries/{delivery_id}/cancel` cancels one.

Around that, the [Refund API](https://apis.io/apis/uber-eats/uber-direct-refund/) handles refund requests on completed deliveries, and the [Courier Pick & Pack API](https://apis.io/apis/uber-eats/uber-direct-pick-and-pack/) supports deliveries where the courier shops for the customer, including substitutions. Uber also sends [webhooks](https://apis.io/apis/uber-eats/webhooks/), which are messages pushed to your software the moment something happens, such as a new order or a courier arriving, instead of your software having to keep asking.

## Getting started

Uber Eats is listed as freemium with self-serve signup, and access is granted through OAuth 2.0 client credentials issued from the Uber Developer Portal. OAuth client credentials are simply a pair of keys your software uses to prove who it is. For what it costs, see the [Pricing section of the Uber Eats profile](https://apis.io/providers/uber-eats/#pricing). The reference documentation for each suite lives in the Uber Developer Portal, alongside the keys.

On APIs.io you can browse the [Uber Eats profile](https://apis.io/providers/uber-eats/) along with individual APIs such as the [Menu API](https://apis.io/apis/uber-eats/menu-api/), the [Integration Activation API](https://apis.io/apis/uber-eats/integration-activation/), the [Delivery BYOC API](https://apis.io/apis/uber-eats/delivery-byoc/) for businesses with their own drivers, and the [Reporting API](https://apis.io/apis/uber-eats/reporting/) for reconciling what you sold.

If you are retyping delivery orders into your register today, start by asking your POS provider whether it already connects to the Uber Eats Order API, and let the orders flow straight into your kitchen.
