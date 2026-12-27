---
published: true
layout: post
title: 'Verify Customer Identity And Screen For Fraud And Sanctions With Socure'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/verify-customer-identity-and-screen-for-fraud-and-sanctions-with-socure.png
date: 2026-12-27 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Socure
  - Identity Verification
  - Regulatory Compliance Management
  - KYC
  - Fraud Prevention
---
If your business opens accounts, lends money, moves funds, or lets people sign up for anything regulated, you have to know who your customers are. That means checking that a person is real, that their ID is genuine, that they are not on a sanctions list, and that they stay off it after you approve them. Doing that by hand does not scale. [Socure](https://apis.io/providers/socure/) does this work through an API, which means your signup form, your back office, or an AI assistant can run the checks automatically while a customer is still onboarding.

An API is just a way for one piece of software to ask another to do a job. You do not need to build one to understand what it makes possible for your business.

## What Socure does

Socure describes itself as a digital identity verification and fraud-prevention platform for banks, fintechs, marketplaces, gaming operators and public-sector agencies. Its ID+ API bundles checks such as KYC (know your customer, the regulatory requirement to confirm who a customer is), document verification it calls DocV, fraud models, email, phone and address risk scoring, and global watchlist screening into a single call. On top of that sits RiskOS, its orchestration platform for building decision workflows. More on the [Socure website](https://www.socure.com/).

## What you can get done

### [Identity Verification](https://apis.io/capabilities/identity-verification/)

This is proving a person is who they say they are. A customer photographs their driver's license and takes a selfie, and Socure checks that the document is real and the face matches. For you, that means fewer fake accounts and a signup process that does not require someone in your office to eyeball every ID.

- `POST /api/3.0/devices/{deviceId}/documents` uploads a document image, such as the front of a driver's license or a selfie, into a verification session.

### [Regulatory Compliance Management](https://apis.io/capabilities/regulatory-compliance-management/)

Anti-money-laundering rules mean you must screen customers against sanctions and politically exposed person lists, not just at signup but continuously. Socure's watchlist monitoring keeps an eye on a customer after you approve them and raises an alert when something changes, so your compliance team works a queue instead of re-running checks.

- `POST /api/3.0/watchlist/monitoring/profiles` enrolls a customer's identity for continuous watchlist monitoring.
- `GET /api/3.0/watchlist/monitoring/alerts` lists alerts for profiles that matched a watchlist entry.
- `PATCH /api/3.0/watchlist/monitoring/alerts/{alertId}` records how an alert was handled, with notes.
- `GET /api/3.0/watchlist/monitoring/profiles/{profileId}` checks the current status of a monitored profile.
- `DELETE /api/3.0/watchlist/monitoring/profiles/{profileId}` stops monitoring a customer who has left.

## Workflows that put it together

A workflow is a recipe of several API calls made in order to finish a whole job. We describe these in Arazzo, an open format for writing those recipes down so software can follow them.

- [DocV Verify And Poll](https://apis.io/arazzos/socure/socure-docv-verify-and-poll-workflow/) creates a document check, uploads the ID and selfie, and waits for the result.
- [DocV Then Identity](https://apis.io/arazzos/socure/socure-docv-then-identity-workflow/) folds the document result into a full identity evaluation.
- [KYC Watchlist Enroll](https://apis.io/arazzos/socure/socure-kyc-watchlist-enroll-workflow/) screens an identity, then enrolls it in ongoing monitoring.
- [Fraud And Device Risk Screen](https://apis.io/arazzos/socure/socure-fraud-device-risk-screen-workflow/) checks for identity, synthetic and device fraud before enrolling a clean applicant.
- [Contact Risk Then Decision](https://apis.io/arazzos/socure/socure-contact-risk-then-decision-workflow/) scores email, phone and address risk before making a decision.
- [Bank Account Onboarding](https://apis.io/arazzos/socure/socure-bank-account-onboarding-workflow/) validates a funding account, then evaluates its owner.
- [Monitoring Offboard](https://apis.io/arazzos/socure/socure-monitoring-offboard-workflow/) removes monitoring when a customer leaves.

## Ask for it in plain language

Our conversational phrasing overlays map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they connect to Socure's API:

- "How do I keep a customer's identity under continuous watchlist monitoring?"
- "Which profiles triggered a watchlist match alert?"
- "How do I mark a watchlist match alert as reviewed?"
- "How do I upload a driver's license front for a DocV transaction?"
- "How do I stop monitoring an identity I enrolled?"

See one in the [Monitoring phrasing overlay](https://apis.io/overlays/socure/socure-monitoring-api-phrasing-overlay/).

## Getting started

Socure is a paid, hosted service, so you call its endpoint. The [pricing section of the APIs.io profile](https://apis.io/providers/socure/#pricing) shows what we found, including a Socure Launch plan listed with $1,000 in free monthly credits. Start with the [ID+ reference](https://developer.socure.com/reference/idplus), the [endpoint guide](https://developer.socure.com/docs/id-plus/endpoints-and-apis/api-endpoints), and the [RiskOS docs](https://help.socure.com/riskos/docs). Then browse the [Socure profile on APIs.io](https://apis.io/providers/socure/), including the [RiskOS API](https://apis.io/apis/socure/socure-riskos-api/), the [Monitoring API](https://apis.io/apis/socure/socure-monitoring-api/) and the [Transactions API](https://apis.io/apis/socure/socure-transactions-api/).

If you are onboarding customers by hand today, map your current checks against the KYC Watchlist Enroll workflow and see how much of it a single call could cover.
