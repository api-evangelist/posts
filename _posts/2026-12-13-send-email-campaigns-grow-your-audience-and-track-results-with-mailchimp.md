---
published: true
layout: post
title: 'Send Email Campaigns, Grow Your Audience And Track Results With Mailchimp'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-email-campaigns-grow-your-audience-and-track-results-with-mailchimp.png
date: 2026-12-13 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Mailchimp
  - Digital Marketing Management
  - Customer Data Management
  - Email
  - Email Marketing
  - Marketing Automation
---

Most small businesses end up with the same marketing to-do list: get new customers onto the mailing list when they sign up or buy something, tag them so the right people get the right messages, send the newsletter, send the receipts and password resets, and then find out what actually worked. Doing that by exporting spreadsheets and pasting lists gets old fast. Mailchimp is where a lot of businesses already do this work, and it offers APIs, which means your website, your online store or an AI assistant can add subscribers, send messages and pull reports for you instead of someone doing it by hand. Everything I have catalogued about Mailchimp is on [their APIs.io profile](https://apis.io/providers/mailchimp/).

## What Mailchimp does

[Mailchimp](https://www.mailchimp.com/), an Intuit company, is a marketing automation platform and email marketing service for managing mailing lists, creating campaigns and automating marketing workflows. It has two developer surfaces. The Marketing API covers audiences (your lists), members, tags, segments, campaigns, automations, customer journeys, reports and e-commerce data. Mailchimp Transactional, formerly Mandrill, is for one-to-one messages like receipts and password resets, by email or SMS. Mailchimp also delivers audience events as signed webhooks, notifications your software receives when someone subscribes or unsubscribes.

## What you can get done

### Create and send campaigns

[Digital Marketing Management](https://apis.io/capabilities/digital-marketing-management/) is the campaign side: the newsletters and promotions you send to a whole audience or a segment of it. The outcome is campaigns that can be created from your own systems, on schedule, without someone rebuilding them in the editor each time.

- `GET /campaigns` lists every campaign in the account, filterable by send date.
- `POST /campaigns` creates a new campaign, including A/B test campaigns.
- `GET /campaigns/{campaign_id}` looks up the settings and status of one campaign.
- `PATCH /campaigns/{campaign_id}` changes the subject line, from name or tracking options.
- `DELETE /campaigns/{campaign_id}` removes an old draft you no longer need.

### Know who is on your list

[Customer Data Management](https://apis.io/capabilities/customer-data-management/) is about your audiences and the contacts in them. The outcome is a list that stays in sync with the rest of your business.

- `GET /audiences` lists the audiences in your account.
- `GET /audiences/{audience_id}` shows how one audience is configured.
- `GET /audiences/{audience_id}/contacts` lists the contacts in an audience, for example only those updated since last week.
- `POST /audiences/{audience_id}/contacts` adds a contact with an email and SMS channel.
- `GET /audiences/{audience_id}/contacts/{contact_id}` looks up one contact's fields and tags.

### Send the one-to-one messages

The [Email](https://apis.io/capabilities/email/) capability is Mailchimp Transactional: messages triggered by something a single customer did.

- `POST /messages/send` sends a single transactional email, like a password reset, now or later.
- `POST /messages/send-template` sends using a saved template, filling in its editable regions.
- `POST /messages/send-mc-template` sends using a template designed in the Mailchimp editor.
- `POST /messages/send-sms` sends a one-off transactional text message.
- `POST /messages/search` finds a message you sent to an address within a date range.

### See what worked

[Marketing Operations Management](https://apis.io/capabilities/marketing-operations-management/) covers reporting. `GET /reports` lists performance reports for your sent campaigns, `GET /reports/{campaign_id}` gives the open and click rates for one, `GET /reports/{campaign_id}/abuse-reports` shows whether anyone marked it as spam, and `GET /reports/{campaign_id}/advice` returns Mailchimp's suggestions based on how it performed. Mailchimp also lets you manage segments under [Customer Segmentation Management](https://apis.io/capabilities/customer-segmentation-management/), with `POST /3.0/segments` to add one and `GET /3.0/segments` to list them.

## Workflows that put it together

A workflow is a recipe of several calls in order, written down in the Arazzo format so software can follow it step by step. A few of Mailchimp's:

- [Create Audience and Add First Member](https://apis.io/arazzos/mailchimp/mailchimp-create-audience-add-member-workflow/): create a new list and subscribe its first member.
- [Add Member and Tag](https://apis.io/arazzos/mailchimp/mailchimp-add-member-tag-workflow/): subscribe someone and tag them immediately.
- [Add Member and Attach a Note](https://apis.io/arazzos/mailchimp/mailchimp-add-member-note-workflow/): subscribe someone and attach an internal note.
- [Create Campaign, Set Content, and Send Test](https://apis.io/arazzos/mailchimp/mailchimp-create-campaign-content-test-workflow/): build a campaign and send a test to reviewers.
- [Pre-Send Checklist then Send Campaign](https://apis.io/arazzos/mailchimp/mailchimp-checklist-then-send-campaign-workflow/): run the send checklist and only send if the campaign is ready.

## Ask for it in plain language

We have written conversational overlays for Mailchimp that map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- What were the open and click rates for a specific campaign I sent?
- Did anyone mark my campaign as spam?
- How do I change the subject line or from name on a campaign I already created?
- How do I send a single transactional email like a password reset?
- What audiences do I have in my Mailchimp account?

You can see one in full on [the Activity Feed API phrasing overlay](https://apis.io/overlays/mailchimp/mailchimp-activity-feed-api-phrasing-overlay/).

## Getting started

Mailchimp is freemium with self-serve signup; the plans are laid out in [the Pricing section of their APIs.io profile](https://apis.io/providers/mailchimp/#pricing). The Marketing API takes an API key or [OAuth 2](https://mailchimp.com/developer/marketing/guides/access-user-data-oauth-2/), and Transactional uses its own key, covered in [the Transactional authentication guide](https://mailchimp.com/developer/transactional/docs/authentication-delivery/). Start with [the Marketing API fundamentals](https://mailchimp.com/developer/marketing/docs/fundamentals/) and [the Transactional fundamentals](https://mailchimp.com/developer/transactional/docs/fundamentals/). On APIs.io, browse [the Campaigns API](https://apis.io/apis/mailchimp/mailchimp-campaigns-api/), [the Automations API](https://apis.io/apis/mailchimp/mailchimp-automations-api/) and [the Ecommerce API](https://apis.io/apis/mailchimp/mailchimp-ecommerce-api/), or start from [the Mailchimp profile](https://apis.io/providers/mailchimp/).

The easiest first win is the add-member-and-tag workflow on your signup form, so every new customer lands on the right list with the right label.
