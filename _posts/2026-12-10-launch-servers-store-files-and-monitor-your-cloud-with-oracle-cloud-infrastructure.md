---
published: true
layout: post
title: 'Launch Servers, Store Files And Monitor Your Cloud With Oracle Cloud Infrastructure'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/launch-servers-store-files-and-monitor-your-cloud-with-oracle-cloud-infrastructure.png
date: 2026-12-10 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Oracle Cloud Infrastructure
  - IT Infrastructure Management
  - Identity & Access Management
  - Observability Management
  - Cloud Computing
  - Infrastructure-as-a-Service
---

If you run a business on rented servers, sooner or later you need to spin up a machine, put some files somewhere safe, give a new hire access, and get a warning before something falls over. You can do all of that by clicking around a console. You can also have software, or an AI assistant, do it for you, because [Oracle Cloud Infrastructure](https://apis.io/providers/oracle-cloud/) exposes every one of those jobs through an API. An API is simply a way for one piece of software to ask another to do something, and Oracle's cloud is built to be driven that way.

## What Oracle Cloud Infrastructure does

Oracle Cloud Infrastructure, usually shortened to OCI, is Oracle's public cloud. It covers compute (the servers your applications run on), virtual cloud networking, block and object storage, identity and access management, Autonomous Database, Kubernetes Engine, Functions, monitoring, events and notifications. Oracle describes it as a REST control plane of 159 service APIs, with SDKs for Python, Java, TypeScript, Go, Ruby, .NET and PowerShell, a command line tool, a Terraform provider, and a repository of 27 reference MCP servers so AI agents can work with it. You can find the product side on the [Oracle Cloud website](https://www.oracle.com/cloud/).

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

This is the plumbing: the networks your servers sit on, the disks attached to them, and the copies that keep you safe if a region has a bad day. Instead of someone remembering which volume was replicated where, software can ask and get a straight answer.

- `GET /allowedPeerRegionsForRemotePeering` lists the regions your private network can be connected to across regions.
- `POST /byoasns` brings your own internet routing number (an ASN) into Oracle Cloud.
- `GET /blockVolumeReplicas` lists the cross-region copies of your disks in a location.
- `GET /blockVolumeReplicas/{blockVolumeReplicaId}` shows the status of one copy and which disk it came from.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Who can get in, and what they can touch. Onboarding a person or tightening password rules becomes a repeatable step rather than a ticket that sits in someone's queue.

- `GET /users` lists the people with accounts in your tenancy (your Oracle Cloud account as a whole).
- `POST /users` adds a new user.
- `POST /compartments/` creates a compartment, a folder for organizing cloud resources and who can reach them.
- `GET /authenticationPolicies/{compartmentId}` shows the password rules and network restrictions on sign-ins.
- `PUT /authenticationPolicies/{compartmentId}` updates those rules.

### [Observability Management](https://apis.io/capabilities/observability-management/)

Knowing something is wrong before your customers tell you. Alarms watch a measurement, like CPU use, and notify you when it crosses a line; suppressions quiet them during planned work.

- `POST /alarms` creates an alarm on a metric, such as CPU going above a threshold.
- `GET /alarms` lists the alarms defined in a compartment.
- `POST /alarmSuppressions` silences an alarm's notifications for a maintenance window.
- `DELETE /alarmSuppressions/{alarmSuppressionId}` ends a suppression early.

## Workflows that put it together

A workflow is a recipe: several API calls made in order, each feeding the next. These are written as Arazzo workflows, so software can follow them step by step.

- [Find Image And Launch Instance](https://apis.io/arazzos/oracle-cloud/oracle-cloud-find-image-and-launch-instance-workflow/): pick a compatible machine size and operating system image, then launch a server with them.
- [Launch Instance With Attached Volume](https://apis.io/arazzos/oracle-cloud/oracle-cloud-launch-instance-with-volume-workflow/): launch a server, wait until it is running, then attach a disk.
- [Create Bucket And Upload Object](https://apis.io/arazzos/oracle-cloud/oracle-cloud-create-bucket-and-upload-object-workflow/): create a storage bucket, upload a file, and confirm it is there.
- [Onboard IAM User](https://apis.io/arazzos/oracle-cloud/oracle-cloud-onboard-iam-user-workflow/): create a group, create a user, and grant the group access with a policy.
- [Create Metric Alarm](https://apis.io/arazzos/oracle-cloud/oracle-cloud-create-metric-alarm-workflow/): find a metric, put an alarm on it, and confirm the alarm exists.
- [Deploy And Invoke Function](https://apis.io/arazzos/oracle-cloud/oracle-cloud-deploy-and-invoke-function-workflow/): create a Functions application and a function in it, then run it.
- [Provision Autonomous Database](https://apis.io/arazzos/oracle-cloud/oracle-cloud-provision-autonomous-database-workflow/): create an Autonomous Database and wait until it is available with connection details.
- [Add Secured Subnet](https://apis.io/arazzos/oracle-cloud/oracle-cloud-add-secured-subnet-workflow/): look up a network's routing and security rules, then create a subnet wired to both.

## Ask for it in plain language

We publish a conversational overlay for these APIs, which maps everyday questions to the operation that answers them, so an assistant knows which call to make. These are the kinds of questions it covers:

- "How do I get notified when CPU utilization goes above a threshold in Oracle Cloud?"
- "How do I silence alarm notifications during a planned maintenance window?"
- "How do I add a new user to my tenancy?"
- "How do I create a new compartment to organize cloud resources?"
- "Which cross-region replicas of my block volumes exist in this availability domain?"

You can see one of them in the [Alarms API phrasing overlay](https://apis.io/overlays/oracle-cloud/oracle-cloud-alarms-api-phrasing-overlay/).

## Getting started

Oracle Cloud is a hosted service with self-serve signup and a free trial. Costs are laid out in the [Pricing section of the APIs.io profile](https://apis.io/providers/oracle-cloud/#pricing); as one example, Functions invocations over 2 million per month are listed at US$0.0000002 each. Oracle's own documentation for [Compute](https://docs.oracle.com/en-us/iaas/Content/Compute/home.htm), [Object Storage](https://docs.oracle.com/en-us/iaas/Content/Object/home.htm) and [Networking](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/overview.htm) is the place to learn the details. On APIs.io, start with the [Oracle Cloud Infrastructure profile](https://apis.io/providers/oracle-cloud/), then the [Instances API](https://apis.io/apis/oracle-cloud/oracle-cloud-instances-api/), [Buckets API](https://apis.io/apis/oracle-cloud/oracle-cloud-buckets-api/) and [Alarms API](https://apis.io/apis/oracle-cloud/oracle-cloud-alarms-api/).

If the job on your list is launching a server, storing files or watching for trouble, pick the matching workflow above and hand it to your developer or your assistant.
