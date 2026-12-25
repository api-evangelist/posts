---
published: true
layout: post
title: 'Issue, Rotate And Revoke API Keys For Your Customers With Zuplo'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/issue-rotate-and-revoke-api-keys-for-your-customers-with-zuplo.png
date: 2026-12-25 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Zuplo
  - Developer Identity & Credential Management
  - Deployment Orchestration
  - Configuration & Secrets Management
  - API Management
  - API Gateway
---

If your business offers an API to customers or partners, you have a job that never ends: handing out keys to the people who should have them, changing those keys when something leaks, taking them back when a contract ends, and knowing who holds what. Doing that by hand through a dashboard works for five customers and falls apart at fifty. [Zuplo](https://apis.io/providers/zuplo/) lets you do it through an API, a way for your own software, or an AI assistant acting for you, to manage keys, deployments and settings automatically, for example the moment a customer signs up in your billing system.

## What Zuplo does

Zuplo says it is the API management platform for developers, built to help teams build, deploy and scale APIs faster. API management means the layer that sits in front of your API and handles who can call it, how often, and how it gets released. Zuplo also exposes its own management features as an API, which is what this story is about. More at [zuplo.com](https://www.zuplo.com/).

## What you can get done

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

This is the key-handling job. Zuplo organises keys into buckets (a group of customers for an account), consumers (one customer or app inside a bucket) and the keys each consumer holds. Wire it to your signup flow and every new customer gets a key without anyone touching a dashboard.

- `POST /v1/accounts/{accountName}/key-buckets/{bucketName}/consumers` creates a new consumer for a customer.
- `POST /v1/accounts/{accountName}/key-buckets/{bucketName}/consumers/{consumerName}/keys` issues a new API key to that consumer, with an expiry date if you want one.
- `POST /v1/accounts/{accountName}/key-buckets/{bucketName}/consumers/{consumerName}/keys/$bulk` issues several keys at once.
- `PATCH /v1/accounts/{accountName}/key-buckets/{bucketName}/consumers/{consumerName}/keys/{keyId}` updates a key, such as rotating it to a new value or changing its expiry.
- `DELETE /v1/accounts/{accountName}/key-buckets/{bucketName}/consumers/{consumerName}/keys/{keyId}` revokes a key.

### [Deployment Orchestration](https://apis.io/capabilities/deployment-orchestration/)

Release changes to your API gateway from your own tools instead of clicking through them.

- `POST /v1/deployments/sources` uploads the source code for a deployment.
- `GET /v1/accounts/{accountName}/projects/{projectName}/deployment-status/{statusId}` checks whether that upload has finished deploying.
- `GET /v1/accounts/{accountName}/projects/{projectName}/deployments` lists the deployment history of a project.
- `POST /v1/deployments/{deploymentName}/deploy` redeploys so a deployment picks up configuration changes.

### [Configuration & Secrets Management](https://apis.io/capabilities/configuration-secrets-management/)

Settings and secrets, such as the password your gateway uses to reach a back-end system, live in environment variables you can manage the same way.

- `POST /v1/accounts/{accountName}/projects/{projectName}/branches/{branchName}/variables` adds an environment variable, including a secret one, to a project branch.
- `PATCH /v1/accounts/{accountName}/projects/{projectName}/branches/{branchName}/variables/{variableName}` changes a variable's value.

## Workflows that put it together

A workflow is a recipe of several calls in order, written in a standard format called Arazzo so software can follow it step by step.

- [Create a Consumer and Issue an API Key](https://apis.io/arazzos/zuplo/zuplo-create-consumer-and-key-workflow/) sets up a new customer and hands them a key in one pass.
- [Bulk-Issue API Keys to a Consumer](https://apis.io/arazzos/zuplo/zuplo-bulk-issue-consumer-keys-workflow/) creates a consumer and issues several keys at once.
- [Deactivate a Consumer's API Key](https://apis.io/arazzos/zuplo/zuplo-deactivate-consumer-key-workflow/) finds a customer's key and deletes it to cut off access.
- [Add a Manager to a Consumer](https://apis.io/arazzos/zuplo/zuplo-add-consumer-manager-workflow/) gives a person on the customer's side the ability to manage their keys.
- [Find and Delete a Consumer](https://apis.io/arazzos/zuplo/zuplo-find-then-delete-consumer-workflow/) removes a customer who has left.

## Ask for it in plain language

Our conversational overlay maps everyday questions to the operation that answers them, so an assistant knows which call to make. These are the kinds of things you can ask:

- How do I issue a new API key to a consumer?
- Can I rotate a consumer's API key to a new value?
- How do I revoke an API key issued to a consumer?
- Has my uploaded source code finished deploying?
- Can I create a secret variable in a branch?

Each question points at one of the operations above, so the answer comes from a real call rather than a guess.

## Getting started

Access is freemium with self-serve signup. There is a Free plan, and the rest are in the [pricing section of the APIs.io profile](https://apis.io/providers/zuplo/#pricing). Signup and documentation start at [zuplo.com](https://www.zuplo.com/).

The [Zuplo profile on APIs.io](https://apis.io/providers/zuplo/) brings it together, including the [Keys API](https://apis.io/apis/zuplo/zuplo-api-keys-keys-api/), the [Consumers API](https://apis.io/apis/zuplo/zuplo-api-keys-consumers-api/) and the [Buckets API](https://apis.io/apis/zuplo/zuplo-api-keys-buckets-api/).

If you are still emailing keys to customers, start by automating the moment a new customer signs up.
