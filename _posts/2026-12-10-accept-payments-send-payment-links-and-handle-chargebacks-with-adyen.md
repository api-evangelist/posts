---
published: true
layout: post
title: 'Accept Payments, Send Payment Links And Handle Chargebacks With Adyen'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/accept-payments-send-payment-links-and-handle-chargebacks-with-adyen.png
date: 2026-12-10 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Adyen
  - Payment Initiation Management
  - Card Transaction Processing Management
  - Payments & Card Management
  - Payments
  - Fintech
---

If you run a business that sells online, in a store, or both, you eventually want the same few things: send a customer a link they can pay, take a card, refund it when something goes wrong, and deal with the occasional chargeback without a pile of manual work. Adyen does all of that, and it does it through an API, which is a way for your software (or an AI assistant working on your behalf) to ask Adyen to do the job for you. I have Adyen profiled on [APIs.io](https://apis.io/providers/adyen/), and this is a walk through what you can actually get done with it.

## What Adyen does

Adyen describes itself as a global payment company that gives businesses a single platform to accept payments from customers worldwide, covering credit cards, digital wallets and local payment methods in multiple currencies and countries. It also offers fraud prevention, data analytics and optimization tools. You can find them at [adyen.com](https://www.adyen.com/). On APIs.io they publish 25 APIs, which is a lot of surface, so I am going to stick to the jobs most businesses show up for.

## What you can get done

### [Get paid: payment links, checkout sessions and payouts](https://apis.io/capabilities/payment-initiation-management/)

This is the front door. You can send someone a link to a hosted payment page, check whether they paid it, or start a checkout session for your own site. The same capability covers sending money out, to a payee or between balance accounts.

- `POST /paymentLinks` creates a payment link you can email or text to a customer.
- `GET /paymentLinks/{linkId}` checks a link, including whether it has been paid.
- `PATCH /paymentLinks/{linkId}` expires a link early, handy when you sent one by mistake.
- `POST /sessions` starts a checkout session for Adyen's Drop-in or Components on your site.
- `POST /transfers` moves funds out of a balance account to a bank account or another balance account.

### [Take cards, capture them and handle disputes](https://apis.io/capabilities/card-transaction-processing-management/)

When a card is authorised, the money is held, not yet taken. Capturing is the step that actually collects it. This capability handles that, plus chargebacks, which is when a customer disputes a charge with their bank.

- `POST /payments/{paymentPspReference}/captures` captures an authorised payment, including less than the full amount.
- `POST /cancel` releases the hold on a card before you capture it.
- `POST /acceptDispute` accepts a chargeback instead of fighting it.
- `POST /defendDispute` defends a chargeback with a specific defense reason.

### [Adjust, refund and reuse saved payment details](https://apis.io/capabilities/payments-card-management/)

Things change after checkout. A tip gets added, an order gets returned, a customer subscribes.

- `POST /payments/{paymentPspReference}/amountUpdates` changes the authorised amount, for example to add a tip.
- `POST /refund` refunds all or part of a captured payment.
- `POST /listRecurringDetails` lists a shopper's stored payment details for recurring charges.
- `POST /voidTransaction` undoes a gift card or stored value transaction.

### [Verify the businesses and people you pay](https://apis.io/capabilities/kyc-customer-due-diligence-management/)

If you run a marketplace or platform, you have to know who your sellers are. KYC, short for "know your customer", is the identity checking regulators expect.

- `POST /documents` uploads an ID or proof of address for verification.
- `GET /documents/{id}` retrieves a document you uploaded earlier.
- `DELETE /documents/{id}` removes a document uploaded by mistake.
- `POST /updateAccountHolder` updates an account holder on the classic platform.

### [Get told when something happens](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is Adyen calling your system when an event happens, so you do not have to keep asking.

- `POST /createNotificationConfiguration` subscribes to platform event notifications.
- `POST /getNotificationConfigurationList` lists the subscriptions you have.
- `POST /deleteNotificationConfigurations` stops notifications going to an old URL.

## Workflows that put it together

A workflow is a recipe: several calls in a set order that finish one business job. These are written in Arazzo, a standard format for describing them, so software can follow them step by step.

- [Adyen Checkout Payment and Capture](https://apis.io/arazzos/adyen/adyen-checkout-payment-and-capture-workflow/) authorises a card payment then captures the authorised amount.
- [Adyen Checkout Payment and Refund](https://apis.io/arazzos/adyen/adyen-checkout-payment-and-refund-workflow/) makes a captured card payment then refunds all or part of it.
- [Adyen Checkout Payment and Amount Update](https://apis.io/arazzos/adyen/adyen-checkout-payment-and-amount-update-workflow/) authorises a card payment then adjusts the authorised amount.
- [Adyen Checkout Payment and Cancel](https://apis.io/arazzos/adyen/adyen-checkout-payment-and-cancel-workflow/) authorises a card payment then cancels the authorisation.
- [Adyen Create Checkout Session and Poll Result](https://apis.io/arazzos/adyen/adyen-checkout-session-create-and-poll-workflow/) creates a hosted checkout session and polls for its final status.

## Ask for it in plain language

We also publish conversational overlays for Adyen, which map plain questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "Has a customer paid the payment link I sent?"
- "Can I capture less than the authorised amount on a payment?"
- "Can I accept a chargeback instead of defending it?"
- "Can I increase an authorisation to add a tip or extra charges?"
- "How do I upload an ID or proof of address for KYC verification?"

You can see one in action in the [Adyen Accept Dispute API phrasing overlay](https://apis.io/overlays/adyen/adyen-acceptdispute-api-phrasing-overlay/).

## Getting started

Adyen is a hosted service, so you call their endpoints rather than running anything yourself. For cost, the [Pricing section of the Adyen profile](https://apis.io/providers/adyen/#pricing) lists card processing on Interchange++ at $0.13 + Interchange+ + 0.60% per transaction. The documentation worth starting with is the [Adyen API Explorer](https://docs.adyen.com/api-explorer/Account/6/overview) and the [webhooks guide](https://docs.adyen.com/development-resources/webhooks/). From there, look at the [Adyen profile on APIs.io](https://apis.io/providers/adyen/) and a few of the individual APIs, like the [Accept Dispute API](https://apis.io/apis/adyen/adyen-acceptdispute-api/), the [Authorise API](https://apis.io/apis/adyen/adyen-authorise-api/) and the [Adjust Authorisation API](https://apis.io/apis/adyen/adyen-adjustauthorisation-api/).

If getting paid is the job, start with a payment link: it is the smallest step that puts money in your account.
