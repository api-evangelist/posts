---
published: true
layout: post
title: 'Automate Business Processes And Manage Software Robots With UiPath'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-business-processes-and-manage-software-robots-with-uipath.png
date: 2026-12-31 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - UiPath
  - Process Automation Governance
  - Software Quality Engineering
  - Identity & Access Management
  - Automation
  - RPA
---

Most businesses have a pile of repetitive work that nobody wants to do: copying data between systems, reading invoices, kicking off the same job every morning, checking that last night's run actually finished. Software robots can take that work on, but once you have more than a handful of them, managing the robots becomes its own job. [UiPath](https://apis.io/providers/uipath/) is one of the platforms built for exactly this, and it exposes its platform through APIs, which are a way for your own software, or an AI assistant working for you, to ask UiPath to do things directly instead of someone clicking through the console.

## What UiPath does

UiPath is an enterprise automation platform covering robotic process automation (RPA, meaning software robots that operate other software the way a person would), AI-powered automation and agentic automation. It is made of several products: Orchestrator for managing robots and automation jobs, Studio for building automation workflows, Document Understanding for reading and processing documents, Data Service for storing structured data, Automation Hub for managing the pipeline of automation ideas, Test Manager for automated testing, and Platform Management for administering organizations and tenants. You can learn more on the [UiPath website](https://www.uipath.com).

## What you can get done

### Govern your pipeline of automation ideas

The hardest part of automation is often deciding what to automate next. [Process automation governance](https://apis.io/capabilities/process-automation-governance/) in UiPath lives in Automation Hub, where people submit ideas, they get assessed, and the good ones move through phases into real projects. Through the API, your intake form, your project tracker or an assistant can feed and read that pipeline directly.

- `GET /automations` lists the automation ideas and projects in the pipeline.
- `POST /automations` submits a new automation idea for assessment.
- `GET /automations/{automationId}` gets the phase, status and details of one automation.
- `PATCH /automations/{automationId}` advances an automation to its next phase or changes its status.
- `GET /automations/{automationId}/collaborators` shows who is working on an automation and in what role.

### Test your automations before they break something

Robots that touch finance or customer systems need testing like any other software. [Software quality engineering](https://apis.io/capabilities/software-quality-engineering/) runs through Test Manager, where you organize test projects, test cases and test sets, then read back the results of each run.

- `POST /api/v2/projects` creates a test project for a testing effort.
- `POST /api/v2/projects/{projectId}/testcases` adds a test case, which can be linked to an automation package.
- `POST /api/v2/projects/{projectId}/testsets` groups test cases into a test set.
- `GET /api/v2/projects/{projectId}/testexecutions` lists the pass or fail results of each test run.

### Control who can do what

As more people build and run automations, you need to know who has access. [Identity and access management](https://apis.io/capabilities/identity-access-management/) covers users, roles and groups across Automation Hub, Orchestrator and Automation Cloud.

- `GET /users` lists the people registered in Automation Hub.
- `POST /adduser` adds an existing directory user to Automation Hub, with a role.
- `POST /edituser` changes a user's role or deactivates them.
- `GET /roles` lists the roles you can assign.
- `GET /odata/Users` lists Orchestrator users and can filter them by state.

### Get told when jobs finish or fail

Nobody wants to stare at a dashboard waiting for a robot. A webhook is a message UiPath sends to your system the moment something happens, and [webhook and event subscription management](https://apis.io/capabilities/webhook-event-subscription-management/) lets you set those up.

- `GET /odata/Webhooks/UiPath.Server.Configuration.OData.GetEventTypes()` lists the job, robot and queue events you can subscribe to.
- `POST /odata/Webhooks` creates a subscription that sends events to your endpoint, optionally signed with a secret.
- `GET /odata/Webhooks` lists the subscriptions you already have.
- `DELETE /odata/Webhooks({key})` stops a webhook from sending notifications.

## Workflows that put it together

A workflow is a recipe of several API calls run in order to finish one job. UiPath's are written in Arazzo, an open format for describing those recipes:

- [Digitize, Classify, and Extract a Document](https://apis.io/arazzos/uipath/uipath-digitize-classify-extract-workflow/) runs the full document understanding pipeline, turning a scanned document into structured data.
- [Discover Extractors and Extract a Document](https://apis.io/arazzos/uipath/uipath-discover-and-extract-document-workflow/) finds the right extractor for a project, then pulls the data out of a document.
- [Add and Track a Queue Item](https://apis.io/arazzos/uipath/uipath-add-and-track-queue-item-workflow/) hands a piece of work to a robot queue and checks its status.
- [Fleet Readiness Audit](https://apis.io/arazzos/uipath/uipath-fleet-readiness-audit-workflow/) inventories a folder's machines, robots and recent jobs.
- [Bootstrap a Test Project](https://apis.io/arazzos/uipath/uipath-bootstrap-test-project-workflow/) creates a test project, seeds a test case and a test set, and reads it back.
- [Asset Lifecycle](https://apis.io/arazzos/uipath/uipath-asset-lifecycle-workflow/) creates, reads, updates and deletes a shared asset such as a stored credential.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to UiPath's operations, so an assistant knows which call answers which question:

- Which automation ideas are in the pipeline right now?
- How do I move an automation idea to the next phase?
- What was the pass or fail result of each test set run in a project?
- How do I get Orchestrator to send job or queue events to my endpoint?
- Can I deactivate an Automation Hub user?

You can see how the mapping works in the [UiPath Assets API phrasing overlay](https://apis.io/overlays/uipath/uipath-assets-api-phrasing-overlay/).

## Getting started

UiPath is a hosted service you call, with self-serve signup and a free tier. For plans, see the [pricing section of the UiPath profile](https://apis.io/providers/uipath/#pricing), where the Community plan is listed as free forever. The [Orchestrator API guide](https://docs.uipath.com/orchestrator/automation-cloud/latest/api-guide/read-me), the [Automation Hub API guide](https://docs.uipath.com/automation-hub/automation-cloud/latest/api-guide/introduction-to-automation-hub-api-1) and the [Document Understanding API overview](https://docs.uipath.com/document-understanding/automation-cloud/latest/api-guide/api-overview) are the places to begin. On APIs.io, start with the [UiPath profile](https://apis.io/providers/uipath/), then the [Automations API](https://apis.io/apis/uipath/uipath-automations-api/), the [Jobs API](https://apis.io/apis/uipath/uipath-jobs-api/) and the [Extraction API](https://apis.io/apis/uipath/uipath-extraction-api/). If your team is drowning in ideas for what to automate, start with the Automation Hub calls and let the pipeline tell you what to build next.
