---
published: true
layout: post
title: 'Automate Hotel Reservations, Check-In And Guest Payments With Mews'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-hotel-reservations-check-in-and-guest-payments-with-mews.png
date: 2027-01-01 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Mews
  - Reservation & Booking Management
  - Booking Payment & Settlement
  - Guest Profile & Identity Management
  - Hospitality
  - Hotels
---

If you run a hotel, a hostel or a vacation rental, a lot of your day goes to the same handful of jobs: checking what is available, taking a booking, adding the guest's details, charging their card, checking them in and checking them out. Most of those jobs can be handed to software. Mews runs its property management system with an API, which is a way for other software, or an AI assistant, to ask Mews to do those jobs for you without anyone clicking through screens. I keep a profile of what Mews offers [on APIs.io](https://apis.io/providers/mews-com/), and this is a plain-language walk through what you can get done with it.

## What Mews does

[Mews](https://www.mews.com/) describes itself as a cloud-native hospitality operating system for hotels, hostels and vacation-rental properties. Mews says it was founded in Prague by Richard Valtr and Matthijs Welle, and that its platform brings together a property management system, point of sale, revenue management, embedded payments, a booking engine and a marketplace of third-party apps. Its open APIs, including the Connector, Booking Engine, Channel Manager, POS and Loyalty Partner APIs, are how the rest of a hotel's technology plugs into it.

## What you can get done

### [Reservation & Booking Management](https://apis.io/capabilities/reservation-booking-management/)

This is the core of the business: knowing which rooms are booked, by whom and for how much. Software can pull your reservations for a date range and price a stay before you commit to it.

- `POST /api/connector/v1/reservations/getAll/2023-06-06` lists reservations for a date range.
- `POST /api/connector/v1/reservations/price` gets the price of a reservation before booking it.
- `POST /api/connector/v1/reservations/getChannelManagerDetails` shows which channel manager details are stored for a set of reservations.

### [Direct Channel Distribution Management](https://apis.io/capabilities/direct-channel-distribution-management/)

Selling rooms and extras directly, on your own website, instead of through a travel site that takes a cut. The booking engine side of Mews answers the questions a guest asks before they buy.

- `POST /api/bookingEngine/v1/services/getAvailability` checks whether a service, like a room or a spa treatment, is available for a date range.
- `POST /api/bookingEngine/v1/reservations/getPricing` works out what a booking for a room category will cost for a given stay.
- `POST /api/bookingEngine/v1/availabilityBlocks/getAll` fetches a batch of availability blocks, the rooms held aside for groups or events.

### [Booking Payment & Settlement](https://apis.io/capabilities/booking-payment-settlement/)

Getting paid. Cards can be stored safely as tokens (a stand-in for the real card number) and charged against a reservation.

- `POST /api/connector/v1/creditCards/addTokenized` adds a guest's card to their profile.
- `POST /api/connector/v1/creditCards/charge` charges a guest's card for a reservation.
- `POST /api/connector/v1/creditCards/getAll` lists the cards stored for your customers.
- `POST /api/connector/v1/creditCards/disable` disables a card that was added to a customer.

### [Guest Profile & Identity Management](https://apis.io/capabilities/guest-profile-identity-management/)

Knowing your guests: who they are, who they are travelling with and what they still owe.

- `POST /api/connector/v1/customers/add` adds a new guest profile.
- `POST /api/connector/v1/customers/search` searches the guests active at your property.
- `POST /api/connector/v1/customers/getOpenItems` shows what a guest owes on their account.
- `POST /api/connector/v1/customers/getAll` pulls every customer profile.

### [Pricing & Rate Strategy Management](https://apis.io/capabilities/pricing-rate-strategy-management/)

Setting what you charge. Rates can be listed, created and adjusted from software, which is where revenue tools come in.

- `POST /api/connector/v1/rates/getAll` lists the pricing setups for your services.
- `POST /api/connector/v1/rates/set` creates a rate if it does not exist yet, or updates it if it does.
- `POST /api/connector/v1/rates/updateCapacityOffset` changes the capacity offset pricing on a rate.

Mews also covers loyalty programmes, vouchers and discounts, and guest identity documents for compliance, if you want to go further.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish one real job. These are the Arazzo workflows I have mapped for Mews:

- [Add Customer and Add Reservation](https://apis.io/arazzos/mews-com/mews-com-add-customer-add-reservation-workflow/) creates a guest profile, then books a reservation for that guest.
- [Check In Reservation](https://apis.io/arazzos/mews-com/mews-com-check-in-reservation-workflow/) finds a reservation, confirms it if needed, then checks the guest in.
- [Check Out Reservation](https://apis.io/arazzos/mews-com/mews-com-check-out-reservation-workflow/) finds a started reservation and checks it out, closing its bills.
- [Capture Credit Card Payment](https://apis.io/arazzos/mews-com/mews-com-capture-credit-card-payment-workflow/) finds a reservation and its guest, then charges a card.
- [Cancel Reservation](https://apis.io/arazzos/mews-com/mews-com-cancel-reservation-workflow/) finds a cancellable reservation and cancels it, optionally posting a fee.
- [Add Companion to Reservation](https://apis.io/arazzos/mews-com/mews-com-add-companion-to-reservation-workflow/) creates a companion guest profile and attaches it to a reservation.
- [Attach Identity Document](https://apis.io/arazzos/mews-com/mews-com-attach-identity-document-workflow/) finds a guest by name and attaches an identity document to their profile.

## Ask for it in plain language

I also publish conversational overlays, which map everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they map for Mews:

- "How do I check if a spa treatment is still available for a date range?"
- "How much will a booking for a room category cost for a given stay?"
- "How do I charge a guest's card for a reservation?"
- "What does a guest owe on their account?"
- "How do I add a new guest profile?"

You can see one of these, the [Account Notes phrasing overlay](https://apis.io/overlays/mews-com/mews-com-account-notes-api-phrasing-overlay/), on APIs.io.

## Getting started

Mews is a paid, hosted service: you call their endpoints, and what it costs is on the [pricing section of the Mews profile](https://apis.io/providers/mews-com/#pricing). The [Channel Manager API documentation](https://docs.mews.com/channel-manager-api) and its [concepts](https://docs.mews.com/channel-manager-api/concepts) page are the place to start reading. On APIs.io you can browse the [Mews profile](https://apis.io/providers/mews-com/), the [Channel Manager API](https://apis.io/apis/mews-com/mews-channel-manager-api/), the [POS API](https://apis.io/apis/mews-com/mews-pos-api/) and the [Loyalty Partner API](https://apis.io/apis/mews-com/mews-loyalty-partner-api/). Pick the one job that eats the most of your front desk's time, and start there.
