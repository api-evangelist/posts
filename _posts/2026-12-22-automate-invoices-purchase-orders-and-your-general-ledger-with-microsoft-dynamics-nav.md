---
published: true
layout: post
title: 'Automate Invoices, Purchase Orders And Your General Ledger With Microsoft Dynamics NAV'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-invoices-purchase-orders-and-your-general-ledger-with-microsoft-dynamics-nav.png
date: 2026-12-22 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Microsoft Dynamics NAV
  - General Ledger Management
  - Purchase Order Management
  - Accounts Receivable Management
  - ERP
  - Finance
---

If you run the books for a small or mid-sized business, a lot of your week goes to the same chores: adding a new customer, raising a purchase order for a supplier, sending a sales invoice, and checking what landed in the ledger. When those records live in Microsoft's business software, you do not have to type every one of them by hand. [Microsoft Dynamics NAV](https://apis.io/providers/navision/), and its successor Business Central, offers an API, a way for your own software, or an AI assistant working for you, to create and read those records directly.

## What Microsoft Dynamics NAV does

Dynamics NAV, formerly known as Navision, is an enterprise resource planning (ERP) system for small and medium-sized businesses. ERP is the software that holds a company's finances, sales, purchasing and inventory in one place. NAV has evolved into Dynamics 365 Business Central, which provides REST, OData and SOAP web services for getting business data in and out. REST is the modern style most new integrations use; SOAP is the older style many existing NAV integrations still rely on. See the [Microsoft website](https://www.microsoft.com/).

## What you can get done

### [General Ledger Management](https://apis.io/capabilities/general-ledger-management/)

The general ledger is the master record of every financial transaction. Through the API you can read your chart of accounts, see what has been posted, and set up journals, the batches where entries are prepared before posting.

- `GET /companies({company_id})/accounts` lists the general ledger accounts in a company.
- `GET /companies({company_id})/accounts({account_id})` looks up one account.
- `GET /companies({company_id})/generalLedgerEntries` lists the entries posted to the ledger.
- `GET /companies({company_id})/journals` lists the journals in a company.
- `POST /companies({company_id})/journals` creates a new journal.

### [Purchase Order Management](https://apis.io/capabilities/purchase-order-management/)

A purchase order is your formal request to buy from a supplier. Raising, changing and cleaning them up can happen from whatever tool your team already uses to decide what to buy.

- `GET /companies({company_id})/purchaseOrders` lists the purchase orders raised in a company.
- `POST /companies({company_id})/purchaseOrders` raises a purchase order for a vendor.
- `GET /companies({company_id})/purchaseOrders({purchaseOrder_id})` gets the details of one order.
- `PATCH /companies({company_id})/purchaseOrders({purchaseOrder_id})` updates an existing order.
- `DELETE /companies({company_id})/purchaseOrders({purchaseOrder_id})` deletes an order you no longer need.

### [Customer Data Management](https://apis.io/capabilities/customer-data-management/)

Keep customer records in step with your CRM, your web shop or your signup form, instead of copying details across.

- `GET /companies({company_id})/customers` lists the customers in a company.
- `POST /companies({company_id})/customers` creates a customer.
- `PATCH /companies({company_id})/customers({customer_id})` changes a customer's details, such as email or blocked status.
- `DELETE /companies({company_id})/customers({customer_id})` removes a customer.

### [Accounts Receivable Management](https://apis.io/capabilities/accounts-receivable-management/) and [Accounts Payable Management](https://apis.io/capabilities/accounts-payable-management/)

Receivables are what customers owe you; payables are what you owe suppliers. Both sides of that money are reachable.

- `GET /companies({company_id})/salesInvoices` lists the sales invoices you have issued.
- `POST /companies({company_id})/salesInvoices` creates a sales invoice for a customer.
- `GET /companies({company_id})/customerPaymentJournals` lists the journals for customer payments.
- `POST /companies({company_id})/purchaseInvoices` records a purchase invoice from a vendor.
- `GET /companies({company_id})/vendorPaymentJournals` lists vendor payment journals.

### [IT Application Management](https://apis.io/capabilities/it-application-management/)

For whoever looks after the system itself, the same API manages the extensions and apps installed in your environment.

- `GET /companies({company_id})/extensions` lists the extensions published to your tenant.
- `POST /companies({company_id})/extensions({extension_id})/Microsoft.NAV.install` installs a published extension.
- `GET /applications/{applicationFamily}/environments/{environmentName}/apps` lists the apps installed in an environment.
- `POST /applications/{applicationFamily}/environments/{environmentName}/apps/{appId}/update` updates an app to a newer version.

## Workflows that put it together

A workflow is a recipe of several API calls in order, written down so software can follow it step by step. These are the ones described for Business Central:

- [Onboard a Customer](https://apis.io/arazzos/navision/navision-onboard-customer-workflow/): find the working company, create a customer, and confirm it saved.
- [Onboard a Vendor](https://apis.io/arazzos/navision/navision-onboard-vendor-workflow/): the same for a new supplier.
- [Create a Sales Invoice for a Customer](https://apis.io/arazzos/navision/navision-create-sales-invoice-for-customer-workflow/): look up the customer by number, draft the invoice, and verify it.
- [Create a Sales Order for a Customer](https://apis.io/arazzos/navision/navision-create-sales-order-for-customer-workflow/): open a sales order and read back its lines.
- [Create a Purchase Order for a Vendor](https://apis.io/arazzos/navision/navision-create-purchase-order-for-vendor-workflow/): look up the vendor, open an order, and read its lines.
- [Create a Purchase Invoice for a Vendor](https://apis.io/arazzos/navision/navision-create-purchase-invoice-for-vendor-workflow/): draft a purchase invoice and confirm it landed.
- [Create a Journal and Read Its Lines](https://apis.io/arazzos/navision/navision-create-journal-and-read-lines-workflow/): set up a general journal and read back its lines.
- [Upsert an Item](https://apis.io/arazzos/navision/navision-upsert-item-workflow/): update an inventory item if it exists, otherwise create it.

## Ask for it in plain language

We map plain-language questions onto these operations in a conversational overlay, so an assistant knows which call answers which question. These are the kinds of things you can ask:

- "What general ledger accounts exist in my company?"
- "How do I raise a purchase order for a vendor?"
- "How do I create a sales invoice for a customer?"
- "Which customers are set up in a particular company?"
- "How do I change a customer's email or blocked status?"
- "Which apps are installed in my sandbox environment?"

You can see how one of these is wired up in the [Accounts API phrasing overlay](https://apis.io/overlays/navision/navision-accounts-api-phrasing-overlay/).

## Getting started

Business Central is a paid product with a free trial and self-serve signup. Plans start with Dynamics 365 Business Central Essentials at $80.00 user/month, paid yearly; the [pricing section of the APIs.io profile](https://apis.io/providers/navision/#pricing) has the detail. Microsoft documents the [Business Central API overview](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/api-overview), the older [NAV web services](https://learn.microsoft.com/en-us/dynamics-nav/microsoft-dynamics-nav-web-services-overview), and how to [authenticate with OAuth](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/authenticate-web-services-using-oauth). On APIs.io, start with the [provider profile](https://apis.io/providers/navision/), then the [Business Central REST API](https://apis.io/apis/navision/business-central-rest-api-web-services/), the [Customers API](https://apis.io/apis/navision/navision-customers-api/) and the [Accounts API](https://apis.io/apis/navision/navision-accounts-api/).

If invoices and purchase orders are eating your week, pick the one chore you repeat most and hand it to the matching workflow first.
