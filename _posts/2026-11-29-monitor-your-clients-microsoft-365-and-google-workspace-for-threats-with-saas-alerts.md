---
published: true
layout: post
title: 'Monitor Your Clients'' Microsoft 365 And Google Workspace For Threats With SaaS Alerts'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/monitor-your-clients-microsoft-365-and-google-workspace-for-threats-with-saas-alerts.png
date: 2026-11-29 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - SaaS Alerts
  - Threat Detection & Response Management
  - MSP
  - SaaS Security
---

If you run IT for other businesses, most of your clients no longer keep their important work on a server in a closet. It lives in Microsoft 365, Google Workspace, Salesforce, Slack and Dropbox. That makes the hard question less about firewalls and more about people: is somebody logging in from somewhere they should not be, downloading far more files than usual, or using an account that has been taken over? You need to know quickly, for every client, without logging into a dozen admin consoles each morning. SaaS Alerts watches for exactly that, and it offers an API for it. An API is a way for your own software, your ticketing system, or an AI assistant acting for you, to ask SaaS Alerts for information directly, without anyone clicking through a dashboard. I keep a profile of SaaS Alerts on [APIs.io](https://apis.io/providers/saas-alerts/), and this is what it lets you get done.

## What SaaS Alerts does

SaaS Alerts describes itself as a SaaS security monitoring platform purpose-built for Managed Service Providers, or MSPs, the companies that run IT for other businesses on contract. It looks for anomalous user behavior, data exfiltration, account compromise and unauthorized access across the cloud applications your clients use, including Microsoft 365, Google Workspace, Salesforce, Slack and Dropbox. "Data exfiltration" is the formal term for data being copied out of a company by someone who should not have it. The company says its detection uses machine learning, that it supports automated remediation workflows and multi-tenant MSP management, and that it integrates with PSA and RMM platforms, the ticketing and remote management tools most MSPs already run on. SaaS Alerts was acquired by Kaseya in 2023. You can read more on the [SaaS Alerts website](https://www.saasalerts.com).

## What you can get done

### [Threat detection and response management](https://apis.io/capabilities/threat-detection-response-management/)

This is the one job the SaaS Alerts API is built around: getting at the security events and alerts the platform has detected, along with the clients and users they belong to, so you can act on them in the tools you already use. An "event" is something SaaS Alerts recorded happening in a monitored application, like a sign-in or a file share. An "alert" is an event, or a pattern of them, that it judged worth a human looking at. The difference matters, because events tell you everything that happened, and alerts tell you what needs attention today.

- `GET /reports/events` lists the security events SaaS Alerts has recorded.
- `POST /reports/event/query` searches those events with your own filters, for example one client, one user, or one stretch of time.
- `GET /reports/alerts` lists the security alerts that have been raised.
- `GET /reports/customers` lists the clients you are monitoring.
- `GET /reports/users` lists the users being monitored across those clients.

Put together, those five calls cover most of what an MSP does in a morning security review. Pull the alerts, see which client and which user each one belongs to, and then query the underlying events to understand what actually happened before you call anyone. Because the customer and user listings come from the same place, you can also use them to check that every client you bill for is actually being watched, and that the user lists match who still works there.

A few practical ways I can see businesses using this:

- Turn new alerts into tickets automatically in your PSA, so a suspicious sign-in at a client lands in the same queue as every other job your technicians work.
- Build a monthly security summary for each client from their events, which gives you something concrete to show at a quarterly business review.
- Feed events into a security tool you already use, a SIEM (security information and event management system), so SaaS activity sits alongside everything else you watch.
- Let an AI assistant answer questions like which clients had alerts this week, by calling the alerts and customers listings for you.

The data comes through two APIs on APIs.io, one focused on events and one on reports, both under the same `/reports` paths above.

## Getting started

SaaS Alerts is listed as freemium with self-serve signup, so you can create an account and begin without talking to sales. It is a hosted service, which means you call their endpoint and there is nothing to install on your side. For what it costs, see the [Pricing section of the SaaS Alerts profile](https://apis.io/providers/saas-alerts/#pricing). The [guide to using the SaaS Alerts API](https://help.saasalerts.kaseya.com/help/Content/How-To/using-the-saas-alerts-api.htm) covers how to get access and how authentication works.

On APIs.io you can browse the [SaaS Alerts profile](https://apis.io/providers/saas-alerts/) along with the [SaaS Alerts Events API](https://apis.io/apis/saas-alerts/saas-alerts-events-api/) and the [SaaS Alerts Reports API](https://apis.io/apis/saas-alerts/saas-alerts-reports-api/). I could not find Arazzo workflows or conversational overlays for SaaS Alerts yet, so the operations above are the place to start.

If you are an MSP still finding out about compromised client accounts from the clients themselves, start by pulling `GET /reports/alerts` into your ticketing system and let SaaS Alerts do the watching.
