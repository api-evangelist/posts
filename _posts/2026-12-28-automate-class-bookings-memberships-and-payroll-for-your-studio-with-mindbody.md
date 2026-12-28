---
published: true
layout: post
title: 'Automate Class Bookings, Memberships And Payroll For Your Studio With Mindbody'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-class-bookings-memberships-and-payroll-for-your-studio-with-mindbody.png
date: 2026-12-28 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Mindbody
  - Customer Data Management
  - Consumer Commerce
  - HR Operations Management
  - Fitness
  - Wellness
---

If you run a yoga studio, gym, salon or spa, a lot of your week goes to booking people into classes, checking who has an active membership, taking payments and working out what each instructor earned. If you already use [Mindbody](https://apis.io/providers/mindbody/), much of that can be handled through its API, which is a way for other software, your website, a custom app, or an AI assistant, to read and act on your Mindbody data by making requests instead of someone clicking through screens.

## What Mindbody does

[Mindbody](https://www.mindbodyonline.com/) is a business management and consumer marketplace platform for fitness, beauty and wellness, providing scheduling, point of sale, client management, marketing and reporting for studios, gyms, salons and spas. Its Public API covers appointments, classes, clients, enrollments, sales, sites, staff, payroll and cross-site identity, and a Webhooks API pushes real-time notifications when things happen, a new booking, a sale, a client update, so your other systems hear about it right away.

## What you can get done

### [Customer Data Management](https://apis.io/capabilities/customer-data-management/)

Know who your clients are and what they have paid for, without digging through the front desk screen.

- `GET /public/v6/client/clientcompleteinfo` returns a client's full profile, including contracts, memberships and arrival programs.
- `GET /public/v6/client/activeclientmemberships` shows which memberships a client currently holds.
- `GET /public/v6/client/activeclientsmemberships` fetches active memberships for a whole batch of clients at once.
- `GET /public/v6/client/clientaccountbalances` shows how much a client has left on their account.
- `GET /public/v6/client/clientcontracts` lists the contracts a client has bought.

### [Consumer Commerce](https://apis.io/capabilities/consumer-commerce/)

Sell memberships, packages and gift cards wherever your clients are, not only at the desk.

- `GET /public/v6/sale/contracts` lists the recurring contracts and autopay options you can offer at a location.
- `GET /public/v6/sale/acceptedcardtypes` shows which card types your site accepts.
- `GET /public/v6/sale/alternativepaymentmethods` lists alternative payments allowed at a site.
- `GET /public/v6/sale/custompaymentmethods` lists custom payment methods you can take.
- `GET /public/v6/sale/giftcardbalance` returns a gift card's remaining balance.

### [HR Operations Management](https://apis.io/capabilities/hr-operations-management/)

Work out payroll from what actually happened instead of reconciling by hand.

- `GET /public/v6/payroll/commissions` reports commissions staff earned over a date range.
- `GET /public/v6/payroll/scheduledserviceearnings` reports what staff earned teaching classes or appointments.
- `GET /public/v6/payroll/tips` reports tips collected over a period.
- `GET /public/v6/payroll/timecards` shows who punched in and out, and for how long.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

Get told when something changes instead of checking.

- `POST /api/v1/subscriptions` creates a subscription for the events you care about.
- `PATCH /api/v1/subscriptions/{subscriptionId}` activates or reactivates it.
- `GET /api/v1/subscriptions` lists your subscriptions.
- `DELETE /api/v1/subscriptions/{subscriptionId}` stops one.

## Workflows that put it together

A workflow is a recipe of several API calls in order that completes a whole job. Mindbody's include:

- [Add client and book class](https://apis.io/arazzos/mindbody/mindbody-add-client-book-class-workflow/) creates a new client, finds an upcoming class and books them in.
- [Book appointment](https://apis.io/arazzos/mindbody/mindbody-book-appointment-workflow/) finds open availability and books an appointment into it.
- [Browse services and checkout](https://apis.io/arazzos/mindbody/mindbody-browse-services-checkout-workflow/) lists what you sell, checks out a cart and confirms the sale.
- [Client arrival check-in](https://apis.io/arazzos/mindbody/mindbody-client-arrival-checkin-workflow/) finds a client and logs their arrival at a location.
- [Client membership review](https://apis.io/arazzos/mindbody/mindbody-client-membership-review-workflow/) finds a client and reviews their active memberships.

## Ask for it in plain language

Our conversational overlays map everyday questions to these operations, so an assistant knows which call answers which. These are the kinds of questions they cover:

- Which memberships does a particular client currently hold?
- How much does a client have left on their account?
- What is the remaining balance on a gift card?
- How much commission did my staff earn over a date range?
- Which staff members punched in and out, and how many hours?

See one in the [Mindbody Appointment API phrasing overlay](https://apis.io/overlays/mindbody/mindbody-appointment-api-phrasing-overlay/).

## Getting started

Mindbody is paid software, and the [pricing section of the APIs.io profile](https://apis.io/providers/mindbody/#pricing) lists it as Starting at $79 USD/month per location. Calls use an API key plus your site ID, with optional sign-in through the [Mindbody Identity Service](https://signin.mindbodyonline.com/connect/authorize) for staff- and client-level actions. Read the [Public API documentation](https://developers.mindbodyonline.com/PublicDocumentation/V6) and the [Webhooks documentation](https://developers.mindbodyonline.com/WebhooksDocumentation), then browse the [Mindbody profile on APIs.io](https://apis.io/providers/mindbody/), the [Class API](https://apis.io/apis/mindbody/mindbody-class-api/) and the [Client API](https://apis.io/apis/mindbody/mindbody-client-api/).

If your front desk spends hours on bookings and membership checks, hand your developer or assistant the add-client-and-book-class workflow and start there.
