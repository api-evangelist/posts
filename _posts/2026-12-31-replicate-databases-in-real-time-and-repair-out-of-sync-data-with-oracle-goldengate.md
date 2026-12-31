---
published: true
layout: post
title: 'Replicate Databases In Real Time And Repair Out-Of-Sync Data With Oracle GoldenGate'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/replicate-databases-in-real-time-and-repair-out-of-sync-data-with-oracle-goldengate.png
date: 2026-12-31 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Oracle GoldenGate
  - Data Quality Management
  - IT Infrastructure Management
  - Identity & Access Management
  - Real-Time Replication
  - Data Integration
---

If your business runs on more than one database, you already know the problem. Orders land in one system, reporting runs off another, and a cloud analytics platform wants a copy of both. Keeping all of them in step, as changes happen rather than in a nightly batch, and noticing when they drift apart, is hard work to do by hand. [Oracle GoldenGate](https://apis.io/providers/oracle-goldengate/) does this job, and it exposes the controls through an API, which is a way for your software, or an AI assistant working for you, to set up, watch and fix the replication directly instead of someone clicking through a console.

## What Oracle GoldenGate does

Oracle GoldenGate is a real-time data integration and replication product. It captures changes as they happen in a source database, a technique called change data capture, and moves them to other databases, cloud services and big data platforms. Oracle describes it as built for high-availability, low-latency data pipelines for enterprise workloads. The APIs let you configure, monitor and manage GoldenGate deployments, the processes that capture and apply changes, and their configuration. You can learn more on the [Oracle GoldenGate website](https://www.oracle.com/integration/goldengate/).

Two words come up a lot. An Extract is the process that reads changes from a source. A Replicat is the process that applies those changes to a target. Most of what follows is about creating, starting and watching those two.

## What you can get done

### Find and repair data that has drifted out of sync

[Data quality management](https://apis.io/capabilities/data-quality-management/) is where replication earns its keep. When a comparison finds rows that no longer match between source and target, GoldenGate can repair them, and then tell you exactly what it changed, which is what an auditor or a finance team will ask for.

- `POST /services/repair/jobs/{runId}` repairs the rows a comparison found out of sync.
- `POST /services/repair/jobs/{runId}/stop` stops a repair job that is still running.
- `GET /services/monitoring/repair/jobs` gets statistics across your repair jobs.
- `GET /services/monitoring/repair/cps/{runId}` shows the rows that were repaired in a run.
- `GET /services/monitoring/repair/{runId}/reports` reads the full report for a repair run.

### Stand up and manage deployments

A deployment is a running GoldenGate installation, and managing them is [IT infrastructure management](https://apis.io/capabilities/it-infrastructure-management/): creating them, changing their settings and retiring them when you are done. On Oracle Cloud you can also list the deployments in a compartment, which is Oracle's word for a group of cloud resources.

- `GET /services/v2/deployments` lists every deployment the Service Manager runs.
- `POST /services/v2/deployments/{deployment}` creates a new deployment.
- `PATCH /services/v2/deployments/{deployment}` updates a deployment, such as its environment variables or auto-start setting.
- `DELETE /services/v2/deployments/{deployment}` removes a deployment.
- `GET /20200407/deployments` lists the GoldenGate deployments in an Oracle Cloud compartment.

### Control who can do what

Replication touches your most sensitive data, so [identity and access management](https://apis.io/capabilities/identity-access-management/) matters. GoldenGate manages its own users against authorization roles, and you can script that rather than doing it one screen at a time.

- `GET /services/v2/authorizations` lists the roles you can assign.
- `GET /services/v2/authorizations/{role}` lists the users who hold a role.
- `POST /services/v2/authorizations/{role}` adds many users to a role in one call.
- `POST /services/v2/authorizations/{role}/{user}` creates a user with a role and password.
- `PATCH /services/v2/authorizations/{role}/{user}` changes a user's password or description.

## Workflows that put it together

A workflow is a recipe of several API calls run in order to finish one job. Oracle GoldenGate's are written in Arazzo, an open format for describing those recipes:

- [Provision Extract Pipeline](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-provision-extract-pipeline-workflow/) creates a credential alias and an Extract, starts it, and waits until it is running.
- [Provision Replicat Pipeline](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-provision-replicat-pipeline-workflow/) creates a Replicat, starts it, and waits until it is running.
- [Validate Credential Then Create Extract](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-credential-validate-then-extract-workflow/) checks a credential can connect before an Extract is built on it.
- [Provision Deployment](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-provision-deployment-workflow/) creates a deployment and waits until it reports running.
- [Restart Abended Extract](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-restart-abended-extract-workflow/) checks an Extract and restarts it only if it has stopped on an error.
- [Health Check and Process Inventory](https://apis.io/arazzos/oracle-goldengate/oracle-goldengate-health-check-and-inventory-workflow/) runs a health check, then lists every Extract and Replicat.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to Oracle GoldenGate's operations, so an assistant knows which call answers which question:

- How do I fix rows that were found out of sync in a comparison?
- Which rows were actually changed during a repair run?
- Which Oracle GoldenGate deployments exist in my compartment?
- How do I create a deployment through the Service Manager?
- Who are the users assigned to a particular role?
- Can I add many users to a role in one call?

You can see how the mapping works in the [Oracle GoldenGate Artifacts API phrasing overlay](https://apis.io/overlays/oracle-goldengate/oracle-goldengate-artifacts-api-phrasing-overlay/).

## Getting started

Oracle GoldenGate is a paid product, delivered as open core, an open source project alongside a commercial hosted product. On Oracle Cloud it is priced per OCPU per hour; the [pricing section of the Oracle GoldenGate profile](https://apis.io/providers/oracle-goldengate/#pricing) has the details. The [REST API documentation](https://docs.oracle.com/en/database/goldengate/core/26/oggra/index.html) and its [authentication guide](https://docs.oracle.com/en/database/goldengate/core/26/oggra/authenticate.html) are the place to begin, with the [Oracle Cloud API signing key guide](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/apisigningkey.htm) for the cloud service. On APIs.io, start with the [Oracle GoldenGate profile](https://apis.io/providers/oracle-goldengate/), then the [Connections API](https://apis.io/apis/oracle-goldengate/oracle-goldengate-connections-api/), the [Database Registrations API](https://apis.io/apis/oracle-goldengate/oracle-goldengate-database-registrations-api/) and the [Compare Pairs API](https://apis.io/apis/oracle-goldengate/oracle-goldengate-compare-pairs-api/). If drift between systems is what keeps your team up at night, start with the repair calls and work outward from there.
