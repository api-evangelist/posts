---
published: true
layout: post
title: 'Speed Up And Protect Your Website At The Edge With Fastly'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/speed-up-and-protect-your-website-at-the-edge-with-fastly.png
date: 2026-12-24 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Fastly
  - Cybersecurity Management
  - Threat Detection & Response Management
  - Bot Protection & CAPTCHA
  - CDN
  - Security
---

Your website is slow for customers far from your servers, bots are hammering your login page, and every so often someone tries to knock the whole thing offline. You want pages served fast from close to your visitors, a firewall that blocks the bad traffic, and a way to see what is going on. [Fastly](https://apis.io/providers/fastly/) does all of that, and it exposes the controls through APIs, so your own software, your deployment pipeline, or an AI assistant can change settings, purge stale content and pull security reports without anyone logging into a dashboard.

## What Fastly does

Fastly is an edge cloud platform. "The edge" means a network of servers spread around the world, close to the people visiting your site, that handle requests before they ever reach your own servers. Fastly's platform covers a content delivery network (CDN, the part that caches and serves your pages quickly), edge compute, object storage, a web application firewall, DDoS protection, bot management, image optimization, video streaming and real-time messaging, plus an AI accelerator that caches answers from large language models. More on the [Fastly website](https://www.fastly.com/).

## What you can get done

### [Cybersecurity Management](https://apis.io/capabilities/cybersecurity-management/)

Keep attackers out of your applications. A web application firewall (WAF) inspects incoming requests and blocks the ones that look like attacks. Our catalog maps 40 operations here.

- `GET /waf/firewalls` lists the firewalls configured on your account.
- `POST /waf/firewalls` sets up a new firewall for a service.
- `GET /waf/firewalls/{firewall_id}/versions/{firewall_version_number}/active-rules` shows which rules are currently switched on.
- `POST /waf/firewalls/{firewall_id}/versions/{firewall_version_number}/active-rules` adds a rule to the active set.

### [Threat Detection & Response Management](https://apis.io/capabilities/threat-detection-response-management/)

Know when you were attacked and what stopped it. A DDoS attack floods a site with traffic to take it down.

- `GET /ddos-protection/v1/events` lists the DDoS attacks Fastly has protected you from.
- `GET /ddos-protection/v1/events/{event_id}` explains what happened in one event.
- `PATCH /ddos-protection/v1/rules/{rule_id}` turns a protection rule on or off.

### [Bot Protection & CAPTCHA](https://apis.io/capabilities/bot-protection-captcha/)

Separate real customers from automated scrapers and credential stuffers.

- `GET /enabled-products/v1/bot_management/services/{service_id}` checks whether Bot Management is on for a service.
- `PUT /enabled-products/v1/bot_management/services/{service_id}` turns it on.
- `DELETE /enabled-products/v1/bot_management/services/{service_id}` turns it off.

### [Observability Management](https://apis.io/capabilities/observability-management/)

See how your site is performing and what your logs say, in dashboards you design.

- `GET /observability/dashboards` lists your custom dashboards.
- `POST /observability/dashboards` creates a new one.
- `POST /observability/aggregations/logs` runs a summary query across your log data.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Control which of your staff can change what.

- `GET /roles` lists the roles in your account, and `GET /roles/{role_id}` shows what one allows.
- `POST /user-groups` creates a group to organize users.
- `POST /service-groups` groups several services together for access control.

## Workflows that put it together

A workflow is a recipe of several API calls made in order. Fastly changes follow a safe pattern: copy the live configuration, change the copy, then switch it on. Our Arazzo workflows capture that:

- [Add a Domain to a Service](https://apis.io/arazzos/fastly/fastly-add-domain-to-service-workflow/) clones the active version, adds your new domain, and activates it.
- [Add Cache Settings](https://apis.io/arazzos/fastly/fastly-add-cache-settings-workflow/) adds a rule for how long content is cached.
- [Add a Header Rule](https://apis.io/arazzos/fastly/fastly-add-header-rule-workflow/) changes response headers, such as security headers, across your site.
- [Bulk Purge Surrogate Keys](https://apis.io/arazzos/fastly/fastly-bulk-purge-surrogate-keys-workflow/) clears up to 256 groups of cached content in one request, so updated prices or articles show immediately.
- [Bulk Update ACL Entries](https://apis.io/arazzos/fastly/fastly-bulk-update-acl-entries-workflow/) updates an access control list, such as blocked IP addresses, in one batch.

## Ask for it in plain language

Our conversational phrasing overlays pair each operation with the kinds of questions a person might ask, so an AI assistant knows which call answers which question. For Fastly those include:

- "What DDoS attacks has Fastly protected me from?"
- "Is Bot Management turned on for my service?"
- "Which web application firewalls are configured on my account?"
- "How do I create a custom dashboard for my service?"
- "What permissions does a given IAM role grant?"

## Getting started

Fastly is a paid, hosted service; the [pricing section on APIs.io](https://apis.io/providers/fastly/#pricing) lists Full Site Delivery bandwidth with 100 GB free. Fastly's reference docs for [services](https://www.fastly.com/documentation/reference/api/services/), [purging](https://www.fastly.com/documentation/reference/api/purging/) and [logging](https://www.fastly.com/documentation/reference/api/logging/) are the place to start. The [APIs.io profile](https://apis.io/providers/fastly/) lists every API, including the [ACL API](https://apis.io/apis/fastly/fastly-acl-api/), [Alerts API](https://apis.io/apis/fastly/fastly-alerts-api/) and [Backend API](https://apis.io/apis/fastly/fastly-backend-api/). If you already use Fastly, the DDoS events call is a five-minute way to find out what it has been quietly doing for you.
