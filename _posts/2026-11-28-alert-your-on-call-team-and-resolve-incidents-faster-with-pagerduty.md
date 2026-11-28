---
published: true
layout: post
title: 'Alert Your On-Call Team And Resolve Incidents Faster With PagerDuty'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/alert-your-on-call-team-and-resolve-incidents-faster-with-pagerduty.png
date: 2026-11-28 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - PagerDuty
  - Incident Response Management
  - IT Operations Management
  - Observability Management
  - Incident Management
  - DevOps
---

When your website goes down at two in the morning, the question is not whether something broke. It is whether the right person finds out quickly, knows what changed, and can tell customers what is going on. Most businesses that run software online end up needing a way to wake the right person up, keep track of the problem until it is fixed, and learn from it afterwards. PagerDuty does that work, and it offers an API for it. An API is a way for your own software, your monitoring tools, or an AI assistant acting for you, to ask PagerDuty to do something directly, without anyone clicking through a dashboard. I keep a profile of PagerDuty on [APIs.io](https://apis.io/providers/pagerduty/), and this is what it lets you get done.

## What PagerDuty does

PagerDuty describes itself as a digital operations management platform that helps teams detect problems and resolve incidents with automated alerting, on-call management, and incident response workflows. In plain terms, it sits between the tools that notice something is wrong and the people who have to fix it. An "incident" is PagerDuty's word for a problem someone needs to deal with, and "on-call" means the person whose turn it is to respond. You can read more on the [PagerDuty website](https://www.pagerduty.com/).

## What you can get done

### [Incident response management](https://apis.io/capabilities/incident-response-management/)

This is the heart of it: open a problem, follow it, and close it, while making sure the right people are told in the right order. An "escalation policy" is the rule for who gets alerted first, and who gets alerted next if nobody answers.

- `POST /incidents` opens a new incident.
- `GET /incidents` lists the incidents you have open or have had.
- `PUT /incidents/{id}` updates one, for example to acknowledge or resolve it.
- `GET /incidents/{id}/alerts` shows the alerts that rolled up into an incident.
- `GET /escalation_policies` lists who gets alerted and in what order.

### [Observability management](https://apis.io/capabilities/observability-management/)

Most outages follow a change: a new release, a configuration tweak. PagerDuty lets you send those changes in as "change events," so when something breaks, responders can see what happened just before.

- `POST /change_events` records a change, such as a code deploy.
- `GET /change_events` lists recent changes.
- `GET /incidents/{id}/related_change_events` shows the changes that may be connected to an incident.
- `GET /services/{id}/change_events` lists changes for one of your services.

### [IT operations management](https://apis.io/capabilities/it-operations-management/)

Some fixes are routine, like restarting a server or clearing a queue. Automation actions let PagerDuty run those jobs for you, so a responder can press one button, or software can do it with no one pressing anything.

- `POST /automation_actions/actions` sets up a new automated action.
- `GET /automation_actions/actions` lists the actions you have.
- `POST /automation_actions/actions/{id}/invocations` runs one.

### [SaaS platform operations management](https://apis.io/capabilities/saas-platform-operations-management/)

After the fire is out, you want to know how often things break, how fast your teams respond, and which services cause the most trouble. These calls return summarized incident data for reporting.

- `POST /analytics/metrics/incidents/all` returns aggregated data across all incidents.
- `POST /analytics/metrics/incidents/services` breaks it down by service.
- `POST /analytics/metrics/incidents/teams` breaks it down by team.

### [Trust portal and public disclosure](https://apis.io/capabilities/trust-portal-public-disclosure/)

Customers want to know what is going on during an outage. PagerDuty status pages are where you tell them, and the API lets you read what those pages show.

- `GET /status_pages` lists your status pages.
- `GET /status_pages/{id}/impacts` lists the impact levels a page reports.
- `GET /status_pages/{id}/services` lists the services a page covers.

PagerDuty can also tell your other systems when something happens, through [webhook subscriptions](https://apis.io/capabilities/webhook-event-subscription-management/). A webhook is a message PagerDuty sends to your software the moment an event occurs, instead of your software having to keep asking. `POST /webhook_subscriptions` sets one up, and `GET /webhook_subscriptions` lists the ones you have.

## Getting started

PagerDuty is freemium with self-serve signup, so you can create an account and start without talking to sales. For what the plans cost, see the [Pricing section of the PagerDuty profile](https://apis.io/providers/pagerduty/#pricing), which lists a Free plan at $0. The [API reference](https://developer.pagerduty.com/api-reference/) covers every call, the [Events API overview](https://developer.pagerduty.com/docs/events-api-v2/overview/) explains how monitoring tools send alerts in, and the [authentication guide](https://developer.pagerduty.com/docs/authentication) explains how to get keys.

On APIs.io you can browse the [PagerDuty profile](https://apis.io/providers/pagerduty/) along with individual APIs such as the [Events API](https://apis.io/apis/pagerduty/pagerduty-events-api/), the [Escalation Policies API](https://apis.io/apis/pagerduty/pagerduty-escalation-policies-api/), the [Change Events API](https://apis.io/apis/pagerduty/pagerduty-change-events-api/) and the [Analytics API](https://apis.io/apis/pagerduty/pagerduty-analytics-api/).

If your team learns about outages from customers before anyone else, start by connecting one monitoring tool to the Events API and let PagerDuty do the waking up.
