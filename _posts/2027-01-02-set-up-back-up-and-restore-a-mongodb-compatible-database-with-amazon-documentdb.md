---
published: true
layout: post
title: 'Set Up, Back Up And Restore A MongoDB-Compatible Database With Amazon DocumentDB'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/set-up-back-up-and-restore-a-mongodb-compatible-database-with-amazon-documentdb.png
date: 2027-01-02 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Amazon DocumentDB
  - IT Infrastructure Management
  - IT Operations Management
  - Database
  - Amazon Web Services
---

If your business runs on an application that stores its data in MongoDB, there comes a day when keeping that database alive stops being a side job. Somebody has to set up the servers, keep backups, get things back after a bad deploy and make sure the database keeps answering when one machine goes down. Amazon DocumentDB takes that work on as a managed service, and it does it through an API, which is a way for other software, or an AI assistant, to ask DocumentDB to create, change, back up or restore your database without anyone clicking through the AWS console. I keep a profile of what Amazon DocumentDB offers [on APIs.io](https://apis.io/providers/amazon-documentdb/), and this is a plain-language walk through what you can get done with it.

## What Amazon DocumentDB does

Amazon DocumentDB is a fully managed document database from Amazon Web Services that is compatible with MongoDB. A document database stores records as flexible, JSON-like documents rather than rigid rows and columns, which is why so many modern applications use one. "Fully managed" means AWS runs the underlying servers, storage and patching, and you decide how big it should be and how it should behave. Amazon says it is designed for the performance, scalability and availability that mission-critical MongoDB workloads need. You can read more on the [Amazon DocumentDB website](https://aws.amazon.com/documentdb/).

## What you can get done

### [IT Infrastructure Management](https://apis.io/capabilities/it-infrastructure-management/)

This is the lifecycle of the database itself: bringing a cluster into existence, changing its settings, deciding which part of your network it lives in, and getting it back from a backup when something goes wrong. A cluster is the group of machines that together hold and serve your data. For a business, this is the difference between a database that somebody has to babysit and one you can stand up or recover on demand.

- `POST /?Action=CreateDBCluster` creates a new DocumentDB cluster, including choices like engine version and how long backups are kept.
- `POST /?Action=DescribeDBClusters` lists the clusters you have, and can filter them by tag or status.
- `POST /?Action=ModifyDBCluster` changes an existing cluster, such as its backup retention period or its master password.
- `POST /?Action=RestoreDBClusterFromSnapshot` builds a cluster back from a saved snapshot.
- `POST /?Action=RestoreDBClusterToPointInTime` restores a cluster to how it looked at a moment before a failure.

### [IT Operations Management](https://apis.io/capabilities/it-operations-management/)

This is the day-to-day running of the database once it exists: copying backups somewhere safe, rebooting for maintenance and switching over to a standby copy when the main one has trouble. A failover is that switch, where a replica, a live copy of the data, takes over as the primary. These are the calls that keep your application answering customers during a bad hour.

- `POST /?Action=CopyDBClusterSnapshot` copies a backup snapshot, for example to another region, optionally encrypted with your own key.
- `POST /?Action=FailoverDBCluster` promotes a replica to be the primary in a cluster.
- `POST /?Action=FailoverGlobalCluster` promotes a secondary cluster in another region to primary.
- `POST /?Action=RebootDBInstance` reboots one instance in a cluster for maintenance.
- `POST /?Action=CopyDBClusterParameterGroup` duplicates a set of database settings so you can reuse it.

## Workflows that put it together

A workflow is a recipe of several calls made in order, written down in a standard format called Arazzo so software can follow it step by step. These are the DocumentDB recipes I have mapped:

- [Bootstrap Cluster with Primary Instance](https://apis.io/arazzos/amazon-documentdb/amazon-documentdb-bootstrap-cluster-with-instance-workflow/) creates a cluster, waits for it, then adds and waits for its primary instance.
- [Provision Cluster and Await Available](https://apis.io/arazzos/amazon-documentdb/amazon-documentdb-provision-cluster-await-available-workflow/) creates a cluster and checks until it reports that it is available.
- [Scale Out Read Replica](https://apis.io/arazzos/amazon-documentdb/amazon-documentdb-scale-out-read-replica-workflow/) adds a replica, waits for it and confirms it joined the cluster.
- [Decommission Cluster with Final Snapshot](https://apis.io/arazzos/amazon-documentdb/amazon-documentdb-decommission-cluster-with-final-snapshot-workflow/) deletes a cluster only after taking a final backup.
- [Inventory Cluster and Instances](https://apis.io/arazzos/amazon-documentdb/amazon-documentdb-inventory-cluster-and-instances-workflow/) describes a cluster and the instances behind it.

## Ask for it in plain language

I also publish conversational overlays, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions the overlay connects to DocumentDB operations:

- How do I provision a new Amazon DocumentDB cluster?
- How do I restore a DocumentDB cluster to a point in time before a failure?
- How do I copy a cluster snapshot to another region?
- How do I promote a replica to primary in a cluster?
- What clusters do I have provisioned in DocumentDB?

You can see one of them in the [Amazon DocumentDB cluster phrasing overlay](https://apis.io/overlays/amazon-documentdb/amazon-documentdb-cluster-api-phrasing-overlay/).

## Getting started

Amazon DocumentDB is a hosted service with self-serve signup and a free trial, so you call its endpoint with your AWS account. The [developer guide](https://docs.aws.amazon.com/documentdb/latest/developerguide/) is the place to start, and the [security documentation](https://docs.aws.amazon.com/documentdb/latest/developerguide/security.html) covers how calls are authenticated. On cost, the serverless option is listed at $0.0822 per DCU-hour, and the rest is on the [pricing section of the APIs.io profile](https://apis.io/providers/amazon-documentdb/#pricing). The [APIs.io profile](https://apis.io/providers/amazon-documentdb/) lists everything, including the [DB Cluster API](https://apis.io/apis/amazon-documentdb/amazon-documentdb-db-cluster-api/), the [DB Cluster Snapshot API](https://apis.io/apis/amazon-documentdb/amazon-documentdb-db-cluster-snapshot-api/) and the [Global Cluster API](https://apis.io/apis/amazon-documentdb/amazon-documentdb-global-cluster-api/). If your team already runs MongoDB by hand, start with the provisioning workflow and see how much of that babysitting goes away.
