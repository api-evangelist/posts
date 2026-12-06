---
published: true
layout: post
title: 'Send Invoices, Take Payments And Pay People With PayPal'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-invoices-take-payments-and-pay-people-with-paypal.png
date: 2026-12-06 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - PayPal
  - Accounts Receivable Management
  - Subscription Lifecycle Management
  - Payment Initiation Management
  - Payments
  - Commerce
---

Most small businesses touch money in the same handful of ways. You send an invoice and chase it when it is late. You charge a customer at checkout, sometimes every month. You refund the occasional order, and you pay out to contractors or sellers. PayPal can do all of that, and it can do it through an API, a doorway your own website, accounting tool or an AI assistant can call so nobody has to log in and click through each step. I keep the full picture on the [PayPal profile on APIs.io](https://apis.io/providers/paypal/).

## What PayPal does

PayPal is a global online payment system that lets individuals and businesses send and receive money electronically. Its REST APIs cover payments, orders, subscriptions, invoicing, payouts, disputes, payment tokens, shipping tracking, transaction reporting, partner referrals and webhook notifications. You can learn more on the [PayPal website](https://www.paypal.com).

## What you can get done

### [Accounts Receivable Management](https://apis.io/capabilities/accounts-receivable-management/)

Accounts receivable is the money customers owe you. PayPal's invoicing lets software create, send and follow up on invoices, so a job management or CRM system can bill the moment work is finished.

- `POST /v2/invoicing/invoices` creates a draft invoice.
- `POST /v2/invoicing/invoices/{invoice_id}/send` sends it to the customer.
- `POST /v2/invoicing/invoices/{invoice_id}/remind` sends a reminder.
- `POST /v2/invoicing/invoices/{invoice_id}/payments` records a payment you received another way, such as a check.
- `POST /v2/invoicing/search-invoices` searches your invoices.

### [Subscription Lifecycle Management](https://apis.io/capabilities/subscription-lifecycle-management/)

If you sell a membership, a box or a software plan, you need recurring billing. PayPal models it as plans that customers subscribe to.

- `POST /v1/billing/plans` creates a plan.
- `GET /v1/billing/plans` lists your plans.
- `PATCH /v1/billing/plans/{id}` updates a plan.
- `POST /v1/billing/plans/{id}/activate` activates a plan.
- `POST /v1/billing/plans/{id}/deactivate` retires one.

### [Payment Initiation Management](https://apis.io/capabilities/payment-initiation-management/)

This is money moving: checkout orders coming in and payouts going out.

- `POST /v2/checkout/orders` creates an order at checkout.
- `GET /v2/checkout/orders/{id}` shows an order's details.
- `POST /v1/payments/payouts` sends a batch payout, for example to every contractor at month end.
- `GET /v1/payments/payouts/{id}` shows the status of that batch.
- `POST /v1/payments/payouts-item/{payout_item_id}/cancel` cancels a payout nobody has claimed.

### [Payments & Card Management](https://apis.io/capabilities/payments-card-management/)

Some businesses authorize a payment first and collect it later, when the item ships. These handle that and refunds.

- `POST /v2/payments/authorizations/{authorization_id}/capture` collects an authorized payment.
- `POST /v2/payments/authorizations/{authorization_id}/void` cancels an authorization.
- `POST /v2/payments/captures/{capture_id}/refund` refunds a captured payment.

### [Post-Purchase](https://apis.io/capabilities/post-purchase/)

Adding tracking numbers to transactions tells buyers where their order is, and helps if a dispute comes up later.

- `POST /v1/shipping/trackers` adds tracking information to a transaction.
- `POST /v1/shipping/trackers-batch` adds tracking to many transactions at once.
- `GET /v1/shipping/trackers/{id}` shows tracking information.

PayPal also covers [Consumer Payment Options](https://apis.io/capabilities/consumer-payment-options/) through saved payment tokens, so returning customers do not retype their details, and [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/), so your systems hear about payments and disputes as they happen.

## Getting started

Access is paid with self-serve signup, and PayPal runs it as a hosted service you call. PayPal charges per transaction rather than for the API itself; the profile lists PayPal Checkout for a domestic commercial transaction at 3.49% + fixed fee, and the rest is in the [pricing section](https://apis.io/providers/paypal/#pricing).

The [Orders API docs](https://developer.paypal.com/docs/api/orders/v2/), [Subscriptions API docs](https://developer.paypal.com/docs/api/subscriptions/v1/) and [Catalog Products docs](https://developer.paypal.com/docs/api/catalog-products/v1/) are the places to begin. On APIs.io, look at the [Invoices API](https://apis.io/apis/paypal/paypal-invoices-api/), [Orders API](https://apis.io/apis/paypal/paypal-orders-api/), [Payouts API](https://apis.io/apis/paypal/paypal-payouts-api/) and [Disputes API](https://apis.io/apis/paypal/paypal-disputes-api/).

Start with whichever money task eats the most of your week, usually invoicing, and let software send and chase those invoices for you.
