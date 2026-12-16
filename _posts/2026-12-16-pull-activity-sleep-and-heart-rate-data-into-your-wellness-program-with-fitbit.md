---
published: true
layout: post
title: 'Pull Activity, Sleep And Heart Rate Data Into Your Wellness Program With Fitbit'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-activity-sleep-and-heart-rate-data-into-your-wellness-program-with-fitbit.png
date: 2026-12-16 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Fitbit
  - Consumer Health, Fitness & Nutrition
  - Nutrition & Food Data
  - Health
  - Wellness
---

If you run a coaching business, a corporate wellness challenge, a physical therapy practice or a fitness app, your clients are already wearing the data you need on their wrists. The job is getting their steps, workouts, sleep and heart rate out of their tracker and into your program, with their permission, without asking them to screenshot it every week. [Fitbit](https://apis.io/providers/fitbit/) offers that through its Web API. An API is a way for software to fetch or update information on your behalf, so your app, your spreadsheet automation, or an AI assistant can read a client's activity directly.

## What Fitbit does

[Fitbit](https://fitbit.com) is a wearable health and fitness platform: trackers, smartwatches and smart scales, plus a companion app and cloud data services. It was founded in 2007 and acquired by Google in January 2021, and it now sits in Google's hardware portfolio alongside the Pixel Watch.

The Fitbit Web API exposes activity, exercise, heart rate (including intraday readings and heart rate variability), sleep with stage breakdowns, body and weight, nutrition and water, devices, friends and leaderboards, and advanced sensor metrics such as SpO2, breathing rate, skin temperature, ECG and Cardio Fitness Score. A webhook subscription system can tell your software when a user's device syncs, so you are not constantly asking for updates.

One thing to plan around: Fitbit's own description says the legacy Fitbit Web API is scheduled for deprecation in September 2026, and that new and migrated integrations should target the successor Google Health API. If you are starting fresh, read both before you build.

## What you can get done

### [Consumer Health, Fitness & Nutrition](https://apis.io/capabilities/consumer-health-fitness-nutrition/)

This is the core of it: reading and recording a person's own activity. For a wellness program, that means you can see who hit their goals, log a workout someone did without their tracker, and clean up mistakes. APIs.io counts 48 operations behind this capability for Fitbit.

- `GET /1/user/{user-id}/activities/date/{date}.json` returns a summary of everything a person did on one day.
- `GET /1/user/{user-id}/activities/active-zone-minutes/date/{date}/{period}.json` returns Active Zone Minutes, Fitbit's measure of time spent at a meaningful heart rate, for a date and period.
- `GET /1/user/{user-id}/activities/goals/{period}.json` reads a person's daily or weekly goals.
- `POST /1/user/{user-id}/activities.json` logs a workout done outside the app, with a start time and duration.
- `DELETE /1/user/{user-id}/activities/{activity-log-id}.json` removes an entry logged by mistake.

### [Nutrition & Food Data](https://apis.io/capabilities/nutrition-food-data/)

If your program includes eating habits, Fitbit's food database lets your software look items up so clients log meals against real entries instead of free text.

- `GET /1/foods/search.json` searches the Fitbit food database by name.

## Ask for it in plain language

We publish 3 conversational overlays for Fitbit on APIs.io. They map everyday questions to the call that answers them, so an AI assistant knows which operation to use. These are the kinds of things you can ask:

- "How many active zone minutes did I get on a given day?"
- "Which workouts have I logged this week?"
- "What are my current daily step and active zone minute goals?"
- "How do I add a workout I did outside the Fitbit app?"
- "Can I search the food database for a specific item?"

The [Fitbit User API phrasing overlay](https://apis.io/overlays/fitbit/fitbit-user-api-phrasing-overlay/) shows the full mapping.

## Getting started

Fitbit is a hosted service you call, and you can sign yourself up and start without paying; our [pricing section](https://apis.io/providers/fitbit/#pricing) gathers what we know. Every user signs in and grants your app permission using OAuth 2.0, and the default quota is 150 requests per hour per authorized user per app, which is plenty for a daily sync. The documentation is organized by data type: [User](https://dev.fitbit.com/build/reference/web-api/user/), [Activity](https://dev.fitbit.com/build/reference/web-api/activity/) and [Active Zone Minutes](https://dev.fitbit.com/build/reference/web-api/active-zone-minutes-timeseries/). On APIs.io, start with the [Fitbit profile](https://apis.io/providers/fitbit/), then the [User API](https://apis.io/apis/fitbit/fitbit-user-api/), [Foods API](https://apis.io/apis/fitbit/fitbit-foods-api/) and [OAuth2 API](https://apis.io/apis/fitbit/fitbit-oauth2-api/).

Start with the daily activity summary for one willing client, and check the Google Health API path before you commit to the build.
