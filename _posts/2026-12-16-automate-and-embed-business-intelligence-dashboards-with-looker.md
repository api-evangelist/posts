---
published: true
layout: post
title: 'Automate And Embed Business Intelligence Dashboards With Looker'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-and-embed-business-intelligence-dashboards-with-looker.png
date: 2026-12-16 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Looker
  - IT Infrastructure Management
  - Business Intelligence
  - Analytics
---

Most teams that buy a business intelligence tool end up with the same list of follow-up wishes. Put the sales dashboard inside our customer portal. Send this report somewhere when it changes. Stop making someone log into the cloud console to check whether the analytics environment is healthy. [Looker](https://apis.io/providers/looker/) has APIs for all of those, which means your own software, a script, or an AI assistant can do the work instead of a person clicking through screens.

## What Looker does

[Looker](https://looker.com) is a business intelligence and data analytics platform that lets organizations explore, analyze and share real-time business analytics. It is part of Google Cloud now, and its developer surface reflects that: some of it is about the analytics themselves, and some of it is about running the Looker instances that hold them.

On APIs.io we track several Looker APIs, each aimed at a different job:

- The [LookML API](https://apis.io/apis/looker/lookml/) manages LookML projects, models and views. LookML is Looker's modeling language, the place where you define what "revenue" or "active customer" means once so every dashboard agrees.
- The [Looker Action API](https://apis.io/apis/looker/action/) lets you define destinations where Looker can send query results, dashboard results or user interactions, a bit like a webhook.
- The [Looker Embed SDK](https://apis.io/apis/looker/embed-sdk/) is a JavaScript library for putting dashboards, Looks, Explores and reports inside your own web application, with support for signed single sign-on.
- The [Extension Framework](https://apis.io/apis/looker/extension-framework/) is for building custom tools that run inside the Looker interface itself.
- The [Looker (Google Cloud core) API](https://apis.io/apis/looker/google-cloud-core/) manages Looker instances running on Google Cloud, including their lifecycle, backups and operations.

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

The capability we have mapped for Looker on APIs.io so far is the operational one, and it is easy to underrate. If your analytics platform is down, slow to provision, or stuck in a change nobody is watching, every dashboard on top of it is useless. These operations let a script or an assistant answer "where is our Looker running, and what is it in the middle of doing?" without someone digging through the console. APIs.io counts 20 operations here.

- `GET /v1/projects/{projectsId}/locations` lists the locations where Looker is available in your project.
- `GET /v1/projects/{projectsId}/locations/{locationsId}` reads the details of one location.
- `GET /v1/projects/{projectsId}/locations/{locationsId}/operations` lists the long-running operations (provisioning, upgrades and the like) in progress.
- `GET /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}` checks whether one of those operations has finished.
- `POST /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}:cancel` asks a running operation to stop.

The analytics-side jobs, such as pushing results to another system or embedding a dashboard, live in the Action API and the Embed SDK listed above.

## Ask for it in plain language

We publish a conversational overlay for Looker on APIs.io that maps everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of things you can ask:

- "Which Looker locations are available in my project?"
- "Has my long-running Looker operation finished?"
- "What long-running operations are in progress for my Looker instance?"
- "Can I cancel a Looker operation that is still running?"

The [Looker Projects API phrasing overlay](https://apis.io/overlays/looker/looker-projects-api-phrasing-overlay/) shows the full mapping.

## Getting started

Looker is a paid product. Our [pricing section](https://apis.io/providers/looker/#pricing) lists the Standard edition (annual commitment) as "Call sales", so expect a conversation before a contract. The [authentication guide](https://developers.looker.com/api/getting-started#authentication) explains how software signs in. For the jobs above, see the [Looker API explorer for projects](https://developers.looker.com/api/explorer/4.0/methods/Project), the [Actions overview](https://docs.cloud.google.com/looker/docs/actions-overview) and the [Embed SDK introduction](https://docs.cloud.google.com/looker/docs/embed-sdk-intro). On APIs.io, start with the [Looker profile](https://apis.io/providers/looker/), then the [Embed SDK](https://apis.io/apis/looker/embed-sdk/) and [Looker Projects API](https://apis.io/apis/looker/looker-projects-api/).

If the wish at the top of your list is "put the dashboard where customers already are", start with the Embed SDK.
