---
published: true
layout: post
title: 'Order Lab Tests, Pull Patient Records And Check Insurance With Health Gorilla'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/order-lab-tests-pull-patient-records-and-check-insurance-with-health-gorilla.png
date: 2027-01-02 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Health Gorilla
  - Healthcare Interoperability Operations
  - Computerised Provider Order Entry
  - Diagnostic Results Management
  - Eligibility & Benefits Verification
  - Health
  - FHIR
---

If you run a clinic, a telehealth service or a digital health product, a lot of time goes to chasing information: ordering a blood test and waiting for results, getting a new patient's history from wherever they were seen before, and checking whether their insurance covers a visit. Health Gorilla connects those pieces through an API, which is a way for other software, or an AI assistant, to ask Health Gorilla to place an order, pull a record or look up coverage, without staff re-typing it into yet another portal. I keep a profile of what Health Gorilla offers [on APIs.io](https://apis.io/providers/health-gorilla/), and this is a plain-language walk through what you can get done with it.

## What Health Gorilla does

Health Gorilla operates a national health-data interoperability network, meaning it connects the systems that hold patient information so they can share it, along with a FHIR-first API suite for healthcare developers. FHIR is the modern standard for exchanging healthcare data. Its API covers patient records, person-authorized record retrieval across national exchange networks (QHIN and TEFCA, the US framework for nationwide health information exchange), lab and radiology ordering and results, clinical documents, and coverage and eligibility data, all under OAuth 2.0. You can learn more on the [Health Gorilla website](https://www.healthgorilla.com).

## What you can get done

### [Healthcare Interoperability Operations](https://apis.io/capabilities/healthcare-interoperability-operations/)

This is finding a patient and getting their records, including records held elsewhere on the network. For a practice, it means a new patient's history can arrive before the appointment instead of by fax afterward.

- `GET /Patient` finds a patient by name or birthdate.
- `POST /Patient` creates a new patient record.
- `GET /Patient/{id}/$everything` pulls every record for a patient, including federated ones from the network.
- `GET /DocumentReference` searches a patient's clinical documents.
- `GET /Binary/{id}` downloads the raw content of a document.

### [Computerised Provider Order Entry](https://apis.io/capabilities/computerised-provider-order-entry/)

Order entry is a clinician placing an order, here for a lab test or imaging, electronically instead of on paper. That removes handwriting errors and lets you track where every order stands.

- `POST /ServiceRequest` places a lab or imaging order, such as a blood test.
- `POST /RequestGroup` submits a diagnostic order that groups several tests under one parent.
- `GET /ServiceRequest` lists the lab and imaging orders placed for a patient, filterable by status.
- `GET /RequestGroup/{id}` shows which tests are in one order.

### [Diagnostic Results Management](https://apis.io/capabilities/diagnostic-results-management/)

Once an order is placed, the results have to come back and land in the right chart. See also [Diagnostic Services Management](https://apis.io/capabilities/diagnostic-services-management/), which covers the ordering side.

- `GET /DiagnosticReport` gets lab or radiology results for a patient, filterable by category or date.
- `GET /DiagnosticReport/{id}` reads a single result report.

### [Eligibility & Benefits Verification](https://apis.io/capabilities/eligibility-benefits-verification/)

Checking coverage up front avoids surprise bills for patients and denied claims for you.

- `GET /Coverage` finds a patient's insurance coverage, including across several payers.
- `GET /Coverage/{id}` reads one coverage record in full.

## Workflows that put it together

A workflow is a recipe of several calls made in order, written in a standard format called Arazzo so software can follow it. These are the Health Gorilla recipes I have mapped:

- [FHIR Lab Order](https://apis.io/arazzos/health-gorilla/health-gorilla-lab-order-workflow/) confirms what the server supports, finds the patient and places a lab order.
- [Lab Results Retrieval](https://apis.io/arazzos/health-gorilla/health-gorilla-results-retrieval-workflow/) finds a patient and pulls their lab reports and the individual results.
- [Patient Everything](https://apis.io/arazzos/health-gorilla/health-gorilla-patient-everything-workflow/) finds a patient and pulls their complete record.
- [Coverage Retrieval](https://apis.io/arazzos/health-gorilla/health-gorilla-coverage-workflow/) finds a patient and reads their insurance plan details.

## Ask for it in plain language

I also publish conversational overlays, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions the overlay connects to Health Gorilla operations:

- How do I order a blood test for a patient?
- How do I get lab or radiology results for a patient?
- How do I check a patient's insurance coverage?
- How do I pull every record for a patient, including federated ones?
- How do I find a patient by name or birthdate?

You can see one in the [Health Gorilla Coverage API phrasing overlay](https://apis.io/overlays/health-gorilla/health-gorilla-coverage-api-phrasing-overlay/).

## Getting started

Health Gorilla is a hosted service with self-serve signup and a free tier; see the [pricing section of the APIs.io profile](https://apis.io/providers/health-gorilla/#pricing) for what I have on cost. Its developer documentation covers the [FHIR R4 API](https://developer.healthgorilla.com/reference/r4-overview), [federated FHIR](https://developer.healthgorilla.com/docs/federated-fhir), the [diagnostic network](https://developer.healthgorilla.com/docs/diagnostic-network) and [OAuth 2.0 authentication](https://developer.healthgorilla.com/reference/oauth-20-authentication). The [APIs.io profile](https://apis.io/providers/health-gorilla/) lists everything, including the [Patient API](https://apis.io/apis/health-gorilla/health-gorilla-patient-api/), the [ServiceRequest API](https://apis.io/apis/health-gorilla/health-gorilla-servicerequest-api/), the [DiagnosticReport API](https://apis.io/apis/health-gorilla/health-gorilla-diagnosticreport-api/) and the [Coverage API](https://apis.io/apis/health-gorilla/health-gorilla-coverage-api/). If your staff spend their mornings chasing results, start with the lab order and results workflows.
