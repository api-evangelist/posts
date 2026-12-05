---
published: true
layout: post
title: 'Find And Nurture B2B Leads With Salesforce Pardot'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-and-nurture-b2b-leads-with-salesforce-pardot.png
date: 2026-12-05 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Salesforce Marketing Cloud Account Engagement (Pardot)
  - Demand Generation Management
  - Marketing Automation
  - B2B Marketing
---

If you sell to other businesses, most of your revenue starts as a name on a form: someone downloads a guide, signs up for a webinar, or asks for a demo. The hard part is what happens next, keeping track of those people, following up with the right email at the right time, and telling sales which ones are actually ready to talk. Salesforce Marketing Cloud Account Engagement, the product most people still call Pardot, handles that work, and it does it through an API, which means your own software, or an AI assistant working for you, can add, look up and update those leads directly. I keep a profile of what Pardot offers on [APIs.io](https://apis.io/providers/pardot/), and this is the version for the business reader.

## What Pardot does

Pardot is a B2B marketing automation platform, which is software that runs your marketing follow-up for you instead of someone doing it by hand. It is tightly integrated with Salesforce CRM (the customer relationship management system many sales teams live in), and it covers lead generation, lead nurturing, email marketing, and reporting on the return you get from marketing. Inside it you will find campaigns, forms, landing pages, dynamic content, lead scoring and grading (a way of ranking how interested and how good a fit a lead is), and Engagement Studio for multi-step nurture programs, the sequences of emails and actions that warm a lead up over weeks. You can find it at [salesforce.com](https://www.salesforce.com/marketing/b2b-automation/).

## What you can get done

### [Demand Generation Management](https://apis.io/capabilities/demand-generation-management/)

Demand generation is the business of creating interest in what you sell and turning that interest into qualified leads for your sales team. In Pardot, those leads are called prospects. With the API, the systems you already use, a website form, an event signup tool, a spreadsheet of trade show contacts, can put prospects straight into Pardot and keep them current, so nobody has to export and import files every week. You can also pull your campaigns back out to see what is running.

- `GET /objects/prospects` searches your prospects, and lets you choose which fields come back.
- `POST /objects/prospects` creates a new prospect, including details like company and job title.
- `GET /objects/prospects/{id}` looks up the full details of one prospect.
- `PATCH /objects/prospects/{id}` updates an existing prospect, such as a changed company or job title.
- `DELETE /objects/prospects/{id}` removes a prospect.
- `GET /objects/campaigns` lists your campaigns.

These operations live in the [Objects API](https://apis.io/apis/pardot/pardot-objects-api/). The main [Account Engagement API v5](https://apis.io/apis/pardot/account-engagement-api-v5/) covers prospects, accounts, campaigns, emails, forms, lists and engagement programs, and the older [v3/v4 API](https://apis.io/apis/pardot/account-engagement-api-v4/) is still supported for objects that have not moved to version 5 yet.

## Ask for it in plain language

Pardot is one of the providers where we have published a conversational phrasing overlay. An overlay maps plain-language questions to the API operations that answer them, so an AI assistant knows which call to make when you ask it something. These are the kinds of questions the overlay connects to the operations above:

- How do I add a new prospect?
- How do I find prospects matching a field value?
- How do I look up one prospect's details?
- How do I change a prospect's company or job title?
- How do I find campaigns?

You can see how this works in the [Objects API phrasing overlay](https://apis.io/overlays/pardot/pardot-objects-api-phrasing-overlay/).

## Getting started

Pardot is sales-assisted, with published list pricing. Salesforce lists its Growth+ plan at $1,250 USD/Org/Month (Billed annually), and you can see the rest in the [pricing section of the Pardot profile](https://apis.io/providers/pardot/#pricing). It is a hosted service, so your software calls Salesforce's endpoint. Version 5 of the API signs in with Salesforce OAuth 2.0 and needs your Business Unit ID with each request, which the [authentication guide](https://developer.salesforce.com/docs/marketing/pardot/guide/authentication.html) walks through.

The [version 5 overview](https://developer.salesforce.com/docs/marketing/pardot/guide/version5overview.html) and the [Account Engagement developer guide](https://developer.salesforce.com/docs/marketing/pardot/guide/overview.html) are the places to start building. On APIs.io, start from the [Pardot profile](https://apis.io/providers/pardot/), then the [Account Engagement API v5](https://apis.io/apis/pardot/account-engagement-api-v5/) and the [Objects API](https://apis.io/apis/pardot/pardot-objects-api/).

Pick the one form or signup source that still gets copied into Pardot by hand, and make that your first connection.
