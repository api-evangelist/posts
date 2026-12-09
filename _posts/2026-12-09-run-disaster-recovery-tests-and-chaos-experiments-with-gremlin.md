---
published: true
layout: post
title: 'Run Disaster Recovery Tests And Chaos Experiments With Gremlin'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/run-disaster-recovery-tests-and-chaos-experiments-with-gremlin.png
date: 2026-12-09 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Gremlin
  - Disaster Recovery & Resilience
  - Observability Management
  - Capacity & Performance Management
  - Chaos Engineering
  - Reliability
---

If your business runs on software, the question you eventually have to answer is what happens when part of it breaks. Does the checkout keep working when a database slows down? Does the app recover when a server disappears? Most teams find out during a real outage, which is the most expensive way to learn. Gremlin lets you find out on purpose, in a controlled way, and it does it through an API, which means your own software, your deployment pipeline, or an AI assistant can schedule and run those tests for you. You can see everything I have catalogued about them on [their APIs.io profile](https://apis.io/providers/gremlin/).

## What Gremlin does

[Gremlin](https://www.gremlin.com/) is a chaos engineering platform. Chaos engineering sounds dramatic, but the idea is simple: you deliberately inject a small, controlled failure into your systems, watch what happens, and fix the weak spots before a real failure finds them. Gremlin provides the tools to simulate infrastructure failures, network issues and resource exhaustion, and to measure how your services hold up when they occur.

## What you can get done

### [Disaster Recovery & Resilience](https://apis.io/capabilities/disaster-recovery-resilience/)

This is the heart of Gremlin. You can plan a disaster recovery test, run it against your services, mark it complete and get a report you can hand to leadership or an auditor. Gremlin also supports GameDays, which are planned team exercises where you rehearse an incident together rather than discovering it at two in the morning.

- `POST /disaster-recovery-tests` creates a disaster recovery test for your company.
- `GET /disaster-recovery-tests/active` shows every test currently in progress.
- `GET /disaster-recovery-tests/{identifier}` pulls up a single test, along with the services it covers.
- `POST /disaster-recovery-tests/{identifier}/complete` marks a test finished and generates its report.
- `POST /gamedays` creates a new GameDay plan, and `GET /gamedays` lists the GameDays for a team.

### [Observability Management](https://apis.io/capabilities/observability-management/)

A failure experiment is only useful if you can see its effect. Gremlin's status checks probe your service endpoints while an experiment runs and evaluate what comes back, so a test can tell you whether customers would have noticed.

- `GET /status-checks` lists your status checks.
- `POST /status-checks` creates a new one.
- `GET /status-checks/{identifier}` retrieves a single status check.
- `PUT /status-checks/{identifier}` updates it.

### Capacity & Performance Management

Some weaknesses only show up under load. Gremlin's load generators drive traffic against your services during an experiment, so you can see how they behave when they are busy and something goes wrong at the same time.

- `POST /load-generator` creates a load generator.
- `GET /load-generator/{guid}` retrieves one.
- `PUT /load-generator/{guid}` updates it.
- `DELETE /load-generator/{guid}` removes it.

### [Service Reliability Engineering](https://apis.io/capabilities/service-reliability-engineering/)

When someone asks "how reliable is this service, really?", Gremlin can answer with a score rather than a hunch.

- `GET /reliability-management/services/{serviceId}` loads the details and reliability score for a service.
- `GET /policies/{serviceId}/reliability-report` gets the reliability report for that service, which is mapped under [SaaS Platform Operations Management](https://apis.io/capabilities/saas-platform-operations-management/).

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Breaking things on purpose is something you want tightly controlled. Gremlin lets you define custom roles so only the right people can run the right experiments.

- `GET /roles` returns all roles and privileges.
- `POST /roles` creates a custom role.
- `PATCH /roles/{roleId}` updates a custom role.
- `DELETE /roles/{roleId}` deletes one.

## Getting started

Gremlin is a paid, hosted service: you call their endpoint, they run the platform. They do not publish a list price on the plans I have on file, they ask you to get a quote, and you can see what I have gathered in the [pricing section of their APIs.io profile](https://apis.io/providers/gremlin/#pricing). Their [documentation](https://www.gremlin.com/docs) covers setup and the API in depth.

On APIs.io you can browse the [Gremlin profile](https://apis.io/providers/gremlin/) and go straight to individual APIs like the [Disaster Recovery Tests API](https://apis.io/apis/gremlin/gremlin-disaster-recovery-tests-api/), the [Attacks API](https://apis.io/apis/gremlin/gremlin-attacks-api/), the [Disaster Recovery Test Reports API](https://apis.io/apis/gremlin/gremlin-disaster-recovery-test-reports-api/) and the [Agents API](https://apis.io/apis/gremlin/gremlin-agents-api/).

If an outage has ever caught your team off guard, start by scheduling a single disaster recovery test against one service you care about and read the report it produces.
