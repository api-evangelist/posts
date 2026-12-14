---
published: true
layout: post
title: 'Manage Orders, Shipments And Products In Your Online Store With Salla'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-orders-shipments-and-products-in-your-online-store-with-salla.png
date: 2026-12-14 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Salla
  - Logistics Operations Management
  - Item Master Data Management
  - Customer Data Management
  - Discount & Promotion Management
  - E-Commerce
  - Saudi Arabia
---

If you run an online store, most of your day goes on the same handful of jobs. You check which orders came in, ship them, keep the product catalog current, look after your customers and set up a discount when sales slow down. If your store runs on Salla, every one of those jobs can also be done through an API. An API is a way for software to ask Salla to do the work, so your own systems, a developer you hire or an AI assistant can call it for you instead of you clicking through the dashboard. You can see everything Salla publishes on its [APIs.io profile](https://apis.io/providers/salla/).

## What Salla does

[Salla](https://salla.dev) is an e-commerce platform based in Saudi Arabia that lets merchants launch, run and grow Arabic-first online stores without writing code. Beyond the dashboard, it offers a Merchant REST API, OAuth 2.0 authorization for partner apps, signed webhooks that announce what happens in a store, a contract for shipping and fulfillment apps, and the Twilight theme engine and JavaScript SDK for storefronts. The REST API is where the everyday store work happens, so that's what this post covers.

## What you can get done

### [Logistics Operations Management](https://apis.io/capabilities/logistics-operations-management/)

Getting orders out the door and handling what comes back. You can create a shipment for an order, track it, change it, cancel it if it shouldn't go out, and arrange a return when a customer sends something back.

- `GET /shipments`: list the shipments your store has created.
- `POST /shipments`: create a shipment for an order.
- `GET /shipments/{shipment_id}`: get one shipment's details and status.
- `POST /shipments/{shipment_id}/cancel`: cancel a shipment.
- `POST /shipments/{shipment_id}/return`: create a return for a shipment.

### [Consumer Commerce](https://apis.io/capabilities/consumer-commerce/)

The order book itself. You can see what came in, look inside any order, move it along from new to shipped to completed, and pull its history and invoices when a customer or your accountant asks.

- `GET /orders`: list store orders, filtered by status or date.
- `GET /orders/{order_id}`: get an order's details.
- `POST /orders/{order_id}/status`: change an order's status.
- `GET /orders/{order_id}/histories`: list an order's status history.
- `GET /orders/{order_id}/invoices`: list an order's invoices.

### [Item Master Data Management](https://apis.io/capabilities/item-master-data-management/)

"Item master data" just means your product catalog: the single record of what you sell, at what price, in which variants. Keeping it right through the API means a spreadsheet, a supplier feed or another sales channel can keep your store in step.

- `GET /products`: list or search products.
- `POST /products`: add a new product.
- `PUT /products/{product_id}`: update a product, such as its price.
- `DELETE /products/{product_id}`: delete a product.
- `GET /products/{product_id}/skus`: list a product's SKUs, the stock codes for each variant.

### [Customer Data Management](https://apis.io/capabilities/customer-data-management/)

Your customer list, kept in one place. You can add customers, look them up and keep their contact details current, which matters when the same person also shows up in your CRM or your support desk.

- `GET /customers`: list store customers.
- `POST /customers`: add a new customer.
- `GET /customers/{customer_id}`: get a customer's details.
- `PUT /customers/{customer_id}`: update a customer's details.

### [Discount & Promotion Management](https://apis.io/capabilities/discount-promotion-management/)

Coupons, the simplest lever you have for bringing a shopper back.

- `GET /coupons`: list discount coupons.
- `POST /coupons`: create a discount coupon.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to finish one job. Salla's are written in Arazzo, an open format for describing those recipes so that software and AI assistants can follow them.

- [Abandoned Cart Recovery](https://apis.io/arazzos/salla/salla-abandoned-cart-recovery-workflow/): find abandoned carts, look up the shopper and issue a recovery coupon.
- [Order Fulfillment](https://apis.io/arazzos/salla/salla-order-fulfillment-workflow/): read an order, create its shipment and advance the order status.
- [Monitor and Audit Orders](https://apis.io/arazzos/salla/salla-order-monitor-workflow/): list orders by status, then pull the full detail, history and invoices for one.
- [Upsert Product by SKU](https://apis.io/arazzos/salla/salla-product-upsert-workflow/): update a product if it already exists, otherwise create it.
- [Upsert Customer](https://apis.io/arazzos/salla/salla-customer-upsert-workflow/): update a customer if they exist, otherwise create them.
- [Catalog Taxonomy Setup](https://apis.io/arazzos/salla/salla-catalog-taxonomy-setup-workflow/): create a brand and a category, then a product assigned to both.

The abandoned cart recipe shows why this matters. It's three calls a person would never get round to doing by hand every day, but software can run them every hour.

## Ask for it in plain language

We also publish conversational overlays for Salla. They map plain questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "Which orders did my Salla store receive this month?"
- "How do I mark an order as shipped or completed?"
- "How do I arrange a return for a delivered shipment?"
- "How do I change the price of an existing product?"
- "How do I create a new discount code for my customers?"

You can see how one of them is put together in the [Salla Carts API phrasing overlay](https://apis.io/overlays/salla/salla-carts-api-phrasing-overlay/).

## Getting started

Salla is a hosted service with self-serve signup and a free trial, so you call its endpoints directly. For what it costs, see the [pricing section of the Salla profile](https://apis.io/providers/salla/#pricing). Salla's own documentation starts [here](https://docs.salla.dev/421119m0) and continues [here](https://docs.salla.dev/433804m0). On APIs.io, the [Orders API](https://apis.io/apis/salla/salla-orders-api/), [Customers API](https://apis.io/apis/salla/salla-customers-api/), [Coupons API](https://apis.io/apis/salla/salla-coupons-api/) and [Webhooks](https://apis.io/apis/salla/salla-webhooks/) are good places to start, all listed on the [Salla profile](https://apis.io/providers/salla/). Pick the one job that eats the most of your week, probably order fulfillment, and automate that first.
