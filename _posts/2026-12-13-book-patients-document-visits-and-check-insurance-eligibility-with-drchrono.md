---
published: true
layout: post
title: 'Book Patients, Document Visits And Check Insurance Eligibility With drchrono'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/book-patients-document-visits-and-check-insurance-eligibility-with-drchrono.png
date: 2026-12-13 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - drchrono
  - Clinical Documentation Management
  - Healthcare Revenue Cycle Management
  - Healthcare
  - Practice Management
---

If you run or support an independent medical practice, the day is a chain of small jobs that all have to land in the same system: get the patient registered, get them on the schedule, check their insurance before they arrive, write up the visit, and make sure the claim goes out with the right notes on it. When any of those steps lives in a separate tool, somebody ends up retyping it. drchrono is the system many practices use to hold all of it, and it offers an API, which means your intake form, your billing service or an AI assistant can do those steps for you instead of a person re-keying them. Everything I have catalogued about drchrono is on [their APIs.io profile](https://apis.io/providers/drchrono/).

## What drchrono does

[drchrono](https://www.drchrono.com) is an all-in-one EHR, practice management and medical billing platform for independent US medical practices, and it is part of EverCommerce's EverHealth portfolio. An EHR, electronic health record, is the digital version of the patient chart. drchrono publishes two separate API surfaces. The first is its own REST API, the one with the scheduling, clinical, prescribing, lab, messaging and billing functions a practice runs on, plus webhooks that notify your software when something changes. The second is a read-only, ONC-certified SMART on FHIR server. FHIR is the healthcare standard for exchanging records, and that second surface is how other systems pull a patient's data in a standard shape. The two do not share tokens or identifiers, so plan for them separately.

## What you can get done

### Document visits and keep the clinical record straight

[Clinical Documentation Management](https://apis.io/capabilities/clinical-documentation-management/) is the bulk of what drchrono exposes. The outcome is a chart and paperwork trail that stays complete without anyone chasing it: notes for billing, signed consent forms tied to the right appointment, and the clinical details from the visit.

- `POST /api/claim_billing_notes` adds a note for the billing team to a visit's claim.
- `GET /api/claim_billing_notes` lists the billing notes attached to claims.
- `POST /api/signed_consent_forms` records that a patient signed a consent form for an appointment.
- `PATCH /api/signed_consent_forms` updates a consent record, for example to archive it or move it to a different appointment.
- `GET /api/signed_consent_forms` lists the consent forms a patient has already signed.

### Get paid with less back and forth

[Healthcare Revenue Cycle Management](https://apis.io/capabilities/healthcare-revenue-cycle-management/) covers the money side: everything between booking a visit and getting reimbursed for it. The business outcome is fewer denied claims and fewer surprises at the front desk, because insurance is checked and charges are visible before anything goes out.

- `GET /api/eligibility_checks` lists the insurance eligibility checks that have been run for a patient or appointment.
- `GET /api/patient_authorizations` lists the prior authorizations on file for a patient.
- `GET /api/day_sheet_charges` pulls the charges posted between two dates, the daysheet, filterable by office or exam room.
- `POST /api/line_items_list` requests billing line items in bulk for a service date range.
- `GET /api/custom_insurance_plan_names/{id}` looks up one of the practice's custom insurance plan names.

## Workflows that put it together

A workflow is a recipe of several calls in order, written down in the Arazzo format so software can follow it step by step. drchrono's include:

- [Patient Registration (Upsert)](https://apis.io/arazzos/drchrono/drchrono-patient-registration-workflow/): search for a patient by name, update the record if it exists, otherwise create it, so you never end up with duplicates.
- [Appointment Scheduling](https://apis.io/arazzos/drchrono/drchrono-appointment-scheduling-workflow/): read the patient, book the appointment, then read it back to confirm.
- [Clinical Documentation](https://apis.io/arazzos/drchrono/drchrono-clinical-documentation-workflow/): record a problem, a medication and a clinical note for a visit.
- [Eligibility and Billing](https://apis.io/arazzos/drchrono/drchrono-eligibility-and-billing-workflow/): check insurance eligibility, review day sheet charges, and add a claim billing note.
- [Chart Export](https://apis.io/arazzos/drchrono/drchrono-chart-export-workflow/): read the patient, list problems and medications, and export a C-CDA document, the standard summary-of-care file.

## Ask for it in plain language

We have written a conversational overlay for drchrono that maps everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions it covers:

- Which insurance eligibility checks have been run for a patient?
- Which prior authorizations are on file for a patient?
- What charges did we post between two dates on the daysheet?
- How do I record that a patient signed a consent form for an appointment?
- Can I attach a note for the billing team to a visit's claim?

You can see one of them in full on [the Availability API phrasing overlay](https://apis.io/overlays/drchrono/drchrono-availability-api-phrasing-overlay/).

## Getting started

drchrono is a paid hosted service with self-serve signup; the plan I have on file is quote-based, and the details are in [the Pricing section of their APIs.io profile](https://apis.io/providers/drchrono/#pricing). Access to the REST API uses OAuth, starting at [the authorization endpoint](https://app.drchrono.com/o/authorize/). Read [the REST API documentation](https://app.drchrono.com/api-docs/) for the practice-facing functions and [the FHIR API documentation](https://drchrono-fhirpresentation.everhealthsoftware.com/drchrono/498711/r4/Home/ApiDocumentation) for the standards-based records exchange. On APIs.io, browse [the Clinical API](https://apis.io/apis/drchrono/drchrono-clinical-api/), [the Billing API](https://apis.io/apis/drchrono/drchrono-billing-api/) and [the Practice Management API](https://apis.io/apis/drchrono/drchrono-practice-management-api/), or start from [the drchrono profile](https://apis.io/providers/drchrono/).

If your practice already runs on drchrono, pick the one job your staff retypes most often and start with the workflow that covers it.
