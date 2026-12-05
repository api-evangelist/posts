---
published: true
layout: post
title: 'Hold, Move And Screen Digital Assets And Stablecoins With Fireblocks'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/hold-move-and-screen-digital-assets-and-stablecoins-with-fireblocks.png
date: 2026-12-05 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Fireblocks
  - Crypto Wallets
  - Digital Asset Custody
  - Regulatory Compliance Management
  - Digital Assets
  - Stablecoins
---

If your business is starting to hold crypto or stablecoins for customers, pay suppliers in digital dollars, or give your app users a wallet of their own, the hard part is not the blockchain. It is keeping the keys safe, deciding who is allowed to move money, and proving to regulators that every transfer was screened. Fireblocks handles that work, and it does it through an API, which means your own software, or an AI assistant working on your behalf, can create wallets, move assets and check compliance directly. I keep a profile of what Fireblocks offers on [APIs.io](https://apis.io/providers/fireblocks/), and this is the version for the business reader.

## What Fireblocks does

Fireblocks describes itself as institutional digital-asset and stablecoin infrastructure. In plain terms, it is the plumbing that trading firms, fintechs, exchanges, payment companies, banks and Web3 companies use to hold and move digital assets. That covers custody (safekeeping the assets on someone's behalf), wallets both custodial and embedded in your own app, payments, tokenization (turning something of value into a token on a blockchain), staking, smart contracts and settlement. Its keys are secured with MPC, multi-party computation, which splits a signing key into pieces so no single person or server ever holds the whole thing. You can find it at [fireblocks.com](https://www.fireblocks.com/).

## What you can get done

### [Crypto Wallets](https://apis.io/capabilities/crypto-wallets/)

If you want your customers to have a wallet inside your app without sending them off to a separate crypto service, this is the capability that does it. Fireblocks calls these embedded wallets, and its non-custodial wallet API lets your software create them, add accounts and look them up. Separate internal wallets hold addresses your own team uses.

- `POST /ncw/wallets` creates a new embedded wallet for a customer.
- `GET /ncw/wallets` lists the embedded wallets you have created.
- `POST /ncw/wallets/{walletId}/accounts` adds an account inside a wallet.
- `GET /internal_wallets` lists your internal wallets.
- `POST /internal_wallets` creates a new internal wallet.

The [Vaults API](https://apis.io/apis/fireblocks/fireblocks-vaults-api/) is the other half of this story. Vaults are the root container for keys, balances and deposit addresses, and the [Transactions API](https://apis.io/apis/fireblocks/fireblocks-transactions-api/) is how assets actually move, with every transfer checked against your workspace policy before it is signed.

### [Regulatory Compliance Management](https://apis.io/capabilities/regulatory-compliance-management/)

Moving digital assets as a business comes with rules about knowing who is on the other end. The Travel Rule, for example, requires firms to pass identifying information along with transfers, much like a bank wire. Fireblocks gives your software a way to look up who owns an address, prove ownership of your own addresses, and take part in a shared address registry.

- `GET /address_registry/legal_entities/{address}` looks up the legal entity behind a blockchain address.
- `POST /address_registry/proof_of_ownership_exports` creates a Proof of Ownership PDF for an address.
- `POST /address_registry/proof_of_ownership_exports/verify` verifies a Proof of Ownership export someone sent you.
- `POST /address_registry/tenant` opts your workspace in to the address registry.
- `POST /screening/travel_rule/providers/trust/proof_of_address` creates a proof of address through the Trust network for Travel Rule exchanges.

The [Compliance and Policy API](https://apis.io/apis/fireblocks/fireblocks-compliance-api/) also covers AML (anti-money-laundering) transaction screening and the policy rules that decide which transfers need approval.

### [Digital Asset Custody](https://apis.io/capabilities/digital-asset-custody/)

Custody is about who controls the keys that sign transactions. Fireblocks' Key Link, which it labels beta, lets you register and manage your own signing keys so they plug into the same approval and signing process.

- `POST /key_link/signing_keys` adds a new signing key.
- `GET /key_link/signing_keys` lists your signing keys.
- `PATCH /key_link/signing_keys/{keyId}` modifies a signing key.
- `POST /key_link/signing_keys/bulk` registers signing keys in bulk.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message Fireblocks sends to your systems the moment something happens, such as a transaction being created or changing status, so your books and customer notifications stay current without anyone checking by hand.

- `POST /webhooks` creates a new webhook.
- `GET /webhooks` lists your webhooks.
- `POST /webhooks/resend` resends webhooks that failed to deliver.
- `POST /webhooks/resend/{txId}` resends the webhooks for one transaction.

The [Webhooks API](https://apis.io/apis/fireblocks/fireblocks-webhooks-api/) page lists the events you can subscribe to.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

When money moves, who can touch what matters. These operations manage the people in your Fireblocks console and the groups they belong to, so onboarding and offboarding staff can be part of your normal HR process.

- `GET /management/users` lists console users.
- `POST /management/users` creates a console user.
- `DELETE /management/users/{id}` requests deletion of a console user.
- `POST /management/user_groups` creates a user group.
- `PUT /management/user_groups/{groupId}` updates a user group.

Beyond these, Fireblocks also offers [tokenization](https://apis.io/apis/fireblocks/fireblocks-tokenization-api/) for issuing your own tokens or stablecoins, [staking](https://apis.io/apis/fireblocks/fireblocks-staking-api/) across proof-of-stake chains, and [on-chain data](https://apis.io/capabilities/on-chain-data-indexing/) such as token balances and holders for a contract.

## Getting started

Fireblocks is a paid, hosted service, meaning you call their endpoints rather than running anything yourself. Its pricing includes an Essentials plan at $999 per month, up to 6 months, and you can see the details in the [pricing section of the Fireblocks profile](https://apis.io/providers/fireblocks/#pricing).

The [Fireblocks API overview](https://developers.fireblocks.com/reference/api-overview) is the place to start building. On APIs.io, start from the [Fireblocks profile](https://apis.io/providers/fireblocks/), then the [Vaults API](https://apis.io/apis/fireblocks/fireblocks-vaults-api/), the [Transactions API](https://apis.io/apis/fireblocks/fireblocks-transactions-api/) and the [Compliance and Policy API](https://apis.io/apis/fireblocks/fireblocks-compliance-api/).

Pick the one movement of money you would most like to stop doing by hand, and map it to a vault, a transaction and a webhook first.
