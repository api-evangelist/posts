---
published: true
layout: post
title: 'Manage Cloud Databases And Access Control Automatically With Redis'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-cloud-databases-and-access-control-automatically-with-redis.png
date: 2026-12-18 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Redis
  - IT Infrastructure Management
  - Identity & Access Management
  - Database
  - Cache
---

If your business runs on a fast database or cache, sooner or later someone has to create new databases, resize them, connect them to your private network, and decide who is allowed to read and write what. Done by hand in a dashboard, that work is slow and easy to get wrong. [Redis](https://apis.io/providers/redis/) lets you do it through an API, which is a way for software, or an AI assistant working on your behalf, to make those changes for you, the same way every time.

## What Redis does

Redis describes itself as an open source, in-memory data structure store used as a database, cache, message broker and streaming engine. In plain terms, it keeps data in memory so applications can read and write it very quickly, which is why it shows up behind caching, session management, leaderboards, messaging and real-time analytics. The project is governed by the Redis Community and maintained by Redis Inc. You can learn more at [redis.io](https://redis.io/).

Beyond the database itself, Redis offers hosted and self-managed products, and those come with management APIs: the [Redis Cloud API](https://apis.io/apis/redis/redis-cloud-api/) for subscriptions, databases, cloud accounts, access control and logs on Redis Cloud, and the [Redis Enterprise API](https://apis.io/apis/redis/redis-enterprise-api/) for running Redis Enterprise Software clusters yourself.

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

This is the work of keeping your database infrastructure running: creating and updating databases, and connecting them securely to the rest of your cloud network. Instead of a person clicking through settings each time a team needs a database or a network change, your own tools can make the request and get a predictable result. A "transit gateway" here is an AWS networking hub that lets your private networks talk to each other; Redis can attach to it so your applications reach the database without going over the public internet.

- `GET /v1/fixed/subscriptions/{subscriptionId}/databases/{databaseId}` looks up the settings of one database in an Essentials subscription.
- `PUT /v1/fixed/subscriptions/{subscriptionId}/databases/{databaseId}` renames or updates an Essentials database.
- `POST /v1/subscriptions/{subscriptionId}/transitGateways/{TgwId}/attachment` attaches a transit gateway to a subscription.
- `PUT /v1/subscriptions/{subscriptionId}/transitGateways/invitations/{tgwInvitationId}/accept` accepts a shared transit gateway invitation.
- `DELETE /v1/subscriptions/{subscriptionId}/transitGateways/{TgwId}/attachment` detaches a transit gateway from a subscription.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Every database needs rules about who can touch it. Redis manages this with access control users, roles and rules, and the API lets you look them up, change them and remove them. That matters when someone leaves a team, when a password needs rotating, or when an auditor asks you to prove access is tidy.

- `GET /v1/acl/users/{aclUserId}` looks up a single access control user.
- `PUT /v1/acl/users/{aclUserId}` changes an access control user's role or password.
- `DELETE /v1/acl/users/{aclUserId}` removes an access control user you no longer need.
- `PUT /v1/acl/roles/{aclRoleId}` changes the permissions on a database access role.
- `PUT /v1/acl/redisRules/{aclRedisRuleId}` changes a Redis ACL rule.

## Ask for it in plain language

We maintain a conversational overlay for Redis, a layer that maps everyday questions onto the operations above, so an assistant knows which call answers which question. These are the kinds of questions it maps:

- "How do I rotate the database password of an existing ACL user?"
- "Can I rename an existing Essentials database?"
- "How do I attach an AWS transit gateway to my Redis subscription?"
- "How do I remove an access control user from my account?"
- "Can I change which role an access control user is assigned to?"

You can see one of them in the [Redis Account API phrasing overlay](https://apis.io/overlays/redis/redis-account-api-phrasing-overlay/).

## Getting started

Redis offers a freemium model, so you can start without paying; see the [pricing section](https://apis.io/providers/redis/#pricing) on the APIs.io profile for what we have on cost. The [Redis Cloud API documentation](https://redis.io/docs/latest/operate/rc/api/) and the [getting started guide for authentication](https://redis.io/docs/latest/operate/rc/api/get-started/) are the place to begin, with the [Redis Enterprise REST API reference](https://redis.io/docs/latest/operate/rs/references/rest-api/) for self-managed clusters and the [command reference](https://redis.io/docs/latest/commands/) for the database itself. On APIs.io, start from the [Redis profile](https://apis.io/providers/redis/), then the [Redis Cloud API](https://apis.io/apis/redis/redis-cloud-api/), [Redis Core](https://apis.io/apis/redis/redis-core/) and [Redis Agent Memory - Stores API](https://apis.io/apis/redis/redis-agent-memory-stores-api/) pages.

If you already pay someone to click through database settings every week, pick one of those jobs and hand it to the API first.
