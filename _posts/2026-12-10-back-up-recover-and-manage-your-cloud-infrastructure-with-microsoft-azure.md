---
published: true
layout: post
title: 'Back Up, Recover And Manage Your Cloud Infrastructure With Microsoft Azure'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/back-up-recover-and-manage-your-cloud-infrastructure-with-microsoft-azure.png
date: 2026-12-10 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Microsoft Azure
  - IT Infrastructure Management
  - Disaster Recovery & Resilience
  - Disaster Recovery Management
  - Identity & Access Management
  - Cloud
  - Enterprise
---

If your business runs on servers, networks and databases you rent in the cloud, the jobs never stop: spin things up, keep track of what is running, make sure it is backed up, and know what you would do if a whole region went dark. Microsoft Azure lets you do all of that through an API, which is simply a way for software, or an AI assistant acting for you, to ask Azure to do the work instead of you clicking through a console. I have the full picture of what Azure exposes on its [APIs.io profile](https://apis.io/providers/microsoft-azure/), and here is what it means for someone trying to get something done.

## What Microsoft Azure does

Microsoft describes Azure as a cloud computing platform and infrastructure for building, deploying, and managing applications and services through Microsoft-managed data centers. In plain terms, it is where you rent computing power, storage, networking, AI services and a lot more, paying for what you use. You can learn more on the [Azure website](https://azure.microsoft.com/). APIs.io catalogs 23 Azure APIs mapped to 39 business capabilities, which gives you a sense of how much ground it covers.

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

This is the everyday work of running cloud infrastructure: networks, virtual machines, storage and the load balancers that spread traffic across them. A load balancer is the traffic cop that keeps any one server from getting overwhelmed. Through the API you can take stock of what you have and change it without logging in.

- `GET /{resourceUri}/providers/Microsoft.KubernetesRuntime/loadBalancers` lists the load balancers on a connected Kubernetes cluster.
- `GET /{resourceUri}/providers/Microsoft.KubernetesRuntime/loadBalancers/{loadBalancerName}` shows the settings of one load balancer.
- `PUT /{resourceUri}/providers/Microsoft.KubernetesRuntime/loadBalancers/{loadBalancerName}` creates a new one.
- `DELETE /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Network/loadBalancers/{loadBalancerName}` deletes a network load balancer you no longer need.

### [Disaster Recovery & Resilience](https://apis.io/capabilities/disaster-recovery-resilience/)

Backups only matter on the day you need them, and the worst time to discover one is missing is that day. Azure keeps backups in a Backup vault, and the API lets you see what is protected, add protection for something new, and kick off a backup on demand.

- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataProtection/backupVaults/{vaultName}/backupInstances` lists everything a vault is protecting.
- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataProtection/backupVaults/{vaultName}/backupInstances/{backupInstanceName}` checks the protection state of one item.
- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataProtection/backupVaults/{vaultName}/backupInstances/{backupInstanceName}` configures backup for a new data source.
- `POST /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.DataProtection/backupVaults/{vaultName}/backupInstances/{backupInstanceName}/backup` runs a backup right now instead of waiting for the schedule.

### [Disaster Recovery Management](https://apis.io/capabilities/disaster-recovery-management/)

A recovery plan is the written-down answer to "what do we bring back, and in what order, if things fail?" Azure Site Recovery stores those plans, and the API lets you keep them current as your systems change.

- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.RecoveryServices/vaults/{resourceName}/replicationRecoveryPlans` lists the recovery plans in a vault.
- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.RecoveryServices/vaults/{resourceName}/replicationRecoveryPlans/{recoveryPlanName}` shows which machines and groups a plan covers.
- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.RecoveryServices/vaults/{resourceName}/replicationRecoveryPlans/{recoveryPlanName}` creates a new plan.
- `PATCH /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.RecoveryServices/vaults/{resourceName}/replicationRecoveryPlans/{recoveryPlanName}` updates an existing one.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Knowing who has access to what, and reviewing it regularly, is one of those chores auditors ask about. Azure runs access reviews, and the API lets you read the defaults and pull the history of past reviews.

- `GET /subscriptions/{subscriptionId}/providers/Microsoft.Authorization/accessReviewScheduleSettings/default` reads the default settings new access reviews inherit.
- `GET /subscriptions/{subscriptionId}/providers/Microsoft.Authorization/accessReviewHistoryDefinitions` lists the access review history reports defined in a subscription.
- `GET /subscriptions/{subscriptionId}/providers/Microsoft.Authorization/accessReviewHistoryDefinitions/{historyDefinitionId}/instances` lists the runs of one history report.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to get one job finished. APIs.io has 14 Arazzo workflows for Azure; these are the ones I would start with.

- [Create Resource Group and Verify](https://apis.io/arazzos/microsoft-azure/microsoft-azure-create-resource-group-and-verify-workflow/) creates a resource group, a folder for related cloud resources, and reads it back to confirm it worked.
- [Deploy Template to a New Resource Group](https://apis.io/arazzos/microsoft-azure/microsoft-azure-deploy-template-to-resource-group-workflow/) creates a group, starts a template deployment and waits until it succeeds.
- [Deploy Then Tear Down a Resource Group](https://apis.io/arazzos/microsoft-azure/microsoft-azure-deploy-then-delete-resource-group-workflow/) stands an environment up and deletes it afterward, handy for testing.
- [Audit Subscription Resources](https://apis.io/arazzos/microsoft-azure/microsoft-azure-audit-subscription-resources-workflow/) confirms a subscription is enabled and lists everything in it.
- [Deployment Status and Resulting Resources](https://apis.io/arazzos/microsoft-azure/microsoft-azure-deployment-status-and-resource-list-workflow/) checks that a deployment succeeded and lists what it created.

## Ask for it in plain language

You do not have to know any of those paths. Our conversational overlays map everyday questions to the right operation, so an assistant knows which call answers which question. These are the kinds of things you can ask:

- "Which backup instances are protected in my Backup vault?"
- "Can I run a backup right now instead of waiting for the schedule?"
- "Which Site Recovery recovery plans are defined in my vault?"
- "How do I change the groups or actions in an existing recovery plan?"
- "What default settings apply to access reviews in my subscription?"

You can see one of these mappings in the [Access Policies phrasing overlay](https://apis.io/overlays/microsoft-azure/microsoft-azure-access-policies-api-phrasing-overlay/).

## Getting started

Azure is a hosted service with self-serve signup: you call Microsoft's endpoints and they do the work. Costs depend on the service, so check the [pricing section on APIs.io](https://apis.io/providers/microsoft-azure/#pricing) before you commit. Microsoft's documentation for [Azure AI Search](https://learn.microsoft.com/en-us/rest/api/searchservice/) and [Communication Services](https://learn.microsoft.com/en-us/rest/api/communication/) is a good place to see how the REST APIs are laid out. Browse the full [Azure profile on APIs.io](https://apis.io/providers/microsoft-azure/), or jump straight to the [Azure Functions API](https://apis.io/apis/microsoft-azure/azure-functions-api/), the [Event Grid API](https://apis.io/apis/microsoft-azure/azure-event-grid-api/) and the [DevOps REST API](https://apis.io/apis/microsoft-azure/azure-devops-rest-api/).

If backups and recovery plans are what keep you up at night, start by asking an assistant to list what your Backup vault is protecting, and go from there.
