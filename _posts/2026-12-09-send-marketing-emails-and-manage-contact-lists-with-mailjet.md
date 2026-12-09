---
published: true
layout: post
title: 'Send Marketing Emails And Manage Contact Lists With Mailjet'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-marketing-emails-and-manage-contact-lists-with-mailjet.png
date: 2026-12-09 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Mailjet
  - Customer Data Management
  - Digital Marketing Management
  - Email
  - Marketing Email
---

Most businesses need to send two kinds of email. There are the messages your customers expect, like receipts, password resets and shipping notices, and there are the messages you want them to read, like newsletters and promotions. Both depend on keeping a clean list of who you are writing to. Mailjet handles all of it, and it does so through an API, which means your store, your signup form, your CRM or an AI assistant can add a subscriber and send a campaign without anyone exporting a spreadsheet. Everything I have catalogued about them is on [their APIs.io profile](https://apis.io/providers/mailjet/).

## What Mailjet does

[Mailjet](https://www.mailjet.com/) is an email service provider. It sends transactional email, the automatic one-to-one messages triggered by something a customer did, and marketing email, the campaigns you send to a list. Alongside the REST API it offers SMTP relay, the standard way older software sends mail, and real-time tracking of what happens to each message. Mailjet supports PHP, Python, Ruby, Java, Node.js, C# and Go, so whoever builds your software is likely already covered.

## What you can get done

### [Customer Data Management](https://apis.io/capabilities/customer-data-management/)

The quality of your email program comes down to your contacts. These operations let new signups flow straight into Mailjet from wherever they happen, and keep lists organized by customer type, product interest or region.

- `POST /contact` adds a new contact.
- `GET /contact/{id}` looks up a contact.
- `PUT /contact/{id}` updates a contact's details.
- `POST /contactslist` creates a contact list.
- `GET /contactslist` shows all your lists.
- `DELETE /contactslist/{id}` removes a list you no longer need.

### [Digital Marketing Management](https://apis.io/capabilities/digital-marketing-management/)

Once the list is right, the campaign is the payoff. A campaign draft is the email you are preparing to send; these operations let your own tools build one and send it when it is ready.

- `POST /campaigndraft` creates a campaign draft.
- `GET /campaigndraft` lists your drafts.
- `POST /campaigndraft/{id}/send` sends a draft to its list.
- `GET /campaign` lists the campaigns you have sent.

Around those capabilities, the catalog also lists a [Send API](https://apis.io/apis/mailjet/mailjet-send-api/) for transactional messages, a [Templates API](https://apis.io/apis/mailjet/mailjet-templates-api/) for reusable designs, an [Event API](https://apis.io/apis/mailjet/mailjet-event-api/) for real-time data on opens, clicks and bounces, and a [Statistics API](https://apis.io/apis/mailjet/mailjet-statistics-api/) for aggregated sending numbers.

## Getting started

Mailjet is freemium with self-serve signup and runs as a hosted service, so you call their endpoint and they handle delivery. Among the plans I have on file is one called Free at $0/month; the full picture is in the [pricing section of their APIs.io profile](https://apis.io/providers/mailjet/#pricing). Their [developer guides](https://dev.mailjet.com/email/guides/) cover sending and list management, and the [authentication section](https://dev.mailjet.com/email/guides/#authentication) explains the API keys your software will need.

On APIs.io, start with the [Mailjet profile](https://apis.io/providers/mailjet/) and go to the [Contacts API](https://apis.io/apis/mailjet/mailjet-contacts-api/), the [Contact Lists API](https://apis.io/apis/mailjet/mailjet-contact-lists-api/), the [Campaigns API](https://apis.io/apis/mailjet/mailjet-campaigns-api/) and the [Senders API](https://apis.io/apis/mailjet/mailjet-senders-api/), which manages the verified addresses you send from.

The simplest place to begin is connecting your signup form to `POST /contact`, so every new subscriber lands on the right list the moment they say yes.
