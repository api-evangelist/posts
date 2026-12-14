---
published: true
layout: post
title: 'Pull Sales Reports And Dashboards Automatically With Salesforce Sales Cloud'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-sales-reports-and-dashboards-automatically-with-salesforce-sales-cloud.png
date: 2026-12-14 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Salesforce Sales Cloud
  - Analytics & BI Management
  - Software Quality Engineering
  - CRM
  - Sales
---

If your sales team lives in Salesforce, you have probably spent a Monday morning exporting a pipeline report to a spreadsheet, pasting numbers into a slide, and doing it all again next week. Software can take that job over. [Salesforce Sales Cloud](https://apis.io/providers/salesforce-sales-cloud/) exposes its reports, dashboards and records through an API, which is a way for software, including an AI assistant, to ask Salesforce for things and get answers back without anyone clicking through the screens.

## What Salesforce Sales Cloud does

Salesforce Sales Cloud is an enterprise CRM, a customer relationship management system, providing sales automation, customer management and business intelligence capabilities through REST and SOAP APIs. On APIs.io I track a range of its APIs, from the [Salesforce SOAP API](https://apis.io/apis/salesforce-sales-cloud/salesforce-soap-api/) for full record operations to the [Streaming API](https://apis.io/apis/salesforce-sales-cloud/streaming-api/) that pushes near real-time updates when data changes, so your systems do not have to keep checking.

## What you can get done

### [Analytics & BI Management](https://apis.io/capabilities/analytics-bi-management/)

This is the reporting work most sales leaders care about: finding the reports you rely on, running them on demand, adjusting their filters, and reading dashboard results without logging in. Instead of an export-and-paste routine, a script or assistant can run the pipeline report each morning and drop the rows wherever your team actually looks.

- `GET /reports` lists the reports you have used recently.
- `GET /reports/{reportId}/describe` explains how a report is built, its groupings and summary fields.
- `POST /reports/{reportId}?includeDetails=true` runs a report and returns the actual rows, with filters applied at run time if you want.
- `PATCH /reports/{reportId}` updates a saved report's filters and groupings.
- `GET /dashboards/{dashboardId}` returns a dashboard's settings along with its cached results.

### [Software Quality Engineering](https://apis.io/capabilities/software-quality-engineering/)

Many companies customise Salesforce with Apex, its own programming language. Before those customisations go live, tests have to pass. These operations let your release process run those tests automatically rather than someone remembering to.

- `POST /runTestsSynchronous` runs a small set of Apex tests and returns results right away.
- `POST /runTestsAsynchronous` kicks off a longer test run you can check on later.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish one business task. These are written in Arazzo, an open format for describing those recipes.

- [Account 360 Enrichment](https://apis.io/arazzos/salesforce-sales-cloud/salesforce-sales-cloud-account-360-enrichment-workflow/) finds an account by name, then pulls its contacts and open opportunities.
- [Create And Convert Lead](https://apis.io/arazzos/salesforce-sales-cloud/salesforce-sales-cloud-create-and-convert-lead-workflow/) captures a lead and turns it into an account, contact and opportunity.
- [Close Opportunity Won](https://apis.io/arazzos/salesforce-sales-cloud/salesforce-sales-cloud-close-opportunity-won-workflow/) marks a deal Closed Won, reads it back and logs a follow-up task.
- [Delete Stale Lead](https://apis.io/arazzos/salesforce-sales-cloud/salesforce-sales-cloud-delete-stale-lead-workflow/) finds an unconverted lead by email and removes it.
- [Bulk Import Accounts](https://apis.io/arazzos/salesforce-sales-cloud/salesforce-sales-cloud-bulk-import-accounts-workflow/) creates a batch of accounts in one call and verifies the count.

## Ask for it in plain language

We publish conversational phrasing overlays for these APIs, which map everyday questions to the operation that answers them, so an assistant knows which call to make. These are the kinds of questions you can ask:

- "Which reports have I used most recently?"
- "How do I get the actual rows of a report right now?"
- "Can I change the filters on a saved report?"
- "What filters are set on a dashboard?"
- "Can I run a few Apex tests and get the results right away?"

You can see one of these in the [Change Events API phrasing overlay](https://apis.io/overlays/salesforce-sales-cloud/salesforce-sales-cloud-change-events-api-phrasing-overlay/).

## Getting started

Access is enterprise with self-serve signup, and it is a hosted service, so you call Salesforce's endpoints. Start with the [API quick start](https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_quickstart_intro.htm) and the [authentication guide](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_understanding_authentication.htm). For cost, see the [pricing section on APIs.io](https://apis.io/providers/salesforce-sales-cloud/#pricing). The [APIs.io profile](https://apis.io/providers/salesforce-sales-cloud/) lists everything, including the [Dashboards API](https://apis.io/apis/salesforce-sales-cloud/salesforce-sales-cloud-dashboards-api/), the [Metadata API](https://apis.io/apis/salesforce-sales-cloud/metadata-api/) and the [Pub/Sub API](https://apis.io/apis/salesforce-sales-cloud/salesforce-pubsub-api/).

Pick the one report your team rebuilds by hand every week, and make that the first thing you automate.
