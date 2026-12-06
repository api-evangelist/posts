---
published: true
layout: post
title: 'Manage Data Pipelines, Datasets And User Access With Talend'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-data-pipelines-datasets-and-user-access-with-talend.png
date: 2026-12-06 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Talend
  - Information & Data Management
  - Identity & Access Management
  - IT Infrastructure Management
  - Data Integration
  - ETL
---

If your business runs on data spread across a CRM, a warehouse, spreadsheets and a dozen cloud apps, someone has to move it, clean it and decide who gets to see it. Doing that by hand does not scale, and doing it in a console only works until the person who knows the console goes on vacation. Talend handles that work and exposes it through APIs, doorways that your own scripts, your IT tooling or an AI assistant can call. I keep the details on the [Talend profile on APIs.io](https://apis.io/providers/talend/).

## What Talend does

Talend, now part of Qlik, provides data integration, data quality and API management through cloud-native APIs. That covers ETL, which stands for extract, transform and load, the job of pulling data out of one system, reshaping it and putting it into another. The Qlik Talend Cloud platform exposes REST APIs for orchestrating tasks and plans, running data integration jobs, managing remote engines, configuring connections, monitoring execution history and administering identities, workspaces and environments. More on the [Talend website](https://www.talend.com/).

## What you can get done

### [Information & Data Management](https://apis.io/capabilities/information-data-management/)

This is about knowing what data you have and whether it can be trusted. Datasets can be listed, certified and tagged, and crawlers scan your connections to find data in the first place.

- `GET /datasets` gets the list of datasets.
- `GET /datasets/{datasetId}` gets one dataset.
- `PUT /datasets/{datasetId}/certification` sets whether a dataset is certified as trustworthy.
- `PUT /datasets/{datasetId}/attributes/{id}` sets a custom attribute, such as an owner or a sensitivity label.
- `POST /connections/crawlers` creates a crawler that discovers data behind a connection.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Who can do what. Talend supports SCIM, a standard that lets your company directory create and remove users automatically, so a new hire gets access on day one and a leaver loses it the same day.

- `GET /scim/v2/Users` gets users.
- `POST /scim/v2/Users` creates a user.
- `POST /scim/v2/Groups` creates a group.
- `PATCH /scim/v2/Groups/{id}` partially updates a group, for example adding a member.
- `DELETE /scim/v2/Groups/{id}` deletes a group.

### [Cybersecurity Management](https://apis.io/capabilities/cybersecurity-management/)

An IP allowlist restricts access to a set of known network addresses, a simple guard for a platform that touches all your data.

- `GET /security/ip-allowlist` retrieves the allowlist configuration.
- `PUT /security/ip-allowlist` updates it.
- `PATCH /security/ip-allowlist` turns it on or off.
- `GET /security/ip-allowlist/ips` lists the addresses on it.

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

Talend jobs run on engines. Dynamic Engines can be created and managed through the API, which matters when your IT team wants infrastructure defined in code.

- `GET /processing/runtimes/dynamic-engines` lists your Dynamic Engine instances.
- `POST /processing/runtimes/dynamic-engines` creates one.
- `PUT /processing/runtimes/dynamic-engines/{id}` updates one.
- `POST /processing/runtimes/dynamic-engines/{dynamicEngineId}/actions/generate-manifest` returns the manifest for the infrastructure and its environments.

## Beyond the capabilities

The profile lists more APIs than I have mapped to capabilities so far. The [Plan Executions API](https://apis.io/apis/talend/talend-plan-executions-api/) covers the runs of orchestration plans, the [Execution Logs API](https://apis.io/apis/talend/talend-execution-logs-api/) retrieves logs from task runs for debugging, and the [Audit Logs API](https://apis.io/apis/talend/talend-audit-logs-api/) loads account activity for compliance reviews.

## Getting started

Access is paid. I have not yet recorded whether Talend is delivered as a hosted service or something you run yourself, so check that against your licence. The [pricing section](https://apis.io/providers/talend/#pricing) has what I have gathered on plans.

Begin with the [Identities Management API docs](https://talend.qlik.dev/apis/identities-management/2021-03/), the [Audit Logs API docs](https://talend.qlik.dev/apis/audit-logs/2021-03/) and the [Connections API docs](https://talend.qlik.dev/apis/connections/2021-03/). On APIs.io, the [Identities Management API](https://apis.io/apis/talend/talend-identities-api/) and [Cloud Connections API](https://apis.io/apis/talend/talend-cloud-connections-api/) are good first stops.

If access reviews are what keep you up at night, connect your directory through SCIM first; the data work gets easier once the people side is automated.
