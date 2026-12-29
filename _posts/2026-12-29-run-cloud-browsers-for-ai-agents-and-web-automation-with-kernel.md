---
published: true
layout: post
title: 'Run Cloud Browsers For AI Agents And Web Automation With Kernel'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/run-cloud-browsers-for-ai-agents-and-web-automation-with-kernel.png
date: 2026-12-29 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Kernel
  - Agent Tool Exposure
  - Web Data
  - Observability Management
  - Browser Automation
  - AI Agents
---

A lot of business work still happens on websites that have no API: logging into a supplier portal to download invoices, checking a competitor's prices, filling in the same form over and over. Increasingly people want an AI agent to do that work, and an agent needs a real web browser to do it in, one that is not sitting on someone's laptop. [Kernel](https://apis.io/providers/kernel/) provides those browsers in the cloud, and you control them through an API, which lets your software or an AI assistant start a browser, drive it, watch what it did and shut it down.

## What Kernel does

Kernel describes itself as browser infrastructure for AI agents and automations. It runs sandboxed cloud Chromium browsers with Playwright execution (Playwright is a popular tool for scripting a browser), computer-use controls for mouse and keyboard, managed logins into third-party sites, reusable browser profiles, proxies, pre-warmed browser pools, session replays and live telemetry, plus a serverless App platform for deploying agent actions. It also offers SDKs, a CLI and a hosted MCP server so agents can drive browsers directly. More on the [Kernel website](https://www.kernel.sh).

## What you can get done

### [Agent Tool Exposure](https://apis.io/capabilities/agent-tool-exposure/)

WebMCP lets web pages offer tools an AI agent can call. Kernel lets your agent discover those tools inside a browser session, register its own, and run them, so the agent can act on a site through defined actions instead of guessing at buttons.

- `GET /browsers/{id_or_name}/webmcp/tools` discovers WebMCP tools across every tab of a browser session.
- `POST /browsers/{id_or_name}/webmcp/invoke` runs a discovered tool, with an optional timeout.
- `POST /browsers/{id_or_name}/webmcp/custom-tools` registers your own tools.
- `DELETE /browsers/{id_or_name}/webmcp/custom-tools/{id}` removes one.

### [Web Data](https://apis.io/capabilities/web-data/)

Before an agent can visit the right page, it often has to find it. Kernel includes web search and the ability to fetch the full content behind the results.

- `POST /search` searches the web for a query.
- `GET /search/providers` lists the search providers available.
- `POST /search/{id}/contents` fetches the full page content behind search results.

### [Observability Management](https://apis.io/capabilities/observability-management/)

When software is acting on your behalf, you want to see what it did. Kernel streams what happens inside each browser session and can send it to your own monitoring tools.

- `GET /browsers/{id_or_name}/telemetry/stream` streams a session's events in real time.
- `GET /browsers/{id_or_name}/telemetry/events` reads a session's recorded events.
- `POST /telemetry/destinations` sends telemetry to your own OTLP collector, the open standard most monitoring tools accept.

### [Deployment Orchestration](https://apis.io/capabilities/deployment-orchestration/)

Once an automation works, you deploy it so it can be called on demand.

- `POST /deployments` deploys a browser application to a region.
- `GET /deployments/{id}` tells you whether it is running or failed.
- `GET /deployments/{id}/events` streams its logs live.

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

Keys control which software can use your Kernel account.

- `POST /org/api_keys` creates a key, which can expire automatically.
- `POST /org/api_keys/{id}/rotate` rotates a key with a grace period.
- `DELETE /org/api_keys/{id}` revokes one.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish a bigger job, written in a format called Arazzo so software can follow it.

- [Create a browser, run Playwright, screenshot, tear down](https://apis.io/arazzos/kernel/kernel-browser-automate/) is end-to-end cloud browser automation in one recipe.

## Ask for it in plain language

We publish conversational overlays for Kernel that map everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- "What WebMCP tools are available in all tabs of a browser session?"
- "How do I search the web for a given query?"
- "How do I stream browser telemetry events in real time?"
- "Is my browser deployment running or failed?"
- "How do I rotate an API key so old calls keep working?"

You can see one in the [Kernel API Keys API phrasing overlay](https://apis.io/overlays/kernel/kernel-api-keys-api-phrasing-overlay/).

## Getting started

Kernel is a hosted, self-serve service with a free tier. Their [pricing](https://apis.io/providers/kernel/#pricing) lists a Free plan described as "Free $0/mo. plus usage costs*". On APIs.io, browse the [Kernel profile](https://apis.io/providers/kernel/), the [Browsers API](https://apis.io/apis/kernel/kernel-browsers-api/), the [Browser Playwright API](https://apis.io/apis/kernel/kernel-browser-playwright-api/) and the [Browser Replays API](https://apis.io/apis/kernel/kernel-browser-replays-api/).

Pick the one website chore you repeat most each week, and try running it in a Kernel browser.
