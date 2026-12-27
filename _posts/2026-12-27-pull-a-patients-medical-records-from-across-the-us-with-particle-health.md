---
published: true
layout: post
title: "Pull A Patient's Medical Records From Across The US With Particle Health"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-a-patients-medical-records-from-across-the-us-with-particle-health.png
date: 2026-12-27 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Particle Health
  - Healthcare Interoperability Operations
  - Health Information Management
  - Healthcare
  - Medical Records
---
If you run a clinic, a care coordination team, or a digital health product, you know the frustration. A new patient arrives and their history is scattered across hospitals, specialists and pharmacies you have never worked with. Faxing for records takes days. [Particle Health](https://apis.io/providers/particle-health/) pulls a patient's records from across the US healthcare system and hands them back in one place, through an API, so your software, or an AI assistant, can request the history and work with it.

An API is a way for one piece of software to ask another to do a job. You do not need to build one to see what it makes possible.

## What Particle Health does

Particle Health is a healthcare data interoperability platform. Interoperability means different health systems being able to share data with each other. Particle connects to the nationwide health information exchange networks Carequality, CommonWell and eHealth Exchange, to TEFCA partners, to state exchanges, and to Surescripts for pharmacy data. It returns patient demographics, clinical data and documents in formats including FHIR (the modern standard for health data), C-CDA (a common clinical document format) and a flattened format, and it can give you just what changed since your last request. Particle also offers AI summaries, real-time encounter alerts and patient journey tracking. More on the [Particle Health website](https://particlehealth.com/).

## What you can get done

### [Health Information Management](https://apis.io/capabilities/health-information-management/)

Before you can pull records, you register who the patient is. This is the patient roster for your project, plus a way to send documents like discharge summaries back into the network.

- `POST /api/v2/patients` registers a patient's demographics and returns a patient ID.
- `POST /api/v2/patients/search` finds a patient by name, birth date and other identifiers.
- `GET /api/v2/patients` lists the patients registered to your project.
- `DELETE /api/v2/patients/{id}` removes a patient from your project.
- `POST /api/v1/documents` uploads a discharge summary or clinical document.

### [Healthcare Interoperability Operations](https://apis.io/capabilities/healthcare-interoperability-operations/)

This is the records retrieval itself. You ask the networks for everything on a patient, wait for the search to finish, then download the results, or just the changes since last time so you are not reprocessing the whole chart.

- `GET /r4/Patient/{patient_id}/$everything` gets every FHIR resource for a patient.
- `GET /r4/Patient/{patient_id}/query` checks whether the records search has finished.
- `GET /api/v2/patients/{particle_patient_id}/ccda` downloads a patient's clinical summary documents.
- `GET /deltas/r4/Patient/{particle_patient_id}/$everything` gets only what changed since your last sync.

## Workflows that put it together

A workflow is a recipe of several API calls made in order to finish a whole job. We describe these in Arazzo, an open format for writing those recipes down.

- [National Patient Record Retrieval](https://apis.io/arazzos/particle-health/particle-health-patient-record-retrieval-workflow/) registers a patient, queries the national networks, waits, then collects the combined record.
- [FHIR R4 Resource Query](https://apis.io/arazzos/particle-health/particle-health-fhir-r4-resource-query-workflow/) creates a FHIR patient, runs a query and reads individual resources.
- [ADT Event Subscription](https://apis.io/arazzos/particle-health/particle-health-adt-subscription-workflow/) subscribes to admission, discharge and transfer alerts for a patient.
- [Network Provider Discovery](https://apis.io/arazzos/particle-health/particle-health-network-provider-discovery-workflow/) finds which providers and organizations hold records for a patient.
- [Clinical Document Exchange](https://apis.io/arazzos/particle-health/particle-health-clinical-document-exchange-workflow/) submits a document to the network and lists what is on file.

## Ask for it in plain language

Our conversational phrasing overlays map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they connect to Particle Health's API:

- "How do I register a new patient's demographics and get a Patient ID?"
- "How do I find a patient by name and birth date?"
- "Has the query for a patient's records finished yet?"
- "Can I download a patient's clinical summary documents as a zip?"
- "How do I get only the FHIR resources that changed for a patient since my last sync?"

See one in the [Authentication phrasing overlay](https://apis.io/overlays/particle-health/particle-health-authentication-api-phrasing-overlay/).

## Getting started

Particle Health is freemium with self-serve signup. The [pricing section of the APIs.io profile](https://apis.io/providers/particle-health/#pricing) shows what we found. Start with the [Particle docs](https://docs.particlehealth.com/) and the [authentication and keys guide](https://docs.particlehealth.com/docs/auth-and-keys). Then browse the [Particle Health profile on APIs.io](https://apis.io/providers/particle-health/), including the [Patients API](https://apis.io/apis/particle-health/particle-health-patients-api/), the [FHIR API](https://apis.io/apis/particle-health/particle-health-fhir-api/) and the [Deltas API](https://apis.io/apis/particle-health/particle-health-deltas-api/).

If records requests are slowing your intake, try the National Patient Record Retrieval workflow on a test patient first.
