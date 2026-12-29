---
published: true
layout: post
title: 'Send Notifications Across Email, SMS, Push And Slack From One Place With Knock'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-notifications-across-email-sms-push-and-slack-from-one-place-with-knock.png
date: 2026-12-28 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Knock
  - Application Communications
  - Tenant Provisioning & Lifecycle
  - Notification
  - Messaging
---

If your product needs to tell customers things, an order shipped, a comment was left, a trial is ending, you have probably ended up with email in one tool, text messages in another, push notifications somewhere else and nobody sure which message went out. [Knock](https://apis.io/providers/knock-app/) pulls that together, and you drive it through an API, which is a way for your software, or an AI assistant, to send and manage those messages by making requests instead of logging into a dashboard.

## What Knock does

[Knock](https://www.knock.app/) is notifications infrastructure as a service: a product and customer messaging platform for transactional, lifecycle, broadcast and in-product messages. It reaches people across email, SMS, push, in-app messages and guides, chat (Slack, Discord, Teams and WhatsApp) and outbound webhooks. There are two surfaces: a runtime API for triggering workflows and managing recipients and messages, and a Management API for creating and editing the resources themselves. Knock also ships SDKs in many languages, a CLI, a remote MCP server so AI assistants can call it, and a git-style environment, branch and commit model so changes to notifications can be tested before they go live.

## What you can get done

### [Application Communications](https://apis.io/capabilities/application-communications/)

The outcome: send one-off announcements to many people at once, a product update, a policy change, an outage notice, and check them before they go.

- `PUT /v1/broadcasts/{broadcast_key}` creates a broadcast or edits a draft.
- `PUT /v1/broadcasts/{broadcast_key}/validate` checks a broadcast for errors before you save it.
- `PUT /v1/broadcasts/{broadcast_key}/send` sends a broadcast right away.
- `GET /v1/broadcasts` lists the broadcasts in an environment.
- `GET /v1/broadcasts/{broadcast_key}` shows the details and status of one broadcast.

### [Tenant Provisioning & Lifecycle](https://apis.io/capabilities/tenant-provisioning-lifecycle/)

If you sell to businesses, each customer company is a tenant, and its notifications may need its own branding and settings. This keeps those tenants in sync with your product.

- `GET /v1/tenants` lists the tenants that exist.
- `GET /v1/tenants/{id}` looks up a tenant's name and settings.
- `POST /v1/tenants/bulk/set` syncs a large batch of tenants in one call.
- `POST /v1/tenants/bulk/delete` deletes many tenants in a single request.
- `DELETE /v1/tenants/{id}` deletes a tenant and everything tied to it.

## Workflows that put it together

A workflow here is a recipe of several API calls in order. (Knock also uses the word "workflow" for its own notification flows; these are the Arazzo recipes that drive them.)

- [Identify a user, set preferences and trigger a workflow](https://apis.io/arazzos/knock-app/knock-app-identify-user-set-preferences-trigger-workflow/) registers a recipient, applies their notification preferences, then sends to them.
- [Bulk identify users and notify](https://apis.io/arazzos/knock-app/knock-app-bulk-identify-users-notify-workflow/) loads a batch of users, waits for it to finish, then notifies them.
- [Cancellable workflow trigger](https://apis.io/arazzos/knock-app/knock-app-cancellable-workflow-trigger-workflow/) starts a notification you can call back by key, useful for reminders that no longer apply.
- [Merge users and re-notify](https://apis.io/arazzos/knock-app/knock-app-merge-users-and-renotify-workflow/) folds a duplicate person into one record, then notifies them.
- [Bulk set tenants and verify](https://apis.io/arazzos/knock-app/knock-app-bulk-set-tenants-verify-workflow/) upserts tenants and lists them to confirm.

## Ask for it in plain language

Our conversational overlays map everyday questions to these operations, so an assistant knows which call answers which. These are the kinds of questions they cover:

- How do I send a broadcast right away?
- Can I check a broadcast payload for errors before saving it?
- How do I see the details and status of one broadcast?
- Which tenants exist in this environment?
- How do I sync a large batch of tenants in one call?

You can see one in the [Knock Accounts API phrasing overlay](https://apis.io/overlays/knock-app/knock-app-accounts-api-phrasing-overlay/).

## Getting started

Knock is freemium with self-serve signup; the [pricing section of the APIs.io profile](https://apis.io/providers/knock-app/#pricing) lists a Free plan at $0/ month. The docs to start with are the [workflows API reference](https://docs.knock.app/api-reference/workflows), the [outbound webhooks overview](https://docs.knock.app/developer-tools/outbound-webhooks/overview) and the [webhook event types](https://docs.knock.app/developer-tools/outbound-webhooks/event-types). Then browse the [Knock profile on APIs.io](https://apis.io/providers/knock-app/), the [Broadcasts API](https://apis.io/apis/knock-app/knock-app-broadcasts-api/) and [Outbound Webhooks](https://apis.io/apis/knock-app/knock-webhooks/).

If your customer messages live in three different tools, sign up for the free plan and move one notification over to see how it feels.
