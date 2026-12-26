---
published: true
layout: post
title: 'Manage Users, Apps, Webhooks And Private AI On Your Own Server With Nextcloud'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-users-apps-webhooks-and-private-ai-on-your-own-server-with-nextcloud.png
date: 2026-12-26 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Nextcloud
  - Identity & Access Management
  - Model Inference
  - Webhook & Event Subscription Management
  - Collaboration
  - File Sharing
---

If your organization keeps its files, calendars and chat on its own servers rather than in a public cloud, you still have all the usual chores: adding and removing people, turning features on and off, getting alerted when something changes, and now, figuring out how to use AI without sending your documents to someone else. [Nextcloud](https://apis.io/providers/nextcloud/) exposes those chores through APIs, so your IT scripts, your other business systems, or an AI assistant can handle them for you against the server you already run.

## What Nextcloud does

Nextcloud is an open-source, self-hosted productivity platform. It offers file sync and share, collaboration, communication through Talk, Mail, Calendar and Contacts, and office documents through Nextcloud Office, pitched as a privacy-focused alternative to public cloud suites. It runs in private datacenters or on-premises. Its APIs include the OCS REST APIs, WebDAV for files and folders, CalDAV and CardDAV for calendars and contacts, and an OpenAPI-described surface for apps and integrations. More at [nextcloud.com](https://nextcloud.com).

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Onboarding and offboarding people is where most self-hosted setups lose time. These calls let your HR system or a script keep Nextcloud accounts in step with who actually works for you, and delegate group administration to the right people.

- `GET /ocs/v2.php/cloud/users` gets a list of users.
- `GET /ocs/v2.php/cloud/users/recent` lists users sorted by when they last logged in, handy for spotting dormant accounts.
- `POST /ocs/v2.php/cloud/users/{userId}/subadmins` makes a user a subadmin, someone who can manage a group without being a full administrator.
- `GET /ocs/v2.php/cloud/users/{userId}/subadmins` shows which groups a user administers.
- `DELETE /ocs/v2.php/cloud/users/{userId}/subadmins` takes that role away.

### [Model Inference](https://apis.io/capabilities/model-inference/)

Model inference just means asking an AI model to do a piece of work. Nextcloud runs these as tasks on your own server, so you schedule the work, check on it, and collect the result.

- `GET /ocs/v2.php/taskprocessing/tasktypes` returns the kinds of AI tasks your server can run.
- `POST /ocs/v2.php/taskprocessing/schedule` schedules a task.
- `GET /ocs/v2.php/taskprocessing/task/{id}` gets a task with its status and result.
- `DELETE /ocs/v2.php/taskprocessing/task/{id}` deletes a task.

Related to this, the [Generative Media](https://apis.io/capabilities/generative-media/) capability turns a text prompt into an image: `POST /ocs/v2.php/text2image/schedule` schedules it and `GET /ocs/v2.php/text2image/task/{id}/image/{index}` downloads the result. And under [Language & Document Understanding](https://apis.io/capabilities/language-document-understanding/), `POST /ocs/v2.php/translation/translate` translates a piece of text, with `GET /ocs/v2.php/translation/languages` listing the languages available.

### [IT Application Management](https://apis.io/capabilities/it-application-management/)

Nextcloud is extended with apps. Managing which ones are on can be automated, which helps when you run more than one server and want them to match.

- `GET /ocs/v2.php/apps/appstore/api/v1/apps` gets all available apps.
- `GET /ocs/v2.php/apps/appstore/api/v1/apps/categories` gets the app categories.
- `POST /ocs/v2.php/apps/appstore/api/v1/apps/enable` enables an app.
- `POST /ocs/v2.php/apps/appstore/api/v1/apps/disable` disables one.
- `POST /ocs/v2.php/apps/appstore/api/v1/apps/uninstall` uninstalls one.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message Nextcloud sends to another system the moment something happens, so that system hears about it right away instead of polling. This is how you connect Nextcloud to your other tools.

- `POST /ocs/v2.php/apps/webhook_listeners/api/v1/webhooks` registers a new webhook.
- `GET /ocs/v2.php/apps/webhook_listeners/api/v1/webhooks` lists the registered webhooks.
- `GET /ocs/v2.php/apps/webhook_listeners/api/v1/webhooks/{id}` gets details on one.
- `POST /ocs/v2.php/apps/webhook_listeners/api/v1/webhooks/{id}` updates a registration.
- `DELETE /ocs/v2.php/apps/webhook_listeners/api/v1/webhooks/{id}` removes it.

### [Weather & Environment](https://apis.io/capabilities/weather-environment/)

A smaller one, but it shows how far the API reaches: the weather status app shows a forecast on each user's dashboard.

- `GET /ocs/v2.php/apps/weather_status/api/v1/forecast` gets the forecast for the current location.
- `PUT /ocs/v2.php/apps/weather_status/api/v1/location` sets an address or coordinates as the weather location.
- `GET /ocs/v2.php/apps/weather_status/api/v1/location` reads the stored location.

## Getting started

Nextcloud is paid for business use; the [pricing section on APIs.io](https://apis.io/providers/nextcloud/#pricing) lists the plans, where the Standard plan is listed as starting at 100 users for 71.29€/user/year. Start with the [OCS API overview](https://docs.nextcloud.com/server/latest/developer_manual/client_apis/OCS/ocs-api-overview.html) for the REST calls above and the [WebDAV documentation](https://docs.nextcloud.com/server/latest/developer_manual/client_apis/WebDAV/index.html) for working with files and folders. The [APIs.io profile](https://apis.io/providers/nextcloud/) lists every API, including the [OCS API](https://apis.io/apis/nextcloud/ocs-api/), the [WebDAV API](https://apis.io/apis/nextcloud/webdav-api/) and the [Users API](https://apis.io/apis/nextcloud/nextcloud-users-api/). If keeping accounts in step with your staff list is the chore that hurts, script the users calls first.
