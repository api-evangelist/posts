---
published: true
layout: post
title: 'Access Chime Bank Statements And Transactions Through The Chime Partner API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/access-chime-bank-statements-and-transactions-through-the-chime-partner-api.png
date: 2026-12-19 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Chime
  - Deposits & Savings Management
  - Banking
  - Fintech
---

If you build software for people managing money, such as a budgeting app, a lending tool, or a bookkeeping service, sooner or later a customer will ask you to pull in their bank statements so they do not have to download and upload PDFs. If that customer banks with Chime, there is an API for it, a way for your software, or an AI assistant, to fetch account information with the customer's permission. I keep a profile of Chime on [APIs.io](https://apis.io/providers/chime/).

## What Chime does

Chime is a neobank, a bank that operates online and through an app rather than through branches. It offers fee-free checking and savings accounts, early paycheck access, credit building, and peer-to-peer payments for consumers. The Chime Partner API lets developers access user account information, transaction details, account balances, statements and payment initiation, using OAuth 2.0, the standard way for a customer to grant an app access to their account without handing over their password. You can learn more on the [Chime website](https://www.chime.com/).

## What you can get done

I map what a provider offers into business capabilities, the outcomes you are after, and then to the operations, the individual API calls, that deliver them.

### [Deposits & Savings Management](https://apis.io/capabilities/deposits-savings-management/)

For a business serving Chime customers, statements are proof: proof of income for a loan application, proof of address, a monthly record for bookkeeping or taxes. Pulling them directly, once the customer has approved it, saves everyone the download-and-upload dance and means you are working from the bank's own record.

- `GET /users/{id}/accounts/{account_id}/statement` gets the statement for a customer's account.

The profile also lists separate APIs for [transactions](https://apis.io/apis/chime/chime-transactions-api/), [user account information](https://apis.io/apis/chime/chime-users-api/) and [OAuth authorization](https://apis.io/apis/chime/chime-oauth-api/), which is the step where the customer says yes.

## Getting started

Chime's API is a partner API, a hosted service you call directly once you have access. I keep what I know about cost in the [pricing section of the profile](https://apis.io/providers/chime/#pricing). The [Chime API documentation](https://developer.chime.com/docs/chime-apis) is the place to start. On APIs.io, see the [Chime profile](https://apis.io/providers/chime/), the [Statements API](https://apis.io/apis/chime/chime-statements-api/) and the [Transactions API](https://apis.io/apis/chime/chime-transactions-api/). If your customers keep emailing you their Chime statements, read the documentation and see whether partner access fits your business.
