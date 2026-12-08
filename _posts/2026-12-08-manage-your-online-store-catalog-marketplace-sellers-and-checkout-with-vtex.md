---
published: true
layout: post
title: 'Manage Your Online Store Catalog, Marketplace Sellers And Checkout With VTEX'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-your-online-store-catalog-marketplace-sellers-and-checkout-with-vtex.png
date: 2026-12-08 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - VTEX
  - Item Master Data Management
  - Marketplace Seller Operations Management
  - Cart & Checkout
  - E-Commerce
  - Retail
---
If you run an online store, most of the work is not the storefront. It is keeping thousands of products and barcodes straight, bringing other sellers onto your marketplace, issuing gift cards, and making sure a shopper's cart turns into an order. [VTEX](https://apis.io/providers/vtex/) does all of that, and it exposes the work through APIs, which means your own software, an integration partner, or an AI assistant can do these jobs for you instead of someone clicking through an admin screen. An API is just a doorway one piece of software uses to ask another to do something.

## What VTEX does

[VTEX](https://www.vtex.com/) is an enterprise digital commerce platform, founded in Brazil, for building, running and scaling online stores. VTEX says it serves thousands of merchants across many countries. Its platform covers catalog management, checkout, payments, logistics, marketplace, promotions, search and customer identity, and it is built so other tools can plug in. APIs.io lists 44 VTEX APIs, organized into 30 business capabilities.

## What you can get done

### [Keep your product catalog and barcodes straight](https://apis.io/capabilities/item-master-data-management/)

Every product you sell has a record: its SKU (stock-keeping unit, the specific size or color you stock), its EAN barcode, and its specifications. VTEX puts 103 operations behind managing that master data, so a supplier feed or an inventory system can keep the catalog in sync without manual entry.

- `GET /api/catalog_system/pvt/sku/stockkeepingunitbyean/{ean}` finds a product by scanning or typing its barcode.
- `POST /api/catalog/pvt/stockkeepingunit/{skuId}/ean/{ean}` attaches a barcode to a product.
- `GET /api/catalog/pvt/stockkeepingunit/{skuId}/specification` reads a product's specifications.
- `PUT /api/catalog/pvt/stockkeepingunit/{skuId}/specification` updates them.

### [Run a marketplace of outside sellers](https://apis.io/capabilities/marketplace-seller-operations-management/)

If you let other merchants sell through your store, or you sell through someone else's, the two sides have to agree on stock, orders, invoices and commissions. VTEX has 87 operations for this.

- `POST /pvt/orderForms/simulation` checks whether a seller can fulfill a cart and at what price.
- `POST /pvt/orders` places an order with the seller.
- `POST /pvt/orders/{marketplaceOrderId}/invoice` sends the invoice back to the marketplace.
- `POST /pvt/orders/{marketplaceOrderId}/invoice/{invoiceNumber}` sends tracking information.
- `PUT /seller-register/pvt/sellers/{sellerId}/commissions` sets commission rates for a seller.

### [Issue and track gift cards](https://apis.io/capabilities/gift-cards-gifting-cashback/)

Gift cards bring in cash up front and bring customers back. VTEX has 37 operations for creating, finding and spending them, including working with an outside gift card provider.

- `POST /giftcards` creates a gift card.
- `GET /giftcards/{giftCardId}` looks one up.
- `POST /giftcards/_search` lists gift cards.
- `POST /api/giftcardproviders/{giftCardProviderId}/giftcards` creates a card with a gift card provider.

### [Handle the cart and checkout](https://apis.io/capabilities/cart-checkout/)

The cart is where sales are won or lost. With 22 operations, VTEX lets a custom storefront, an app or a chat assistant build and price a cart.

- `POST /api/checkout/pub/orderForms/simulation` prices a cart, with shipping, before the shopper commits.
- `GET /api/checkout/pub/orderForm` gets the current cart or starts a new one.
- `POST /api/checkout/pub/orderForm/{orderFormId}/items/removeAll` empties the cart.
- `GET /checkout/changeToAnonymousUser/{orderFormId}` removes personal data from a cart.

### [Keep customer profiles](https://apis.io/capabilities/customer-data-management/)

Knowing who your customers are is the basis for service and repeat sales. VTEX has 23 operations for customer data.

- `POST /api/storage/profile-system/profiles` creates a customer profile.
- `GET /api/storage/profile-system/profiles/{profileId}` reads it.
- `PATCH /api/storage/profile-system/profiles/{profileId}` updates it.
- `DELETE /api/storage/profile-system/profiles/{profileId}` deletes it, which matters when a customer asks you to forget them.

## Getting started

VTEX is a paid platform; the [pricing section of its APIs.io profile](https://apis.io/providers/vtex/#pricing) is where cost is tracked. Its developer guides cover the [catalog API and seller portal](https://developers.vtex.com/docs/guides/catalog-api-seller-portal-overview), [how anti-fraud companies integrate](https://developers.vtex.com/docs/guides/how-the-integration-protocol-between-vtex-and-antifraud-companies-works), and [bulk importing buyer organizations](https://developers.vtex.com/docs/guides/bulk-import-buyer-organizations-spreadsheet). On APIs.io, start with the [VTEX profile](https://apis.io/providers/vtex/), then the [Category API](https://apis.io/apis/vtex/vtex-category-api/), the [Brand API](https://apis.io/apis/vtex/vtex-brand-api/) and the [Addresses API](https://apis.io/apis/vtex/vtex-addresses-api/).

If your store already runs on VTEX, pick the one job above that eats the most staff time and hand that list of operations to whoever builds your integrations.
