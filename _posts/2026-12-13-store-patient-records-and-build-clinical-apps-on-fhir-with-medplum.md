---
published: true
layout: post
title: 'Store Patient Records And Build Clinical Apps On FHIR With Medplum'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/store-patient-records-and-build-clinical-apps-on-fhir-with-medplum.png
date: 2026-12-13 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Medplum
  - Healthcare Interoperability Operations
  - Healthcare
  - FHIR
---

If you are building a digital health product, a virtual clinic, a care coordination tool, a lab results portal, you hit the same wall early: you need somewhere safe to keep patient records, in a format other healthcare systems will accept, with the security and compliance paperwork already sorted. Building that yourself eats the first year. Medplum is a platform that gives you that foundation, and everything in it is reachable through an API, which means your app, your back-office scripts or an AI assistant can create, find and update clinical records for you. Everything I have catalogued about Medplum is on [their APIs.io profile](https://apis.io/providers/medplum/).

## What Medplum does

[Medplum](https://www.medplum.com) is an open-source, FHIR-native developer platform for shipping clinical software. FHIR, Fast Healthcare Interoperability Resources, is the standard way healthcare systems describe and exchange things like patients, encounters, observations and reports. Medplum bundles a FHIR R4 datastore with REST and GraphQL APIs, a TypeScript SDK, React components, OAuth and SMART on FHIR sign-in, access policies, subscriptions that react when data changes, and Bots, small pieces of code that run on Medplum's servers. You can use it as a hosted service or run it yourself from the open-source code. Medplum says it is HIPAA, SOC 2 Type II and ONC-certified.

## What you can get done

### Keep and exchange clinical records in the standard format

The capability I have mapped is [Healthcare Interoperability Operations](https://apis.io/capabilities/healthcare-interoperability-operations/): storing clinical data in FHIR and moving it in and out. The business outcome is that your product speaks the same language as hospitals, labs and payers from day one, instead of translating later.

- `POST /fhir/R4/{resourceType}` creates a new record, a Patient or an Encounter, and the server assigns its id.
- `GET /fhir/R4/{resourceType}` searches records of one type, for example every Patient in your project or every Observation.
- `PUT /fhir/R4/{resourceType}` updates a record only if it matches the conditions you give, which helps avoid duplicates.
- `POST /fhir/R4/{resourceType}/$validate` checks a record against the FHIR rules before you save it.
- `POST /fhir/R4` sends a batch or transaction, several changes in one request, all or nothing.

## Workflows that put it together

A workflow is a recipe of several calls in order, written down in the Arazzo format so software can follow it step by step. A few of Medplum's:

- [Clinical Data Query](https://apis.io/arazzos/medplum/medplum-clinical-data-query-workflow/): find a patient by name, read the record, then pull that patient's Observations.
- [Create Diagnostic Report](https://apis.io/arazzos/medplum/medplum-create-diagnostic-report-workflow/): record a result, then assemble a report that references it.
- [Amend Resource With History](https://apis.io/arazzos/medplum/medplum-amend-resource-with-history-workflow/): update a record, then inspect its version history, which matters when you need to show what changed and when.
- [Deploy Bot](https://apis.io/arazzos/medplum/medplum-deploy-and-run-bot-workflow/): create a Bot, then a Subscription that runs it whenever matching data changes.
- [FHIR Resource CRUD](https://apis.io/arazzos/medplum/medplum-fhir-resource-crud-workflow/): create, read, update and search a record end to end.

## Ask for it in plain language

We have written a conversational overlay for Medplum's FHIR API that maps everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions it covers:

- How do I list all the Patient resources stored in my Medplum project?
- Can I pull back every Observation of one resource type in a single FHIR search?
- How do I add a brand-new Patient record to the FHIR server?
- Can I post a new Encounter resource and have the server assign its id?

The full set is on [the Medplum FHIR API phrasing overlay](https://apis.io/overlays/medplum/medplum-fhir-api-phrasing-overlay/).

## Getting started

Medplum is open core, an open-source project plus a commercial hosted product, with self-serve signup. The plan I have on file starts at $0/month as the Free tier; the rest is in [the Pricing section of their APIs.io profile](https://apis.io/providers/medplum/#pricing). Sign-in is covered in [the authentication docs](https://www.medplum.com/docs/auth), and from there read about [GraphQL](https://www.medplum.com/docs/graphql), [Bots](https://www.medplum.com/docs/bots) and [Subscriptions](https://www.medplum.com/docs/subscriptions). On APIs.io, browse [the Medplum FHIR API](https://apis.io/apis/medplum/medplum-fhir-api/), [the GraphQL API](https://apis.io/apis/medplum/medplum-graphql-api/) and [Bots](https://apis.io/apis/medplum/medplum-bots/), or start from [the Medplum profile](https://apis.io/providers/medplum/).

If you are sketching a health product, create one Patient and one Observation on the free tier and you will know within an afternoon whether this foundation fits.
