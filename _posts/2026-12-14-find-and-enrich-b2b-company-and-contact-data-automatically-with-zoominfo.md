---
published: true
layout: post
title: 'Find And Enrich B2B Company And Contact Data Automatically With ZoomInfo'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-and-enrich-b2b-company-and-contact-data-automatically-with-zoominfo.png
date: 2026-12-14 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - ZoomInfo
  - Company & Contact Data
  - Customer Segmentation Management
  - Account Management
  - Sales Intelligence
  - Lead Generation
---

If you sell to other businesses, you know the grind. You have a list of company names or a pile of email addresses, and before anyone can pick up the phone you need the rest of the picture: how big the company is, what industry it is in, who the right person is, and how to reach them. Most teams fill that in by hand, one browser tab at a time. ZoomInfo can do that work through an API, which is a way for software, or an AI assistant working on your behalf, to ask ZoomInfo for the data directly and drop it into your CRM, spreadsheet or outreach tool. You can see everything I have catalogued for them on their [APIs.io profile](https://apis.io/providers/zoominfo/).

## What ZoomInfo does

[ZoomInfo](https://www.zoominfo.com/) is a B2B go-to-market intelligence platform. In plain terms, it sells a database of companies and the people who work at them, along with buyer-intent signals (hints that a company is researching something you sell), "scoops" and news feeds, to sales, marketing, operations and recruiting teams. Their API estate is in the middle of a move: the older Enterprise API is documented as deprecating, and the newer GTM API is where the current work is happening. They also run a hosted Model Context Protocol server, which is the plumbing AI assistants use to call tools like this.

## What you can get done

### [Company & Contact Data](https://apis.io/capabilities/company-contact-data/)

This is the heart of it. Give ZoomInfo a domain, a company name or an email address, and it fills in what you are missing: firmographics (the company equivalent of demographics, things like industry, size and location), job titles, phone numbers and more. I count 54 operations behind this capability, so here are the ones most people will start with:

- `POST /enrich/company` — fill in firmographic data for one or more companies.
- `POST /enrich/contact` — fill in profile details, like title and direct phone, for one or more people.
- `GET /lookup/inputfields/company/enrich` — see which identifiers, like domain or name, you can use to match a company.
- `GET /lookup/outputfields/contact/enrich` — see every contact field enrichment can return.
- `GET /lookup/inputfields/contact/enrich` — see which details, like email or full name, you can use to match a person.

### [Customer Segmentation Management](https://apis.io/capabilities/customer-segmentation-management/)

An ideal customer profile, or ICP, is your written-down description of the kind of company that buys from you. ZoomInfo lets you keep those profiles in its system so the rest of its tools can find more companies like them.

- `GET /copilot/v1/ideal-company-profile` — list the ideal customer profiles you have defined.
- `POST /copilot/v1/ideal-company-profile` — create or update a profile by industry, size and other traits.
- `GET /copilot/v1/ideal-company-profile/{segmentId}` — read back the details of one profile.
- `POST /copilot/v1/ideal-company-profile/{segmentId}/actions/archive` — retire a profile but keep it for reference.

### [Account Management](https://apis.io/capabilities/account-management/)

Before a call, you want the short version of who you are talking to. These two calls hand you a summary of an account and let you ask follow-up questions about it.

- `GET /copilot/v1/companies/{companyId}/account-summary` — get a summary of a company you are selling to.
- `POST /copilot/v1/companies/{companyId}/account-summary/actions/ask` — ask a follow-up question about that summary.

### [Market Intelligence Management](https://apis.io/capabilities/market-intelligence-management/)

Timing matters in sales. A new round of funding or a change in leadership is often the moment a company starts buying.

- `POST /copilot/v1/companies/insights` — get sales signals, like funding events or leadership changes, for your target accounts.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a way for ZoomInfo to tap your system on the shoulder when something changes, instead of you checking over and over.

- `POST /webhooks` — set up a webhook to be notified when records you follow change.
- `GET /webhooks` — list the webhooks you have set up.
- `POST /webhooks/validate` — check that your receiving address works before you turn a webhook on.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order that together finish a real job. ZoomInfo's are written in Arazzo, an open format for describing those recipes, so software can follow them step by step.

- [ZoomInfo Search and Enrich a Company](https://apis.io/arazzos/zoominfo/zoominfo-company-search-enrich-workflow/) — find a company by metro, industry or technology, then enrich the top match.
- [ZoomInfo Search and Enrich a Contact](https://apis.io/arazzos/zoominfo/zoominfo-contact-search-enrich-workflow/) — search for people, then fill in phone and email for the best match.
- [ZoomInfo Resolve a Company from a URL](https://apis.io/arazzos/zoominfo/zoominfo-company-master-data-enrich-workflow/) — turn a website address into ZoomInfo's master company record.
- [ZoomInfo Find Intent Signals and Enrich the Account](https://apis.io/arazzos/zoominfo/zoominfo-intent-search-enrich-company-workflow/) — find companies showing interest in a topic, then enrich the top one.
- [ZoomInfo Find Scoops and Enrich the Company](https://apis.io/arazzos/zoominfo/zoominfo-scoop-search-enrich-company-workflow/) — search recent scoops for a company and date window, then enrich the company behind the top one.

## Ask for it in plain language

You do not have to know any of the paths above. We have written a conversational overlay for ZoomInfo that maps everyday questions to the right operation, so an AI assistant knows which call answers which question. These are the kinds of things you can ask:

- "How do I fill in missing firmographics for a company I only have a domain for?"
- "How do I get a contact's direct phone and job title from just their email?"
- "Which of my target accounts had funding events or leadership changes recently?"
- "What does the account summary say about a company I'm selling to?"
- "How do I define a new ideal customer profile by industry and size?"

You can see one of these in full in the [ZoomInfo Account Summary API phrasing overlay](https://apis.io/overlays/zoominfo/zoominfo-account-summary-api-phrasing-overlay/).

## Getting started

ZoomInfo access is paid, and it is a hosted service, so you call their endpoint rather than running anything yourself. You can see what I have gathered on cost in the [Pricing section of their profile](https://apis.io/providers/zoominfo/#pricing). Their own documentation lives on the [Enterprise API page](https://www.zoominfo.com/solutions/data-as-a-service/enterprise-api) and at [docs.zoominfo.com](https://docs.zoominfo.com). On APIs.io you can start with the [ZoomInfo profile](https://apis.io/providers/zoominfo/), then the [Company Enrich API](https://apis.io/apis/zoominfo/zoominfo-company-enrich-api/), the [Contact Enrich API](https://apis.io/apis/zoominfo/zoominfo-contact-enrich-api/) and the [Company Search API](https://apis.io/apis/zoominfo/zoominfo-company-search-api/).

If your team spends hours filling in company and contact details by hand, start with company enrichment on a short list of domains and see how much of that work goes away.
