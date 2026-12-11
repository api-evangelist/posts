---
published: true
layout: post
title: 'Connect Wearables And Order At-Home Lab Tests For Your Patients With Junction'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/connect-wearables-and-order-at-home-lab-tests-with-junction.png
date: 2026-12-11 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Junction
  - Wearable & Health Data Sync
  - Laboratory Services Management
  - Diagnostic Results Management
  - Digital Health
  - Lab Testing
---

If you run a health, wellness or virtual-care business, two jobs keep coming up: getting the data from your patients' watches, rings and glucose monitors into one place, and getting their blood work ordered, collected and back to you without a pile of phone calls. Junction can do both, and it does them through an API, which means your software, or an AI assistant working for you, can connect a device or book a blood draw without anyone filling in a form by hand. My profile of Junction is on [APIs.io](https://apis.io/providers/junction-com/).

## What Junction does

Junction, which used to be called Vital, is a health-data platform. It gives digital-health, virtual-care, diagnostics, wellness and health-record builders one integration for wearable device data and lab testing across the United States. Junction says it connects to Apple HealthKit, Android Health Connect, Oura, Whoop, Garmin, Fitbit, Dexcom and many more, normalizing sleep, activity, heart rate, glucose and other readings into one shape. It also handles at-home test kits, at-home blood draws, walk-in lab collection and structured results. Junction describes its infrastructure as HIPAA-compliant with US and EU deployments. You can read more on [Junction's website](https://www.junction.com/).

## What you can get done

### Pull in data from your users' wearables

The [Wearable & Health Data Sync](https://apis.io/capabilities/wearable-health-data-sync/) capability connects a person's devices to your product and keeps their readings flowing. It means you can see the sleep, workouts and heart data your patients already collect, without building an integration for every device maker.

- `POST /v2/link/token` starts the connection flow so a user can link their device.
- `POST /v2/link/bulk_trigger_historical_pull` backfills past data for a batch of users at once.
- `POST /v2/link/bulk_pause` pauses syncing for many users' connections.
- `GET /v2/timeseries/sleep/{sleep_id}/stream` returns the detailed readings behind one night's sleep.
- `GET /v2/timeseries/workouts/{workout_id}/stream` returns the moment-by-moment data from one workout.

### Order lab tests and book blood draws

The [Laboratory Services Management](https://apis.io/capabilities/laboratory-services-management/) capability covers ordering lab work from start to finish: mailing a test kit, or sending a phlebotomist (the person who draws blood) to a patient's home.

- `GET /v3/lab_tests` lists the lab tests your team can order.
- `POST /v3/order/testkit` orders an at-home test kit for a user.
- `POST /v3/order/phlebotomy/appointment/availability` finds open at-home blood draw times near an address.
- `POST /v3/order/{order_id}/phlebotomy/appointment/book` books an at-home blood draw for an order.
- `GET /v3/orders` lists your lab orders, filtered by status and date.

### Get results back in a usable form

The [Diagnostic Results Management](https://apis.io/capabilities/diagnostic-results-management/) capability is about turning lab results into something your team and software can work with, including reading results out of lab reports patients upload.

- `POST /lab_report/v1/parser/job` uploads a lab report so its results can be extracted.
- `GET /lab_report/v1/parser/job/{job_id}` checks the parse job and returns what it found.
- `GET /v3/order_transaction/{transaction_id}/result` returns structured results for every order in a transaction.
- `GET /v3/order_transaction/{transaction_id}/result/pdf` downloads a printable PDF of those results.

### Ask questions across a person's health data

The [Consumer Health, Fitness & Nutrition](https://apis.io/capabilities/consumer-health-fitness-nutrition/) capability lets you summarize a user's collected data over a period of time, or set up a query that keeps running as new data arrives.

- `POST /aggregate/v1/user/{user_id}/query` runs a custom summary over one user's health data.
- `GET /aggregate/v1/user/{user_id}/continuous_query/{query_id_or_slug}/result_table` reads the latest output of a continuous query.
- `GET /aggregate/v1/user/{user_id}/continuous_query/{query_id_or_slug}/task_history` shows when that query last ran and whether it worked.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to finish one bigger job. Junction has 10 described on APIs.io, including:

- [Schedule an At-Home Phlebotomy Draw](https://apis.io/arazzos/junction-com/junction-com-at-home-phlebotomy-booking-workflow/) confirms coverage for an address, places the order, finds a slot and books it.
- [Await Lab Order Completion and Retrieve Results](https://apis.io/arazzos/junction-com/junction-com-await-order-results-workflow/) waits for an order to finish, then pulls its results.
- [Onboard a User and Connect a Wearable](https://apis.io/arazzos/junction-com/junction-com-onboard-user-connect-wearable-workflow/) creates a user and shows them the devices they can connect.
- [Cancel a Lab Order and Send the User a Portal Link](https://apis.io/arazzos/junction-com/junction-com-cancel-order-notify-portal-workflow/) cancels an order and gives the patient a link to see it.
- [Browse Lab Tests and Inspect Markers](https://apis.io/arazzos/junction-com/junction-com-browse-lab-tests-markers-workflow/) lists your tests and the biomarkers each one measures.

## Ask for it in plain language

We publish 17 conversational overlays for Junction. Each maps plain questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they map:

- "What at-home blood draw time slots are open near a patient's address?"
- "Can I move a booked at-home blood draw to another time?"
- "What lab tests can my team order?"
- "Can I download a PDF of an order transaction's results?"
- "Can I trigger a historical backfill for a batch of users at once?"

You can look at the [Aggregate API phrasing overlay](https://apis.io/overlays/junction-com/junction-com-aggregate-api-phrasing-overlay/) to see how it works.

## Getting started

Junction is a paid, hosted service: your software calls their endpoints. Plans start with Launch at $300/mo; the full picture is in the [pricing section on its APIs.io profile](https://apis.io/providers/junction-com/#pricing). Read the [Junction API details](https://docs.junction.com/api-details/junction-api), the [Management API](https://docs.junction.com/api-details/junction-management-api) and the [wearable providers introduction](https://docs.junction.com/wearables/providers/introduction). On APIs.io, start with the [Link API](https://apis.io/apis/junction-com/junction-com-link-api/), the [Order API](https://apis.io/apis/junction-com/junction-com-order-api/) and the [Lab Tests API](https://apis.io/apis/junction-com/junction-com-lab-tests-api/), all from the [Junction profile](https://apis.io/providers/junction-com/).

If your care team spends hours chasing devices and lab orders, pick the at-home blood draw workflow and try it with one patient first.
