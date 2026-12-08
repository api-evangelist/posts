---
published: true
layout: post
title: 'Send Money Instantly, Validate Cards And Control Card Spending With Visa'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-money-instantly-validate-cards-and-control-card-spending-with-visa.png
date: 2026-12-08 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Visa
  - Real-Time Payment Management
  - Card Transaction Processing Management
  - Cross-Border Payment Management
  - Payments
  - Fintech
---

Maybe you need to pay out a contractor, a seller or an insurance claim to a debit card in seconds rather than days. Maybe you want to check that a card is real before you store it, or let your customers set limits on where their card can be used. Those are business jobs, and Visa can do them through an API, a way for software (or an AI assistant working for you) to ask Visa to do the work directly. You can find everything I have catalogued about them on [their APIs.io profile](https://apis.io/providers/visa/).

## What Visa does

Visa is a global payment technology company. It connects consumers, businesses, governments and financial institutions so people can make purchases, transfer money and reach other financial services across a large network of partner banks. Alongside the network, Visa runs the [Visa Developer platform](https://developer.visa.com/), which exposes APIs for money movement (Visa Direct), merchant intelligence, account validation, transaction controls, foreign exchange, digital wallets and tokenization, the practice of swapping a real card number for a stand-in so the real one is never exposed.

## What you can get done

Each capability below is a business job, followed by the actual operations, the individual requests software sends to Visa to get that job done.

### [Real-Time Payment Management](https://apis.io/capabilities/real-time-payment-management/)

This is Visa Direct: moving money onto or off a card in near real time. It is what powers instant payouts to gig workers, marketplace sellers, and claim recipients, as well as pulling funds from a card to top up an account.

- `POST /visadirect/fundstransfer/v1/pushfundstransactions` sends money to a recipient's card.
- `POST /visadirect/fundstransfer/v1/pullfundstransactions` pulls money from a sender's card.
- `POST /visadirect/fundstransfer/v1/multipushfundstransactions` sends a batch of payouts in one request.
- `POST /visadirect/fundstransfer/v1/reversefundstransactions` reverses a transfer that should not have gone through.

### [Card Transaction Processing Management](https://apis.io/capabilities/card-transaction-processing-management/)

Before you trust a card, you can check it. And once a card is in use, you can let the cardholder decide what it is allowed to do. This is about fewer failed payments and less fraud.

- `POST /pav/v1/cardvalidation` checks that a card account is valid, including address and security code checks.
- `POST /vbs/dapi/v1/transactions/auth` retrieves authorization data, whether purchases were approved or declined, for registered cards.
- `POST /vctc/customerrules/v1/consumertransactioncontrols` creates spending rules for a card, such as blocking certain kinds of purchases.
- `GET /vctc/customerrules/v1/consumertransactioncontrols` reads back the rules currently in place.

### [Cross-Border Payment Management](https://apis.io/capabilities/cross-border-payment-management/)

If you pay suppliers or partners in other countries, Visa B2B Connect handles business-to-business payments across borders, with a status you can follow.

- `POST /vba/v1/payments` starts a cross-border payment.
- `GET /vba/v1/payments/{paymentId}` checks where that payment stands.
- `POST /vba/v1/payments/{paymentId}/acknowledge` acknowledges a payment once it arrives.

### [Payment Processing Management](https://apis.io/capabilities/payment-processing-management/)

For accounts payable teams paying suppliers with virtual cards, these operations send, resend, cancel and look up business payments along with their remittance details.

- `POST /vpa/v1/payment/ProcessPayments` processes supplier payments.
- `POST /vpa/v1/payment/GetPaymentDetails` retrieves the details of a payment.
- `POST /vpa/v1/payment/ResendPayment` resends a payment notice to a supplier.
- `POST /vpa/v1/payment/CancelPayment` cancels a payment.

### [Card Issuance Management](https://apis.io/capabilities/card-issuance-management/)

If you are a bank or fintech putting cards in customers' hands, these operations enroll cards, manage the customers who hold them, and help get cards into digital wallets.

- `POST /vcpe/v2/pan/enrollment` enrolls a card number into a Visa card program.
- `POST /universal/core/customers` creates a customer record.
- `GET /universal/core/cards/{vCardID}` retrieves a card.
- `DELETE /universal/core/cards/{vCardID}` removes a card.

Visa also offers a consent service for recording what a cardholder agreed to and revoking it later, covered under [Consent & Preferences](https://apis.io/capabilities/consent-preferences/), with operations like `POST /vcms/v1/consents` to save a consent and `POST /vcms/v1/consents/{consentID}/revoke` to withdraw it.

## Getting started

Visa runs a freemium model, and access to many of these APIs requires approval from Visa before you go live. It is a hosted service: you call Visa's endpoints, nothing to install. Plans and what they cost are summarised in the [Pricing section of the Visa profile](https://apis.io/providers/visa/#pricing). Each product has its own documentation, for example [Payment Account Validation authentication](https://developer.visa.com/capabilities/pav/docs-authentication), [Payment Account Reference inquiry](https://developer.visa.com/capabilities/visa-par-inquiry/docs) and [the pilot program getting-started guide](https://developer.visa.com/capabilities/vdp-pilot-program/docs-getting-started).

On APIs.io you can browse [the Visa profile](https://apis.io/providers/visa/) and individual APIs such as [Visa Resolve Online](https://apis.io/apis/visa/visa-resolve-online/) for disputes, [Visa Subscription Manager](https://apis.io/apis/visa/visa-subscription-manager/) for recurring payments, and [Visa Risk Manager](https://apis.io/apis/visa/visa-risk-manager/) for fraud controls.

Pick the one job that costs you the most time today, payouts, card checks or supplier payments, and start with the Visa API that does it.
