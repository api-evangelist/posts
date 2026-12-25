---
published: true
layout: post
title: 'Search The Web And Research Companies For Your AI Tools With Exa'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/search-the-web-and-research-companies-for-your-ai-tools-with-exa.png
date: 2026-12-25 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Exa
  - Web Data
  - Agent Infrastructure & Agentic Commerce
  - Webhook & Event Subscription Management
  - Artificial Intelligence
  - Search
---

If you are building an AI assistant for your business, or just want a reliable way to pull fresh information off the web into a spreadsheet or a report, you quickly find that ordinary search pages are made for people, not software. You want the results, the text of the pages, and ideally a cited answer, all in a form a program can use. [Exa](https://apis.io/providers/exa-ai/) offers exactly that through an API, a way for software, or an AI assistant working for you, to send a question and get structured results back.

## What Exa does

Exa describes itself as a web search API and AI research platform built for large language models and agents. It offers both meaning-based and keyword search across the open web, with short highlights instead of whole pages, structured outputs, and specialised searches for code, companies, news, people, research and financials. Around the core Search, Contents and Answer endpoints, it adds Research (longer, deeper research that runs in the background), Agent (managed multi-step agents), Monitors (searches that run on a schedule and tell you what changed) and Websets (curated collections of results you can enrich with extra columns). More at [exa.ai](https://www.exa.ai/).

## What you can get done

### [Web Data](https://apis.io/capabilities/web-data/)

The everyday job: find what is out there and read it. A sales team can find companies that match a description, a marketer can track coverage of a topic, and an assistant can ground its answers in real pages.

- `POST /search` searches the web with a query written the way you would describe what you want.
- `POST /contents` gets the full text of a list of web pages.
- `POST /v0/websets` creates a Webset, a saved collection that starts searching and gathering results right away.
- `GET /v0/websets` lists the Websets you have created.
- `POST /v0/websets/{webset}/searches` adds another search to an existing Webset.

### [Agent Infrastructure & Agentic Commerce](https://apis.io/capabilities/agent-infrastructure-agentic-commerce/)

Sometimes one search is not enough and you want a hosted agent to do the digging across many steps and report back.

- `POST /agent/runs` starts an Agent run to answer a question for you.
- `GET /agent/runs/{id}` gets what the Agent returned.
- `GET /agent/runs` lists the runs your team has started.
- `POST /agent/runs/{id}/cancel` cancels a run that is still queued or running.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message Exa sends to your system when something happens, so you do not have to keep checking.

- `POST /v0/webhooks` creates a webhook so you are notified when certain events happen.
- `PATCH /v0/webhooks/{id}` changes the address it posts to or the events it covers.
- `GET /v0/webhooks/{id}/attempts` shows whether your webhook actually reached your system.

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

Keep control of who can spend on your account.

- `POST /api-keys` creates a new API key for your team.
- `GET /api-keys/{id}/usage` shows what a particular key has cost you.
- `DELETE /api-keys/{id}` revokes a key your team no longer uses.

## Workflows that put it together

A workflow is a recipe of several calls in order, written in a standard format called Arazzo so software can follow it step by step.

- [Answer with Deep Sources](https://apis.io/arazzos/exa-ai/exa-ai-answer-with-deep-sources-workflow/) gets a cited answer to a question, then fetches the top source in full.
- [Create and Poll Research](https://apis.io/arazzos/exa-ai/exa-ai-create-and-poll-research-workflow/) kicks off a research task and waits until the output is ready.
- [Create Webset and List Items](https://apis.io/arazzos/exa-ai/exa-ai-create-webset-and-list-items-workflow/) builds a Webset from a search and lists what it found.
- [Enrich Webset and Poll](https://apis.io/arazzos/exa-ai/exa-ai-enrich-webset-and-poll-workflow/) adds an enrichment column to a Webset and waits for it to fill.
- [Find Similar and Fetch Contents](https://apis.io/arazzos/exa-ai/exa-ai-find-similar-and-fetch-contents-workflow/) finds pages like one you already have, then reads them.

## Ask for it in plain language

Our conversational overlays map everyday questions to the operation that answers them, so an assistant knows which call to make. These are the kinds of things you can ask:

- How do I get the full text of a web page?
- Can I limit search results to a date range?
- How do I ask an Agent to answer a question for me?
- Did my webhook actually deliver to my endpoint?
- How much has a particular API key cost me this month?

See one in full on the [Exa Agent API phrasing overlay](https://apis.io/overlays/exa-ai/exa-ai-agent-api-phrasing-overlay/).

## Getting started

Access is freemium with self-serve signup, and it is a hosted service, so you call Exa's endpoint. The Developer plan is pay as you go, and the full list is in the [pricing section of the APIs.io profile](https://apis.io/providers/exa-ai/#pricing). Exa's [search guide](https://exa.ai/docs/reference/search-api-guide), [search reference](https://exa.ai/docs/reference/search) and [contents guide](https://exa.ai/docs/reference/contents-api-guide) are the place to start.

The [Exa profile on APIs.io](https://apis.io/providers/exa-ai/) gathers everything, including the [Search API](https://apis.io/apis/exa-ai/exa-ai-search-api/), the [Contents API](https://apis.io/apis/exa-ai/exa-ai-contents-api/), the [Answer API](https://apis.io/apis/exa-ai/exa-ai-answer-api/) and the [Agent API](https://apis.io/apis/exa-ai/exa-ai-agent-api/).

Pick one question your team answers by hand every week and see how much of it a single Exa search can do.
