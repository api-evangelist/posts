---
published: true
layout: post
title: 'Automate Scripts, Workflows And Internal Tools With Windmill'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-scripts-workflows-and-internal-tools-with-windmill.png
date: 2026-12-27 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Windmill
  - Identity & Access Management
  - Observability Management
  - Automation
  - Internal Tools
---
Every growing business ends up with a pile of small jobs that someone runs by hand: a report pulled every Monday, a script that syncs customers between two systems, a little admin screen the operations team needs. When those pile up, they break, and nobody knows who owns them. [Windmill](https://apis.io/providers/windmill/) is a platform for turning those jobs into scripts, workflows and internal apps you can schedule, run and watch in one place. And it can all be driven through an API, so other software, or an AI assistant, can kick off a job, check on it and read the result.

An API is a way for one piece of software to ask another to do something. You do not have to write one to see what it makes possible.

## What Windmill does

Windmill is an open-source, code-first platform for building scripts, workflows, applications, AI agents and data pipelines, either by writing code or with AI assistance. It supports languages including TypeScript, Python, Go, PHP, Bash, C#, SQL and Rust, and you can host it yourself. Windmill positions itself as a replacement for stacks built from tools like Retool, Airflow and Temporal. More on the [Windmill website](https://www.windmill.dev/).

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

Once automation runs your business, who can touch it matters. Windmill's API covers signing people in and out, password resets, and managing the users in a workspace, so you can bring people on, change what they are allowed to do, and remove them when they leave, without clicking through screens.

- `POST /auth/login` signs a user in with email and password.
- `POST /auth/request_password_reset` sends a user a password reset email.
- `POST /auth/reset_password` sets a new password with the token from that email.
- `GET /w/{workspace}/users/get/{username}` looks up a user in your workspace.
- `POST /w/{workspace}/users/update/{username}` makes a user an admin, changes their settings or disables them.

### [Observability Management](https://apis.io/capabilities/observability-management/)

Observability is a word for being able to see what your systems are doing. When a job fails at night, you want the logs. Windmill exposes its service logs so you, or a monitoring tool, can find what happened and when.

- `GET /service_logs/list_files` lists service log files in time order.
- `GET /service_logs/get_log_file/{path}` reads one log file.

## Workflows that put it together

A workflow is a recipe: several API calls in order to finish a whole job. We describe these in Arazzo, an open format for writing such recipes down.

- [Bootstrap a Workspace](https://apis.io/arazzos/windmill/windmill-bootstrap-workspace-workflow/) creates a workspace and confirms it exists.
- [Create and Run a Script](https://apis.io/arazzos/windmill/windmill-create-and-run-script-workflow/) deploys a new script and runs it.
- [Run a Script and Await its Result](https://apis.io/arazzos/windmill/windmill-run-script-and-await-result-workflow/) triggers a script and waits for the answer.
- [Run a Flow and Await its Result](https://apis.io/arazzos/windmill/windmill-run-flow-and-await-result-workflow/) does the same for a multi-step flow.
- [Provision a Variable and Run a Consuming Script](https://apis.io/arazzos/windmill/windmill-provision-variable-and-run-script-workflow/) sets a value, then runs a script that uses it.
- [Run a Script with a Cancel Guard](https://apis.io/arazzos/windmill/windmill-run-script-with-timeout-cancel-workflow/) cancels a job that is still stuck running.
- [Run a Script and Clean up its Job](https://apis.io/arazzos/windmill/windmill-run-script-and-cleanup-job-workflow/) captures the result, then deletes the finished job record.

## Ask for it in plain language

Our conversational phrasing overlays map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they connect to Windmill's API:

- "How do I send a user a password reset email?"
- "How do I make a user an admin or disable them?"
- "Is password login turned off for the whole instance?"
- "Which service log files were created between two timestamps?"
- "How do I sign out the user I'm logged in as?"

See one in the [Admin phrasing overlay](https://apis.io/overlays/windmill/windmill-admin-api-phrasing-overlay/).

## Getting started

Windmill is freemium with self-serve signup. The [pricing section of the APIs.io profile](https://apis.io/providers/windmill/#pricing) shows what we found, including the Free and Open-source edition at $0/mo. Begin with the [Windmill docs](https://www.windmill.dev/docs/intro) and the [authentication guide](https://www.windmill.dev/docs/core_concepts/authentification). Then browse the [Windmill profile on APIs.io](https://apis.io/providers/windmill/), including the [Admin API](https://apis.io/apis/windmill/windmill-admin-api/), the [App API](https://apis.io/apis/windmill/windmill-app-api/) and the [Audit API](https://apis.io/apis/windmill/windmill-audit-api/).

Pick the one manual job your team dreads most and walk it through the Create and Run a Script workflow.
