---
published: true
layout: post
title: 'Verify Lithuanian ID Cards And Add Qualified Electronic Signatures With Tvarka'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/verify-lithuanian-id-cards-and-add-qualified-electronic-signatures-with-tvarka.png
date: 2026-12-23 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Tvarka
  - Qualified Electronic Signatures & Trust Services
  - Identity Verification
  - Privacy & Data Protection Management
  - eIDAS
  - Trust Services
---

If you do business in Lithuania, sooner or later you need two things from a customer: proof that they are who they say they are, and a signature on a document that will hold up legally. In the European Union the strongest form of that is a qualified electronic signature, often shortened to QES, which carries the same legal weight as a handwritten one. Most small firms send people off to a separate portal and hope they come back. [Tvarka](https://apis.io/providers/tvarka/) lets your own software do it, through an API, a way for your systems, or an AI assistant acting for you, to start an ID check or a signing and collect the result without anyone handling paperwork.

## What Tvarka does

[Tvarka](https://www.tvarka.pro/) runs a single REST API estate for Lithuanian eID authentication and qualified electronic signing. Its ATK API reads the Lithuanian identity card itself, either through a physical smart-card reader or an NFC tap on a phone, and adds standalone validation, timestamping and long-term-validation services that keep a signature checkable for years. Hosted signing ceremonies sit in a separate Tvarka Sign API. Tvarka describes the service as eIDAS-aligned (eIDAS is the EU regulation for electronic identity and trust services) and EU-resident, operated from Lithuania, and priced per successful operation with no subscription or minimum.

## What you can get done

### Get documents signed with a qualified signature

The [Qualified Electronic Signatures & Trust Services](https://apis.io/capabilities/qualified-electronic-signatures-trust-services/) capability is the heart of it: you send a document, the person signs with their ID card, and you get back a signed file.

- `POST /sign/requests` starts a card signing request, sending the document itself, a reference to it or just its hash.
- `POST /sign/{requestId}/certificate` passes the card's signing certificate so the signing can go ahead.
- `POST /sign/{requestId}/complete` submits the card's signature and finishes the signing.
- `GET /sign/{requestId}` checks whether the signing is done.
- `GET /sign/{requestId}/document` downloads the signed document.
- `POST /sign/{requestId}/cancel` cancels a signing you no longer need.

### Confirm a person's identity from their card

The [Identity Verification](https://apis.io/capabilities/identity-verification/) capability lets a customer prove who they are by using their ID card at a reader, and hands you back the verified identity.

- `POST /auth/requests` asks the person to authenticate with their card.
- `POST /auth/{requestId}/certificate` sends the card's certificate back to the server.
- `POST /auth/{requestId}/complete` proves the card signed the challenge and returns the verified identity.
- `GET /auth/{requestId}` checks whether the person has finished.
- `POST /auth/{requestId}/cancel` stops an authentication that is no longer wanted.

### Erase personal data when you are done with it

The [Privacy & Data Protection Management](https://apis.io/capabilities/privacy-data-protection-management/) capability covers the GDPR side, letting you delete what you no longer need to keep.

- `POST /auth/{requestId}/delete` erases one authentication request on demand.
- `POST /sign/{requestId}/delete` erases one signing request.
- `POST /erasure` erases all finished requests at once, optionally only up to a certain date.

## Workflows that put it together

A workflow is a recipe of several calls made in order to finish one job, written down in the open Arazzo format so software can follow it.

- [Authenticate a person with a Lithuanian eID card](https://apis.io/arazzos/tvarka/tvarka-atk-api-authenticate-eid-card/) runs the full ID check from request to verified identity.
- [Sign a PDF with a qualified electronic signature](https://apis.io/arazzos/tvarka/tvarka-atk-api-sign-pades-document/) takes a PDF through signing and downloads the signed copy.
- [Validate, timestamp and archive an existing signed document](https://apis.io/arazzos/tvarka/tvarka-atk-api-timestamp-and-archive/) checks a signed file, adds qualified timestamps and upgrades it for long-term keeping.

## Ask for it in plain language

Our conversational overlay maps everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions it maps:

- "How do I start a signing ceremony with a card reader?"
- "Has the card finished signing my request yet?"
- "Where do I download the signed document from?"
- "Has the user finished their card authentication yet?"
- "Can I erase an authentication request on demand for GDPR?"

You can see one in the [Tvarka Auth API phrasing overlay](https://apis.io/overlays/tvarka/tvarka-auth-api-phrasing-overlay/).

## Getting started

Tvarka is freemium with self-serve signup, and it is a hosted service, so you call their endpoint. Cost is per operation; the [pricing section of the Tvarka profile](https://apis.io/providers/tvarka/#pricing) lists native ATK authentication or signing at €0.07 per successful operation, excluding VAT. Read the [ATK API docs](https://atk.tvarka.pro/docs/) and the [Tvarka Sign API docs](https://sign-api.tvarka.pro/docs) before building. On APIs.io, start from the [Tvarka profile](https://apis.io/providers/tvarka/), then the [Tvarka ATK API](https://apis.io/apis/tvarka/tvarka-atk-api-tvarka-atk-api-api/), the [Tvarka Sign API](https://apis.io/apis/tvarka/tvarka-sign-api/) and the [Auth API](https://apis.io/apis/tvarka/tvarka-auth-api/).

If you are still emailing contracts to Lithuanian customers for a wet signature, try the PDF signing workflow on one real document first.
