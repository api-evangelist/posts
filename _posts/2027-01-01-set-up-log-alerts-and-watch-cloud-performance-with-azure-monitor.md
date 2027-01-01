---
published: true
layout: post
title: 'Set Up Log Alerts And Watch Cloud Performance With Azure Monitor'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/set-up-log-alerts-and-watch-cloud-performance-with-azure-monitor.png
date: 2027-01-01 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Azure Monitor
  - Observability Management
  - Scheduled Query Rules
  - Alerts
  - Monitoring
  - Cloud
---

If you run a website, an app or a set of services in the cloud, sooner or later you want to know the moment something goes wrong, before your customers tell you. You want a rule that says "if errors pile up in the logs, let someone know," and you want to see how your systems are performing over time. [Azure Monitor](https://apis.io/providers/microsoft-azure-monitor/) can do this, and it does it through an API, which means software, a script, or an AI assistant can set up and manage those rules for you instead of someone clicking through a console.

## What Azure Monitor does

Azure Monitor is Microsoft's service for keeping an eye on applications and infrastructure. In Microsoft's words, it helps you maximize the availability and performance of your applications and services, collecting, analyzing, and acting on telemetry from your cloud and on-premises environments. Telemetry is simply the stream of logs, metrics and events your systems produce as they run. You can read more on the [Azure Monitor website](https://azure.microsoft.com/en-us/products/monitor).

## What you can get done

### [Observability Management](https://apis.io/capabilities/observability-management/)

Observability means being able to tell what is happening inside your running systems from the signals they give off. With Azure Monitor, the practical outcome is alert rules that run a log query on a schedule and act when the results cross a line, plus control over which data gets collected and where it goes. Here are the operations behind it:

- `GET /subscriptions/{subscriptionId}/providers/Microsoft.Insights/scheduledQueryRules` lists every scheduled query rule (log alert) across a whole subscription, so you can see everything you are watching in one place.
- `GET /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Insights/scheduledQueryRules` narrows that list to one resource group, a folder of related cloud resources.
- `PUT /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Insights/scheduledQueryRules/{ruleName}` creates a new log alert rule, or replaces an existing one, with the query and schedule you define.
- `PATCH /subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}/providers/Microsoft.Insights/scheduledQueryRules/{ruleName}` changes an existing rule, such as its schedule or query, without rebuilding it.
- `POST /subscriptions/{subscriptionId}/providers/Microsoft.Insights/locations/{location}/fetchDataCollectionRuleConfigurationMetadata` tells you which data sources and destinations you can use when you configure what gets collected.

You can also read a single rule with a `GET` on the same path, and remove one you no longer need with a `DELETE`.

## Workflows that put it together

A workflow is a recipe: several API calls run in a set order to finish one job. Azure Monitor's profile on APIs.io carries Arazzo workflows like these:

- [Azure Monitor Action Group Lifecycle](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-action-group-lifecycle-workflow/) creates a group of people or systems to notify, reads it back, and sends a test notification to prove it works.
- [Azure Monitor Action Group With Metric Alert](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-action-group-with-metric-alert-workflow/) creates that notification group and attaches it to a new metric alert rule.
- [Azure Monitor Activity Log To Metrics](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-activity-log-to-metrics-workflow/) pulls recent activity events for a subscription, then drills into a resource's metrics.
- [Azure Monitor Alert Rule Audit](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-alert-rule-audit-workflow/) lists alert rules in a resource group, then inspects and re-tags the first one.
- [Azure Monitor Autoscale Setting Provision](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-autoscale-setting-provision-workflow/) creates a rule that adds capacity when CPU runs high, confirms it, and pulls its predictive metrics.
- [Azure Monitor Batch Metrics Query](https://apis.io/arazzos/microsoft-azure-monitor/microsoft-azure-monitor-batch-metrics-query-workflow/) queries the same metric across many resources at once.

## Ask for it in plain language

Our conversational overlays map everyday questions to the operations that answer them, so an assistant knows which call to make. These are the kinds of questions the [Scheduled Query Rules phrasing overlay](https://apis.io/overlays/microsoft-azure-monitor/microsoft-azure-monitor-scheduledqueryrules-api-phrasing-overlay/) covers:

- "Which scheduled query rules exist across my whole subscription?"
- "How do I create a scheduled query rule that runs a Log Analytics query?"
- "How do I change the schedule or queries of an existing scheduled query rule?"
- "What queries and schedule does a specific log alert rule use?"
- "Can I remove a log alert rule I no longer need?"

## Getting started

Azure Monitor is a paid, hosted service: you call Microsoft's endpoint, and there is a free tier. For what it costs, see the [pricing section of the APIs.io profile](https://apis.io/providers/microsoft-azure-monitor/#pricing), which lists, for example, a legacy Standard tier at $2.3 per GB. Microsoft documents the [Metrics API](https://learn.microsoft.com/en-us/rest/api/monitor/metrics), [metric definitions](https://learn.microsoft.com/en-us/rest/api/monitor/metric-definitions) and [batch metrics](https://learn.microsoft.com/en-us/rest/api/monitor/metrics-batch), and walks through [authentication](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/rest-api-walkthrough). On APIs.io, start with the [Azure Monitor profile](https://apis.io/providers/microsoft-azure-monitor/), then the [Scheduled Query Rules API](https://apis.io/apis/microsoft-azure-monitor/microsoft-azure-monitor-scheduledqueryrules-api/) and the [Data Collection Rule Configuration Metadata API](https://apis.io/apis/microsoft-azure-monitor/microsoft-azure-monitor-datacollectionruleconfigurationmetadata-api/).

If you already run anything on Azure, create one log alert rule for the error you fear most, and let it do the watching.
