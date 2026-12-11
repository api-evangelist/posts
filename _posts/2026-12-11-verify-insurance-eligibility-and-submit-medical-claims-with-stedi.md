---
published: true
layout: post
title: 'Verify Patient Insurance Eligibility And Submit Medical Claims With Stedi'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/verify-insurance-eligibility-and-submit-medical-claims-with-stedi.png
date: 2026-12-11 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Stedi
  - Eligibility & Benefits Verification
  - Claim Production & Submission
  - Cash Posting & Payer Reconciliation
  - Provider Enrolment Management
  - Healthcare
  - Revenue Cycle Management
---

If you run a practice, a billing service or a health tech product, you know the grind: checking whether a patient's insurance covers a visit before they arrive, getting claims to the insurance company, finding out what happened to them, and matching the payments that come back. Stedi handles that work, and it does it through an API, which means your software, or an AI assistant you trust, can check coverage and file claims instead of someone keying them into a payer portal. My profile of Stedi is on [APIs.io](https://apis.io/providers/stedi/).

## What Stedi does

Stedi is a healthcare clearinghouse, the go-between that passes claims and insurance checks from providers to insurance companies (payers). Stedi describes itself as API-first. Behind the scenes, healthcare runs on a decades-old file format called X12 EDI, with numbered transactions: 270/271 for eligibility, 837 for claims, 276/277 for claim status and 835 for remittance advice, the statement of what was paid. Stedi lets you work with those in modern JSON, offers SFTP and webhooks too, and has a sandbox for testing. You can read more on [Stedi's website](https://www.stedi.com).

## What you can get done

### Check a patient's coverage before the visit

The [Eligibility & Benefits Verification](https://apis.io/capabilities/eligibility-benefits-verification/) capability answers the question every front desk asks: is this patient covered, and for what? You can check one patient in real time or a whole day's schedule at once.

- `POST /change/medicalnetwork/eligibility/v3` checks one patient's coverage and benefits in real time.
- `POST /eligibility-manager/batch-eligibility` submits eligibility checks for a whole list of patients.
- `GET /eligibility-manager/batch/{batchId}` tells you whether a batch has finished.
- `GET /eligibility-manager/polling/batch-eligibility` collects the completed benefits responses.

### Send claims to the insurance company

The [Claim Production & Submission](https://apis.io/capabilities/claim-production-submission/) capability is how you get paid: sending the claim for a doctor's visit, a hospital stay or dental work to the payer.

- `POST /change/medicalnetwork/professionalclaims/v3/submission` submits a doctor's office claim as JSON.
- `POST /change/medicalnetwork/institutionalclaims/v1/submission` submits a hospital or facility claim as JSON.
- `POST /change/medicalnetwork/professionalclaims/v3/raw-x12-submission` sends a professional claim you already have in X12.
- `POST /dental-claims/raw-x12-submission` sends a dental claim already in X12.

### See what you were paid

The [Cash Posting & Payer Reconciliation](https://apis.io/capabilities/cash-posting-payer-reconciliation/) capability is about matching the money that arrives with the claims you sent, so nothing slips through.

- `GET /change/medicalnetwork/reports/v2/{transactionId}/835` shows what a payer paid and adjusted on your claims.
- `GET /electronic-remittance-advice/{transactionId}/pdf` gives you a printable PDF of that remittance.

### Get your providers enrolled with payers

The [Provider Enrolment Management](https://apis.io/capabilities/provider-enrolment-management/) capability handles the paperwork that lets a provider receive electronic remittances from a payer at all.

- `POST /enrollments` enrolls a provider with a payer.
- `GET /enrollments` lists enrollments and shows which are still in progress.
- `GET /enrollments/{enrollmentId}` returns the status of one enrollment request.
- `POST /enrollments/export` downloads your enrollment records as a spreadsheet.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to finish one bigger job. Stedi has 5 described on APIs.io:

- [Eligibility and Benefits Check](https://apis.io/arazzos/stedi/stedi-eligibility-check-workflow/) finds the right payer, then runs the coverage check and reads the answer.
- [Insurance Discovery](https://apis.io/arazzos/stedi/stedi-insurance-discovery-workflow/) searches for a patient's coverage when you do not know their insurer.
- [Professional Claim Lifecycle](https://apis.io/arazzos/stedi/stedi-professional-claim-lifecycle-workflow/) submits a claim, checks its status and retrieves the remittance.
- [Claim Status Inquiry](https://apis.io/arazzos/stedi/stedi-claim-status-inquiry-workflow/) asks a payer where a claim stands.
- [Provider Enrollment for ERA/EFT](https://apis.io/arazzos/stedi/stedi-provider-enrollment-workflow/) creates a provider, opens an enrollment, uploads the signed agreement and checks its status.

## Ask for it in plain language

We publish 24 conversational overlays for Stedi. Each maps plain questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they map:

- "How do I verify a patient's insurance coverage and benefits before an appointment?"
- "How do I run eligibility checks for a whole list of patients at once in Stedi?"
- "How do I submit a doctor's office claim to an insurance payer using JSON?"
- "How do I see what a payer paid and adjusted on my claims from an ERA?"
- "Which of my providers' payer enrollments are still in progress?"

See how one works in the [Batch Eligibility Check phrasing overlay](https://apis.io/overlays/stedi/stedi-batch-eligibility-check-api-phrasing-overlay/).

## Getting started

Stedi is a hosted service with self-serve signup. Pricing is pay as you go with no monthly minimum; see the [pricing section on its APIs.io profile](https://apis.io/providers/stedi/#pricing). Start with the [Stedi docs](https://www.stedi.com/docs) and the [healthcare API reference](https://www.stedi.com/docs/healthcare/api-reference). On APIs.io, look at the [Claim submission API](https://apis.io/apis/stedi/stedi-claim-submission-api/), the [Enrollments API](https://apis.io/apis/stedi/stedi-enrollments-api/) and the [Claim acknowledgments API](https://apis.io/apis/stedi/stedi-claim-acknowledgments-api/), all from the [Stedi profile](https://apis.io/providers/stedi/).

Run tomorrow's appointment list through a batch eligibility check in the sandbox and see how many surprises it catches.
