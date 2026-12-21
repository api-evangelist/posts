---
published: true
layout: post
title: 'Roll Out New Features Safely With Feature Flags From DevCycle'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/roll-out-new-features-safely-with-feature-flags-from-devcycle.png
date: 2026-12-21 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - DevCycle
  - Feature Flag Management
  - Product Telemetry & Experimentation Management
  - Webhook & Event Subscription Management
  - Feature Flags
  - Developer Tools
---

Launching a new feature to every customer at once is a gamble. If something breaks, everyone sees it. What most product teams actually want is to turn a feature on for a few people, watch what happens, then widen it, and to switch it off instantly if it misbehaves. That is what a feature flag does: it is an on/off switch for a piece of your product that you control without shipping new code. [DevCycle](https://apis.io/providers/devcycle/) manages those switches, and it offers an API so your own tools, or an AI assistant, can flip and inspect them for you.

## What DevCycle does

DevCycle is a feature flag and feature management platform, a Dynatrace company, built around OpenFeature, the open standard for feature flags. It helps teams create flags, target them to particular audiences, roll them out gradually and clean them up afterward. It offers a Management API for running projects, environments, features and audiences, and a Bucketing API that decides, for a given user, which version of a feature they get. There are also SDKs for the major programming languages, a command line tool and a hosted MCP server for AI coding agents. See the [DevCycle website](https://www.devcycle.com/).

## What you can get done

### [Feature Flag Management](https://apis.io/capabilities/feature-flag-management/)

The core outcome: create features, decide who sees them in each environment (such as testing versus live), and change that at any moment.

- `POST /v2/projects/{project}/features` creates a new feature with its variations.
- `GET /v2/projects/{project}/features` lists the features in a project, filterable by type or status.
- `PATCH /v2/projects/{project}/features/{feature}` updates a feature's name, description or variations.
- `GET /v1/projects/{project}/features/{feature}/configurations` shows how a feature is configured across environments.
- `PATCH /v1/projects/{project}/features/{feature}/configurations` changes who a feature is targeted to in one environment.

### [Product Telemetry & Experimentation Management](https://apis.io/capabilities/product-telemetry-experimentation-management/)

Flags are more useful when you measure what they do. Metrics let you track an event and see whether a feature moves it up or down, which is the basis of an experiment.

- `POST /v1/projects/{project}/metrics` defines a new metric tied to a custom event.
- `GET /v1/projects/{project}/metrics` lists the metrics in a project.
- `GET /v1/projects/{project}/metrics/{key}` shows which event a metric uses.
- `GET /v1/projects/{project}/metrics/{key}/results` fetches a metric's results for a feature.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message DevCycle sends to a web address you choose when something happens, so your chat channel or change log hears about flag changes automatically.

- `POST /v1/projects/{project}/webhooks` creates a webhook.
- `GET /v1/projects/{project}/webhooks` lists the webhooks configured for a project.
- `PATCH /v1/projects/{project}/webhooks/{id}` changes the address a webhook posts to.

### [Software Release & Deployment Management](https://apis.io/capabilities/software-release-deployment-management/)

For teams that require a second pair of eyes before a flag changes in production.

- `GET /v2/projects/{project}/change-requests` lists the feature change requests open in a project.

## Workflows that put it together

A workflow is a recipe of several calls in order that finishes a whole job.

- [Create a feature with a variable and variation](https://apis.io/arazzos/devcycle/devcycle-create-feature/) sets up a complete new flag through the Management API.
- [Evaluate feature flags for a user](https://apis.io/arazzos/devcycle/devcycle-evaluate-flags/) fetches every feature and variable a given user should see, then reports an event back.

## Ask for it in plain language

Our conversational overlays map everyday questions to the operations above, so an assistant knows which call answers which question. These are the kinds of things you can ask, with the [audiences phrasing overlay](https://apis.io/overlays/devcycle/devcycle-audiences-api-phrasing-overlay/) as one example:

- Which features exist in my project?
- How do I change the status of a feature configuration?
- How do I define a new metric that tracks a custom event?
- How do I get feature events sent to a URL when they fire?
- Which feature change requests are open in my project?

## Getting started

DevCycle is freemium with self-serve signup, and it is a hosted service you call. Its Free plan is listed at $0; the [DevCycle pricing section on APIs.io](https://apis.io/providers/devcycle/#pricing) has the other tiers. The [Management API documentation](https://docs.devcycle.com/management-api/) and the [Bucketing API documentation](https://docs.devcycle.com/bucketing-api/) are the places to start, and the [DevCycle profile on APIs.io](https://apis.io/providers/devcycle/) links the [Features v2 API](https://apis.io/apis/devcycle/devcycle-features-v2-api/), the [Bucketing API](https://apis.io/apis/devcycle/devcycle-bucketing-api-api/) and the [Audiences API](https://apis.io/apis/devcycle/devcycle-audiences-api/).

Take the next feature you are nervous about launching and put it behind a flag before it ships.
