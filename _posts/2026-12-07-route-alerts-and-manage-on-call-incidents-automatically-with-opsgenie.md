---
published: true
layout: post
title: 'Route Alerts And Manage On-Call Incidents Automatically With OpsGenie'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/route-alerts-and-manage-on-call-incidents-automatically-with-opsgenie.png
date: 2026-12-07 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - OpsGenie
  - Incident Response Management
  - Observability Management
  - Incident Management
  - On-Call
---

When something breaks in your business systems, the questions are always the same: who is on call right now, did they get the alert, and has anyone actually picked it up? If the answer lives in a group chat and someone's memory, problems sit unanswered. OpsGenie handles alerting and on-call through an API, a doorway your monitoring tools, your support desk or an AI assistant can call to raise, route and close incidents without anyone copying and pasting. I keep the details on the [OpsGenie profile on APIs.io](https://apis.io/providers/opsgenie/).

## What OpsGenie does

OpsGenie is an incident management and alerting platform, now part of Atlassian. It helps operations teams manage on-call schedules, route alerts to the right person and coordinate the response when something goes wrong. Its developer platform offers REST APIs for alerts, incidents, teams, schedules, escalations, integrations, heartbeats, services, notification rules, accounts and maintenance windows. More on the [OpsGenie website](https://www.atlassian.com/software/opsgenie).

## What you can get done

### [Incident Response Management](https://apis.io/capabilities/incident-response-management/)

An alert is a signal that something needs attention; an incident is the bigger event your team is working to fix. Through the API, any system you own can raise an alert the moment it notices trouble, OpsGenie decides who gets paged based on schedules and escalations, and the same API records when the incident is resolved and closed. That gives you a clean history of what happened and how long it took.

- `POST /v2/alerts` creates an alert.
- `GET /v2/alerts` lists alerts.
- `POST /v1/incidents/create` creates an incident.
- `GET /v1/incidents` lists incidents.
- `GET /v1/incidents/{identifier}` gets one incident.
- `POST /v1/incidents/{identifier}/resolve` marks an incident resolved.
- `POST /v1/incidents/{identifier}/close` closes it.

### [Observability Management](https://apis.io/capabilities/observability-management/)

Some failures are silent: a nightly job simply does not run, and nothing complains. A heartbeat flips that around. Your job checks in on a schedule, and if the check-in stops arriving, OpsGenie raises the alarm for you.

- `POST /v2/heartbeats` creates a heartbeat.
- `GET /v2/heartbeats` lists heartbeats.
- `GET /v2/heartbeats/{name}/ping` is the check-in your job sends.
- `PATCH /v2/heartbeats/{name}` updates a heartbeat.
- `DELETE /v2/heartbeats/{name}` deletes it.

## Beyond the capabilities

The profile holds more than these two capabilities. The [Schedules API](https://apis.io/apis/opsgenie/opsgenie-schedules-api/), [Rotations API](https://apis.io/apis/opsgenie/opsgenie-rotations-api/) and [Overrides API](https://apis.io/apis/opsgenie/opsgenie-overrides-api/) let you manage who is on call and swap shifts, the [On-Call API](https://apis.io/apis/opsgenie/opsgenie-on-call-api/) answers who is on call right now, and the [Maintenance API](https://apis.io/apis/opsgenie/opsgenie-maintenance-api/) quiets alerts during planned work.

## Getting started

Access is freemium with self-serve signup, and OpsGenie runs it as a hosted service you call. The [pricing section](https://apis.io/providers/opsgenie/#pricing) has what I have gathered on plans.

Read the [Alert API documentation](https://docs.opsgenie.com/docs/alert-api), the [Incident API documentation](https://docs.opsgenie.com/docs/incident-api) and the [User API documentation](https://docs.opsgenie.com/docs/user-api). On APIs.io, the [Alerts API](https://apis.io/apis/opsgenie/opsgenie-alerts-api/), [Incidents API](https://apis.io/apis/opsgenie/opsgenie-incidents-api/), [Escalations API](https://apis.io/apis/opsgenie/opsgenie-escalations-api/) and [Heartbeats API](https://apis.io/apis/opsgenie/opsgenie-heartbeats-api/) are where I would start.

Pick the one scheduled job your business would least like to fail silently, and give it a heartbeat this week.
