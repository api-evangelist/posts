---
published: true
layout: post
title: 'Provision Spark Pools, Run Data Pipelines And Secure Your Warehouse With Azure Synapse Analytics'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/provision-spark-pools-run-data-pipelines-and-secure-your-warehouse-with-azure-synapse-analytics.png
date: 2026-12-26 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Azure Synapse Analytics
  - IT Infrastructure Management
  - Data Architecture Management
  - Vulnerability Management
  - Analytics
  - Data Warehouse
---

If your company's reporting depends on a data warehouse, the work behind the dashboards is mostly plumbing: standing up compute when a big job is due, moving data in on a schedule, keeping the database structure tidy, and proving to security that the whole thing is locked down. [Azure Synapse Analytics](https://apis.io/providers/microsoft-azure-synapse-analytics/) exposes that plumbing through APIs, so your deployment scripts, your data team's tooling or an AI assistant can set it up, run it and check it, instead of someone clicking through the Azure portal.

## What Azure Synapse Analytics does

Azure Synapse Analytics is Microsoft's enterprise analytics service for data warehouses and big data systems. It brings together SQL technologies used in enterprise data warehousing, Spark for big data, and Pipelines for data integration and ETL/ELT, which is the work of extracting data from source systems, transforming it and loading it where analysts can use it. More at [the Azure Synapse Analytics product page](https://azure.microsoft.com/en-us/products/synapse-analytics).

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

Big data pools are clusters of computers running Apache Spark, an engine for crunching very large datasets. You only want to pay for them while they are needed, so creating, resizing and removing them on demand is real money.

- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/bigDataPools/{bigDataPoolName}` creates a Big Data pool.
- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/bigDataPools` lists the pools in a workspace.
- `PATCH /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/bigDataPools/{bigDataPoolName}` updates one, such as its tags.
- `DELETE /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/bigDataPools/{bigDataPoolName}` deletes it.

### [Data Architecture Management](https://apis.io/capabilities/data-architecture-management/)

This is the shape of your data: which databases exist, which tables and views are in them, and changes to that structure.

- `GET /databases` lists the databases in a workspace.
- `GET /databases/{databaseName}/{artifactType}s` lists the tables or views in a database.
- `GET /databases/{databaseName}/schemas/{schemaName}/{artifactType}s` lists what is in one schema.
- `POST /databases/ExecuteChangeWithValidation` checks a batch of structure changes before running them.
- `POST /databases/ExecuteChange` runs a batch of those changes in one call.

### [Vulnerability Management](https://apis.io/capabilities/vulnerability-management/)

A vulnerability assessment scans your database for risky settings and weak spots. Turning it on everywhere, and running scans on a schedule, is the kind of thing auditors ask you to prove.

- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/sqlPools/{sqlPoolName}/vulnerabilityAssessments/{vulnerabilityAssessmentName}` turns on assessment for a SQL pool.
- `POST /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/sqlPools/{sqlPoolName}/vulnerabilityAssessments/{vulnerabilityAssessmentName}/scans/{scanId}/initiateScan` starts a scan.
- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/sqlPools/{sqlPoolName}/vulnerabilityAssessments/{vulnerabilityAssessmentName}` reads the assessment.

### [Cybersecurity Management](https://apis.io/capabilities/cybersecurity-management/)

Firewall rules decide which network addresses can reach your workspace at all.

- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/firewallRules` lists the rules.
- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/firewallRules/{ruleName}` allows a new address range in.
- `POST /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Synapse/workspaces/{workspaceName}/replaceAllIpFirewallRules` resets every rule at once.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Who can do what inside Synapse.

- `GET /roleAssignments` lists who holds which built-in role.
- `PUT /roleAssignments/{roleAssignmentId}` grants a role.
- `DELETE /roleAssignments/{roleAssignmentId}` revokes it.

## Workflows that put it together

A workflow is a recipe of several API calls made in order. Our Arazzo workflows for Azure Synapse Analytics include:

- [Provision Spark Pool](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-provision-spark-pool-workflow/) stands up Spark compute.
- [Provision and Resume SQL Pool](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-provision-and-resume-sql-pool-workflow/) creates a warehouse pool and wakes it up.
- [Build Data Integration Pipeline](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-build-data-integration-pipeline-workflow/) assembles a pipeline that moves data.
- [Deploy and Run Pipeline](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-deploy-and-run-pipeline-workflow/) publishes a pipeline and runs it.
- [Deploy and Start Trigger](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-deploy-and-start-trigger-workflow/) puts a pipeline on a schedule.
- [Open Spark Session and Run Statement](https://apis.io/arazzos/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-open-spark-session-and-run-statement-workflow/) runs a piece of code against your data interactively.

## Ask for it in plain language

Our conversational phrasing overlays pair each operation with the kinds of questions a person might ask, so an AI assistant knows which call answers which question. For Azure Synapse Analytics those include:

- "Which Big Data pools exist in my Synapse workspace?"
- "What tables or views exist in a Synapse database?"
- "How do I kick off a vulnerability assessment scan on a Synapse SQL pool?"
- "How do I allow a new IP range into my Synapse workspace?"
- "How do I grant a user a Synapse built-in role?"


## Getting started

Synapse is paid with self-serve signup through Azure; the [pricing section on APIs.io](https://apis.io/providers/microsoft-azure-synapse-analytics/#pricing) lists the options, such as the Pre-Purchase Plan Tier 1 (5,000 SCUs, 6% discount) at $4700. Microsoft's REST references for [SQL pools](https://learn.microsoft.com/en-us/rest/api/synapse/sqlpools), [pipelines](https://learn.microsoft.com/en-us/rest/api/synapse/data-plane/pipeline) and [monitoring](https://learn.microsoft.com/en-us/rest/api/synapse/data-plane/monitoring) are the places to start. The [APIs.io profile](https://apis.io/providers/microsoft-azure-synapse-analytics/) lists every API, including the [Workspaces API](https://apis.io/apis/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-workspaces-api/), the [BigDataPools API](https://apis.io/apis/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-bigdatapools-api/) and the [IpFirewallRules API](https://apis.io/apis/microsoft-azure-synapse-analytics/microsoft-azure-synapse-analytics-ipfirewallrules-api/). If Spark compute is running when nobody needs it, start with the provisioning workflow.
