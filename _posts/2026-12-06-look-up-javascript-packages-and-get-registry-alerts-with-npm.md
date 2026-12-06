---
published: true
layout: post
title: 'Look Up JavaScript Packages And Get Registry Alerts With npm'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/look-up-javascript-packages-and-get-registry-alerts-with-npm.png
date: 2026-12-06 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - npm
  - Package Registries & Distribution
  - Developer Identity & Credential Management
  - Webhook & Event Subscription Management
  - Developer Tools
  - JavaScript
---

If your product is built with JavaScript, a large share of it was written by strangers and downloaded from npm. That raises everyday business questions: what versions are we on, did a package we depend on just change, and who on the team holds a publishing key they should not? npm answers those through an API, a doorway your build system, a security tool or an AI assistant can call without anyone opening a terminal. I keep the details on the [npm profile on APIs.io](https://apis.io/providers/npm/).

## What npm does

npm is the package registry for the Node.js ecosystem, and npm describes it as the world's largest software registry. A package is a reusable bundle of code; a registry is the library everyone borrows from. npm's developer platform provides APIs for searching and retrieving package metadata, managing access tokens, subscribing to registry event webhooks and publishing packages with provenance, a verifiable record of which source code and build produced a package. More on the [npm website](https://www.npmjs.com/).

## What you can get done

### [Package Registries & Distribution](https://apis.io/capabilities/package-registries-distribution/)

Looking up what a package is and what state a version is in. A compliance or inventory tool uses this to know exactly what your software is made of.

- `GET /{package}` gets a package document, which npm calls a packument, with every version and its metadata.
- `GET /{package}/{version}` gets one specific version.
- `GET /-/package/{package-name}/version/{version}/status` gets the lifecycle status of an exact version.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

npm calls these hooks. You subscribe to changes in the registry, and npm sends a message to your system whenever something changes. That is how you hear about a surprise release of a library you depend on before it reaches production.

- `GET /-/npm/v1/hooks` lists your webhooks.
- `POST /-/npm/v1/hooks/hook` creates a webhook.
- `GET /-/npm/v1/hooks/hook/{id}` gets one webhook.
- `PUT /-/npm/v1/hooks/hook/{id}` updates it.
- `DELETE /-/npm/v1/hooks/hook/{id}` deletes it.

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

Publishing keys are the crown jewels: whoever holds one can push code that your customers will install. These operations let you audit and clean up tokens, and swap long-lived tokens for short-lived ones issued to your build system through OIDC, a standard way for one system to vouch for another.

- `GET /-/npm/v1/tokens` lists access tokens.
- `POST /-/npm/v1/tokens` creates an access token.
- `DELETE /-/npm/v1/tokens/token/{token_id}` deletes an access token.
- `POST /-/npm/v1/oidc/token/exchange/package/{package_name}` exchanges an OIDC token from your CI system for a short-lived npm token.

## Beyond the capabilities

The profile carries more than these three capabilities. The [Search API](https://apis.io/apis/npm/npm-search-api/) does full-text search across the registry, the [Audit API](https://apis.io/apis/npm/npm-audit-api/) covers security audits of your dependencies, and the [Trusted Publishers API](https://apis.io/apis/npm/npm-trusted-publishers-api/) configures publishing from CI without long-lived tokens.

## Getting started

Access is freemium with a free trial and self-serve signup, and npm runs it as a hosted service you call. The [pricing section](https://apis.io/providers/npm/#pricing) has what I have gathered on plans.

Read the [registry API documentation](https://github.com/npm/registry/blob/main/docs/REGISTRY-API.md), npm's [introduction to hooks](https://blog.npmjs.org/post/145260155635/introducing-hooks-get-notifications-of-npm) and the [CLI docs](https://docs.npmjs.com/cli). On APIs.io, the [Registry API](https://apis.io/apis/npm/registry/) and [Hooks API](https://apis.io/apis/npm/hooks/) are where I would start.

This week, list your organization's npm tokens and delete the ones nobody can explain; it is the cheapest security win in the JavaScript world.
