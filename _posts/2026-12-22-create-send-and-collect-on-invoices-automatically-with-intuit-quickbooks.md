---
published: true
layout: post
title: 'Create, Send And Collect On Invoices Automatically With Intuit QuickBooks'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/create-send-and-collect-on-invoices-automatically-with-intuit-quickbooks.png
date: 2026-12-22 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Intuit
  - Accounts Receivable Management
  - Invoicing
  - Payments
  - Accounting
  - Small Business
---

If you run a small business, the job that never goes away is getting paid. You do the work, you write up an invoice, you email it, you wait, and when the money arrives you mark it paid in your books. Doing that by hand for every customer eats hours each week, and it is easy to lose track of who still owes you. [Intuit](https://apis.io/providers/intuit/), the company behind QuickBooks, lets you do all of this through an API, a way for your own software, your online store, or an AI assistant to create invoices, send them and record payments in QuickBooks for you.

## What Intuit does

Intuit describes itself as the global financial technology platform behind TurboTax, Credit Karma, QuickBooks and Mailchimp. Through the Intuit Developer portal it publishes APIs for QuickBooks Online accounting (customers, invoices, items, payments, sales tax, custom fields and projects), QuickBooks Payments, Payroll and Time, and QuickBooks Desktop. Access is secured with OAuth 2.0, the standard that lets a business owner approve an app to work with their QuickBooks company without handing over a password. There are sandbox companies for testing, SDKs, webhooks and an App Partner Program for third-party apps. See the [Intuit website](https://www.intuit.com/).

## What you can get done

### [Accounts Receivable Management](https://apis.io/capabilities/accounts-receivable-management/)

Accounts receivable is the money customers owe you. This is the heart of what most businesses want from QuickBooks: raise an invoice, get it in front of the customer, fix it when something changes, and record the payment against it when it lands, so your books always show who has paid and who has not.

- `POST /invoice` creates an invoice for a customer, with line items, a due date and a currency.
- `GET /invoice/{invoiceId}` reads an invoice back, with its line items and totals.
- `POST /invoice/{invoiceId}` updates an existing invoice, for example a new due date or changed line items.
- `POST /invoice/{invoiceId}/send` emails the invoice to the customer, or to a different address you choose.
- `POST /invoice/{invoiceId}/void` voids an invoice instead of deleting it, so the record stays in your books.
- `GET /invoice/{invoiceId}/pdf` downloads the invoice as a PDF.
- `POST /payment` records a payment received from a customer against one or more of their open invoices.
- `GET /query` runs a SQL-like search across QuickBooks records, such as every invoice over a certain amount.

Beyond invoicing, the [QuickBooks Payments API](https://apis.io/apis/intuit/quickbooks-payments/) covers taking card and bank (ACH) payments, and the [QuickBooks Payroll and Time API](https://apis.io/apis/intuit/quickbooks-payroll-time/) covers time entries and payroll data.

## Workflows that put it together

A workflow is a recipe of several calls in order that completes a whole task. These are the ones on APIs.io for Intuit:

- [Create and Send Invoice](https://apis.io/arazzos/intuit/intuit-create-and-send-invoice-workflow/) creates an invoice and emails it to the customer in one flow.
- [Customer Invoice Payment Cycle](https://apis.io/arazzos/intuit/intuit-customer-invoice-payment-workflow/) onboards a customer, invoices them and records their payment end to end.
- [Find or Create Customer](https://apis.io/arazzos/intuit/intuit-find-or-create-customer-workflow/) looks up a customer by display name and creates it only if it is missing, so you avoid duplicates.
- [Invoice and Collect Payment](https://apis.io/arazzos/intuit/intuit-invoice-and-collect-payment-workflow/) raises an invoice and records a payment applied against it.
- [Catalog and Bill Customer](https://apis.io/arazzos/intuit/intuit-catalog-and-bill-customer-workflow/) creates a product or service, creates a customer, then invoices them for it.
- [Create and Void Invoice](https://apis.io/arazzos/intuit/intuit-create-and-void-invoice-workflow/) creates an invoice and voids it cleanly.

## Ask for it in plain language

Our conversational overlays map everyday questions to the right operation, so an assistant knows which call answers which question. These are the kinds of questions the [invoices phrasing overlay](https://apis.io/overlays/intuit/intuit-invoices-api-phrasing-overlay/) and its siblings for [customers](https://apis.io/overlays/intuit/intuit-customers-api-phrasing-overlay/) and [items](https://apis.io/overlays/intuit/intuit-items-api-phrasing-overlay/) cover:

- How do I create an invoice for a customer with line items?
- How do I email an invoice to the customer?
- Can I cancel an invoice that was already sent?
- How do I find all invoices over a certain amount?
- How do I record a customer's payment against their outstanding invoices?
- Can I download an invoice as a PDF?

## Getting started

Access is freemium with self-serve signup, and Intuit runs it as a hosted service you call. Intuit's Builder tier is listed at no charge; the [Intuit pricing section on APIs.io](https://apis.io/providers/intuit/#pricing) has what we have gathered. Start at the [Intuit Developer homepage](https://developer.intuit.com/app/developer/homepage), read the [OAuth 2.0 guide](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0), and look at the [QuickBooks Payments docs](https://developer.intuit.com/app/developer/qbpayments/docs/learn/explore-the-quickbooks-payments-api) and [Payroll docs](https://developer.intuit.com/app/developer/payroll-time/docs/develop/develop-payroll). The [Intuit profile on APIs.io](https://apis.io/providers/intuit/) links the [Invoices API](https://apis.io/apis/intuit/intuit-invoices-api/), the [Payments API](https://apis.io/apis/intuit/intuit-payments-api/) and the [Customers API](https://apis.io/apis/intuit/intuit-customers-api/).

Pick the one invoice you send every month without fail, and make it the first thing your software creates and sends on its own.
