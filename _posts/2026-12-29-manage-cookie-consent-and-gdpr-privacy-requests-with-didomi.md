---
published: true
layout: post
title: 'Manage Cookie Consent And GDPR Privacy Requests With Didomi'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-cookie-consent-and-gdpr-privacy-requests-with-didomi.png
date: 2026-12-29 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Didomi
  - Privacy & Data Protection Management
  - Consent & Preferences
  - Tenant Identity Federation
  - Privacy
  - Regulatory Compliance
---

If you run a website or app that serves people in Europe, California or a growing list of other places, you have to ask visitors for permission before tracking them, remember what they said, prove it later, and honor requests to delete their data. Doing that by hand across a website, a mobile app and a smart TV app is not realistic. [Didomi](https://apis.io/providers/didomi/) handles consent and privacy preferences, and it exposes that work through an API, which lets your own systems, or an AI assistant, record consent, look it up and act on it automatically.

## What Didomi does

Didomi is a Paris-based consent and preference management platform. It helps publishers, advertisers, retailers and large enterprises collect, manage and act on people's privacy choices across web, mobile, connected TV and AMP. It covers GDPR, CCPA and the wider US state-law landscape, the IAB's consent frameworks (industry standards the ad industry reads), Google Consent Mode and more, through a single configuration. Besides the REST API it offers SDKs for web, iOS, Android and other platforms. More on the [Didomi website](https://www.didomi.io/).

## What you can get done

### [Privacy & Data Protection Management](https://apis.io/capabilities/privacy-data-protection-management/)

This is the record of what each person agreed to. Every time someone accepts or declines tracking, that is a consent event, and regulators can ask you to show it. Through the API you can log those events from any system and pull them back when you need to prove consent or fix a mistake.

- `POST /consents/events` logs a consent event for a user.
- `GET /consents/events` lists a user's consent events, filterable by regulation or status.
- `GET /consents/events/{id}` shows exactly what happened in one event.
- `PATCH /consents/events/{id}` corrects a mistake in an event.
- `DELETE /consents/events` removes several events at once.

### [Consent & Preferences](https://apis.io/capabilities/consent-preferences/)

Consent only means something if you know which cookies you are asking about. This capability keeps an inventory of the cookies each website sets, and issues tokens so a user's choices can travel with them.

- `GET /cookies` lists the cookies a property sets.
- `POST /cookies` adds a cookie to a property.
- `GET /cookies/{id}` shows a cookie's domain and lifetime.
- `POST /consents/tokens` creates a consent token for a user.

### [Tenant Identity Federation](https://apis.io/capabilities/tenant-identity-federation/)

For larger organizations, single sign-on (SSO) lets staff log in to Didomi with their company account.

- `GET /sso-connections` lists your SSO connections.
- `POST /sso-connections` sets up single sign-on for a group.
- `PATCH /sso-connections/{id}` changes an existing connection's sign-in URL.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish a bigger job. These are written in a format called Arazzo, so software can follow them step by step.

- [Data Subject Erasure Request](https://apis.io/arazzos/didomi/didomi-data-subject-erasure-workflow/) finds a user by your internal ID and fulfils a right-to-erasure request.
- [Deploy a Consent Notice](https://apis.io/arazzos/didomi/didomi-deploy-notice-workflow/) creates a consent notice, deploys it to production and confirms it.
- [Classify a Vendor and Register a Cookie](https://apis.io/arazzos/didomi/didomi-classify-and-register-cookie-workflow/) registers a cookie under a vendor category.
- [Create a Consent User and Assign an Internal ID](https://apis.io/arazzos/didomi/didomi-create-and-assign-consent-user-workflow/) links Didomi's record to your own customer ID.
- [Issue a Consent Token for an End User](https://apis.io/arazzos/didomi/didomi-issue-consent-token-workflow/) creates a user and issues a scoped token for them.
- [Create and Verify a Privacy Center](https://apis.io/arazzos/didomi/didomi-create-privacy-center-workflow/) sets up a privacy center and confirms it.

## Ask for it in plain language

We publish conversational overlays for Didomi that map everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "What consent events has a user given in my organization?"
- "How do I update a user's consent status by logging an event?"
- "Can I correct a mistake in a consent event?"
- "Which cookies does a property set?"
- "How do I set up single sign-on for an organization group?"

You can see one in the [Didomi Consents Events API phrasing overlay](https://apis.io/overlays/didomi/didomi-consents-events-api-phrasing-overlay/).

## Getting started

Didomi is a hosted, self-serve service. Their [pricing](https://apis.io/providers/didomi/#pricing) lists a Server-Side Tagging Free Plan you can try for free. Read the [authentication guide](https://developers.didomi.io/api-and-platform/introduction/authentication), then the [Web SDK](https://developers.didomi.io/cmp/web-sdk), [Android SDK](https://developers.didomi.io/cmp/mobile-sdk/android) or [iOS SDK](https://developers.didomi.io/cmp/mobile-sdk/ios) docs for wherever your users are. On APIs.io, browse the [Didomi profile](https://apis.io/providers/didomi/), the [consents/events API](https://apis.io/apis/didomi/didomi-consents-events-api/), the [Cookies API](https://apis.io/apis/didomi/didomi-cookies-api/) and the [Web SDK](https://apis.io/apis/didomi/didomi-web-sdk/).

If a privacy request landed in your inbox this month, the erasure workflow is the place to start.
