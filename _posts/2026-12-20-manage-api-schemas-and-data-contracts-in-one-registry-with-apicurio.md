---
published: true
layout: post
title: 'Manage API Schemas And Data Contracts In One Registry With Apicurio'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-api-schemas-and-data-contracts-in-one-registry-with-apicurio.png
date: 2026-12-20 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Apicurio
  - Data Governance Management
  - Schema Registry
  - API Design
---

If your company has more than a handful of systems talking to each other, somebody, somewhere, is keeping track of what the data is supposed to look like. Usually it is a mix of spreadsheets, wiki pages and the memory of one senior engineer. The day that engineer goes on vacation and a field quietly changes shape, orders stop flowing, reports break, and nobody knows why. What you actually want is one place that holds the agreed shape of your data and your APIs, and that refuses changes that would break the people depending on them. Apicurio does this, and it does it through an API, which means your software, your build pipeline, or an AI assistant working for you can register, look up and enforce those agreements without anyone opening a wiki. I keep a profile of it on [APIs.io](https://apis.io/providers/apicurio/).

## What Apicurio does

Apicurio is an open source project for API and schema tooling, maintained by Red Hat under the Apache 2.0 license. Its centerpiece is a registry: a cloud-native store for the files that describe your APIs and data, including OpenAPI, AsyncAPI, Avro, JSON Schema and Protobuf. Around that it offers a visual design studio, data-modeling libraries, code generation, and an embedded editor. The project is part of the CNCF Sandbox, and it comes in free community editions with commercial support available. You can learn more on the [Apicurio website](https://www.apicur.io/).

A quick word on jargon. A *schema* is the agreed shape of a piece of data: which fields a customer record has, which are required, what type each one is. An *artifact* is just Apicurio's word for any one of those description files stored in the registry.

## What you can get done

I map what a provider offers into business capabilities, which are the outcomes you are after, and then to the operations, the individual API calls, that deliver them.

### [Data Governance Management](https://apis.io/capabilities/data-governance-management/)

Data governance sounds like something only a bank worries about, but it really just means deciding what your data should look like, writing that down, and making sure everyone sticks to it. Apicurio handles this with *data contracts*: a contract attached to a schema in the registry that says who owns it, what state it is in, and what rules any change has to pass. Set a company-wide rulebook once, and every team inherits it.

- `GET /admin/contracts/ruleset` reads the global rulebook every contract is checked against.
- `PUT /admin/contracts/ruleset` sets or replaces that global rulebook.
- `DELETE /admin/contracts/ruleset` removes the global rulebook.
- `GET /search/contracts` searches across all the data contracts in the registry.
- `GET /search/contract/rules` finds contract rules by tag, so you can see every rule about, say, personal data.
- `GET /groups/{groupId}/artifacts/{artifactId}/contract/metadata` reads the contract details for one schema, such as its owner and status.

Beyond contracts, the registry is broken into smaller APIs on APIs.io: the [Artifacts API](https://apis.io/apis/apicurio/apicurio-artifacts-api/) for storing and fetching the description files themselves, the [Artifact rules API](https://apis.io/apis/apicurio/apicurio-artifact-rules-api/) for per-schema rules like compatibility checks, the [Branches API](https://apis.io/apis/apicurio/apicurio-branches-api/) for keeping parallel versions, and the [Admin API](https://apis.io/apis/apicurio/apicurio-admin-api/) for running the registry.

## Why a registry matters to the business

The plain-language payoff is fewer surprise outages. When a developer tries to change the shape of an order record in a way that would break the warehouse system, a registry with compatibility rules can reject the change before it ships, instead of you finding out from an angry customer. It also gives you a single answer to "what data do we have and who owns it", which matters the moment an auditor, a partner, or a new AI project asks. And because the registry speaks open formats like OpenAPI and AsyncAPI, what you store there is not locked into Apicurio.

## Getting started

Apicurio is open source, so you can run it yourself for free, and you are not calling a hosted endpoint owned by someone else unless you choose a commercially supported option. I keep what I know about its plans in the [pricing section of the profile](https://apis.io/providers/apicurio/#pricing). Start with the [Apicurio Registry documentation](https://www.apicur.io/registry/docs/), and if you want the design tooling, the [Apicurio Studio documentation](https://www.apicur.io/studio/docs/), keeping in mind Studio is being folded into the registry's own design features. On APIs.io you can browse the [Apicurio profile](https://apis.io/providers/apicurio/), the [Apicurio Registry](https://apis.io/apis/apicurio/apicurio-registry/), and the [Contracts API](https://apis.io/apis/apicurio/apicurio-contracts-api/). Pick the one data shape that breaks most often in your business, register it, and put a rule on it.
