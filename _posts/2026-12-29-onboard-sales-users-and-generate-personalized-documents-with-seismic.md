---
published: true
layout: post
title: 'Onboard Sales Users And Generate Personalized Documents With Seismic'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/onboard-sales-users-and-generate-personalized-documents-with-seismic.png
date: 2026-12-29 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Seismic
  - Identity & Access Management
  - Sales Enablement
  - Content Management
---

If you run a sales team, you know the drill. A new rep starts and someone has to set up their account, put them in the right teams and make sure they can see the right decks. A deal heats up and someone has to build a proposal by copying numbers out of the CRM. A quarter ends and someone wants to know which content actually got used. [Seismic](https://apis.io/providers/seismic/) runs that kind of sales content work, and it exposes it through an API, which lets your other software, or an AI assistant, do these chores for you instead of a person clicking through screens.

## What Seismic does

Seismic calls itself the global leader in enablement, which is their claim, not mine. What the platform provides is content management, learning and coaching, dynamic document generation, and buyer engagement, through a suite of APIs. You can read more on the [Seismic website](https://seismic.com).

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

The part of Seismic we have mapped to a business capability so far is who can get in and what they can see. In Seismic, groups control which content people have access to, so getting users and groups right is how you make sure a rep in one region sees their region's material and not someone else's. Doing it through the API means your HR or identity system can keep Seismic in sync automatically when people join, move or leave.

- `POST /users` invites a new person to the platform, with a role and teams.
- `GET /users` lists your users, including only active ones or those in a particular group.
- `GET /users/{userId}/groups` shows which groups a user belongs to.
- `PUT /users/{userId}/groups` replaces a user's group memberships with a new set.
- `POST /groups` creates a group, optionally nested under a parent group.
- `PATCH /groups/{groupId}` renames a group or moves it under a different parent.

The rest of Seismic's surface, the content, folders, LiveDocs, delivery and analytics APIs, is listed on its profile and shows up in the workflows below.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish a bigger job. These are written in a format called Arazzo, so software can follow them step by step.

- [Onboard a User](https://apis.io/arazzos/seismic/seismic-onboard-user-workflow/) creates an account, confirms it and assigns group memberships.
- [Add a User to a Group](https://apis.io/arazzos/seismic/seismic-add-user-to-group-workflow/) finds a group by name, adds a user and confirms it.
- [Audit a Team Roster](https://apis.io/arazzos/seismic/seismic-audit-team-roster-workflow/) finds a team and lists its members.
- [Generate a Livedoc from a CRM Data Source](https://apis.io/arazzos/seismic/seismic-livedoc-from-crm-datasource-workflow/) merges a CRM record into a template to produce a personalized document.
- [Generate a Livedoc Asynchronously](https://apis.io/arazzos/seismic/seismic-generate-livedoc-async-workflow/) inspects a template's inputs, starts generation and checks on the job.
- [Organize Content into a Folder](https://apis.io/arazzos/seismic/seismic-organize-content-into-folder-workflow/) creates a folder and moves matching content into it.
- [Export an Analytics Report](https://apis.io/arazzos/seismic/seismic-export-analytics-report-workflow/) reads a report and kicks off an export.
- [Download a Content Version](https://apis.io/arazzos/seismic/seismic-download-content-version-workflow/) finds a content item and downloads a specific or latest version.

A LiveDoc, in Seismic's terms, is a document that fills itself in from data, such as a proposal that pulls the customer name and pricing straight from your CRM.

## Ask for it in plain language

We publish conversational overlays for Seismic that map everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "Who are the users in our Seismic platform?"
- "How do I add a new person to the platform with an invitation email?"
- "Which user groups does a particular user belong to?"
- "Can a new group be nested under a parent group?"
- "Can I rename a group or move it under a different parent?"

You can see one in the [Seismic Content API phrasing overlay](https://apis.io/overlays/seismic/seismic-content-api-phrasing-overlay/).

## Getting started

Seismic is an enterprise, hosted service: you call their endpoint, and access comes with a Seismic account. I could not find a published price; the [pricing section](https://apis.io/providers/seismic/#pricing) on APIs.io is where that will show up. Read the [authentication guide](https://developer.seismic.com/seismicsoftware/docs/authentication) first. On APIs.io, browse the [Seismic profile](https://apis.io/providers/seismic/), the [Groups API](https://apis.io/apis/seismic/seismic-groups-api/), the [LiveDocs API](https://apis.io/apis/seismic/seismic-livedocs-api/) and the [Content Analytics API](https://apis.io/apis/seismic/seismic-content-analytics-api/).

If you already use Seismic, start by automating onboarding, since that is the chore every new hire triggers.
