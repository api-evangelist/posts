---
published: true
layout: post
title: 'Verify Customers And Businesses Worldwide For KYC And KYB With Trulioo'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/verify-customers-and-businesses-worldwide-for-kyc-and-kyb-with-trulioo.png
date: 2026-12-23 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Trulioo
  - Identity Verification
  - KYC
  - KYB
  - Compliance
---

If you sign up customers or business partners in more than one country, you have probably run into the rules about knowing who they are. Banks, payment companies, marketplaces and lenders all have to check that a person is real (often called KYC, know your customer) and that a company is registered and legitimate (KYB, know your business). Doing that by hand, country by country, does not scale. [Trulioo](https://apis.io/providers/trulioo/) does these checks through an API, a way for your own sign-up flow, or an AI assistant acting for you, to send a name, an address or a registration number and get an answer back in the same step.

## What Trulioo does

[Trulioo](https://www.trulioo.com/) is a Vancouver-based global identity verification platform. It runs GlobalGateway, which Trulioo describes as a single-API gateway into 450+ data sources across 195+ countries, covering person verification, business verification, watchlist and PEP screening (checking whether someone is a politically exposed person), identity document checks, biometric face matching and fraud risk scoring. On top of that it offers Workflow Studio for low-code flows, reusable client profiles, webhooks, mobile and web capture tools, and an MCP server for AI assistants.

## What you can get done

### Check that a person or a business is who they claim

The [Identity Verification](https://apis.io/capabilities/identity-verification/) capability is where all of this lives. You send details about a person or a company, and Trulioo checks them against local data sources in that country.

- `POST /v3/verifications/verify` verifies a person's identity against local data sources, and can return a cleaned-up address.
- `POST /v3/verifications/documentverification/verify` checks ID documents and a selfie.
- `POST /v3/business/verify` verifies a business by its registration number, including its officers and addresses.
- `GET /customer/v2/profiles` lists the clients you have onboarded.
- `GET /customer/v2/profiles/{clientId}` shows the full profile and verification data for one client.

## Workflows that put it together

A workflow is a recipe of several calls made in order to finish one job, written down in the open Arazzo format so software can follow it. Trulioo's are mostly about getting the order right, because which fields and consents are required changes from country to country.

- [Configure And Verify A Person](https://apis.io/arazzos/trulioo/trulioo-configure-and-verify-person-workflow/) finds out which fields and consents a country needs, then runs the identity check.
- [Capture Detailed Consents And Verify](https://apis.io/arazzos/trulioo/trulioo-detailed-consents-and-verify-workflow/) pulls the full consent text to show your customer, then verifies with those consents recorded.
- [Document Verification With Liveness](https://apis.io/arazzos/trulioo/trulioo-document-verification-with-liveness-workflow/) checks a captured ID against a live selfie.
- [Business Search Then Verify (KYB)](https://apis.io/arazzos/trulioo/trulioo-business-search-and-verify-workflow/) searches for a company and verifies the best match.
- [Business Verify And Download Report (KYB)](https://apis.io/arazzos/trulioo/trulioo-business-verify-and-download-report-workflow/) verifies a business and downloads its registry report.
- [Async Verify And Poll For Completion](https://apis.io/arazzos/trulioo/trulioo-async-verify-and-poll-status-workflow/) submits a check that takes longer and waits for the result.

## Ask for it in plain language

Our conversational overlay maps everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions it maps:

- "How do I verify a person's identity against local data sources?"
- "How do I verify a company's registration number in a given country?"
- "Can I look up a business's officers and addresses from its registration number?"
- "Which end-client profiles exist in my workspace?"
- "How do I see the full profile and verification data for one client?"

You can see one in the [Trulioo Authentication API phrasing overlay](https://apis.io/overlays/trulioo/trulioo-authentication-api-phrasing-overlay/).

## Getting started

Trulioo is sold to enterprises, and it is a hosted service, so you call their endpoint. What we know about cost is in the [pricing section of the Trulioo profile](https://apis.io/providers/trulioo/#pricing). The developer reference covers [identity verifications](https://developer.trulioo.com/reference/identity-verifications), [configuration](https://developer.trulioo.com/reference/configuration-1) and the [connection API](https://developer.trulioo.com/reference/connection). On APIs.io, start from the [Trulioo profile](https://apis.io/providers/trulioo/), then the [Verifications API](https://apis.io/apis/trulioo/trulioo-verifications-api/), the [Business Verification API](https://apis.io/apis/trulioo/trulioo-business-verification-api/) and the [Identity Document Verification API](https://apis.io/apis/trulioo/trulioo-document-verification-api/).

If you onboard customers in several countries, list the countries you serve and walk the configure-and-verify workflow for each one before you talk to sales.
