---
published: true
layout: post
title: 'Build And Run Company AI Agents Grounded In Your Own Documents With Dust'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/build-and-run-company-ai-agents-grounded-in-your-own-documents-with-dust.png
date: 2026-12-23 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Dust
  - Retrieval & Embeddings
  - Artificial Intelligence Management
  - Enterprise AI
  - Knowledge Management
---

Most teams that try AI at work hit the same wall. The chatbot is clever, but it knows nothing about your company. It has not read your support macros, your sales playbook or the policy documents sitting in a shared drive, so every answer needs a human to check it. What you actually want is an assistant that answers from your own material, that the sales team, the support team and the legal team can each shape for their own work, and that your other software can talk to. [Dust](https://apis.io/providers/dust-tt/) does this, and it does it through an API, a way for your own software, or another AI assistant acting for you, to load documents, set up agents and hold conversations without anyone clicking through a screen.

## What Dust does

[Dust](https://www.dust.tt/) is a Paris-based enterprise AI platform for building and operating teams of AI agents that share context across a company's knowledge and tools. Dust describes its audience as "AI Operators", the people who design and keep improving agent workflows across sales, support, marketing, engineering, IT, legal and recruiting. The agents are model-agnostic, meaning you can run them on OpenAI, Anthropic, Google or Mistral models, and Dust says they are grounded on company data through 100+ connectors such as Slack, Notion, GitHub, Google Drive, Salesforce and Zendesk. People reach them from a shared conversation screen, Slack, a Chrome extension or a command line, and the core platform is open source under the MIT license.

## What you can get done

### Feed your agents your own documents

The [Retrieval & Embeddings](https://apis.io/capabilities/retrieval-embeddings/) capability is the part that makes the agents worth trusting. Retrieval means the agent looks up the relevant passages in your own material before it answers, instead of relying on what the model happened to learn. In Dust that material lives in data sources, and the API lets you keep them current from whatever system owns the documents.

- `POST /api/v1/w/{wId}/spaces/{spaceId}/data_sources/{dsId}/documents/{documentId}` adds or replaces a document in a data source.
- `GET /api/v1/w/{wId}/spaces/{spaceId}/data_sources/{dsId}/documents/{documentId}` fetches one document.
- `GET /api/v1/w/{wId}/spaces/{spaceId}/data_sources/{dsId}/documents` lists the documents in a data source.
- `DELETE /api/v1/w/{wId}/spaces/{spaceId}/data_sources/{dsId}/documents/{documentId}` removes a document that is out of date.
- `GET /api/v1/w/{wId}/spaces/{spaceId}/data_sources/{dsId}/check_upsert_queue` checks how many document loads are still being processed.

### Manage your agents like any other business asset

The [Artificial Intelligence Management](https://apis.io/capabilities/artificial-intelligence-management/) capability covers the life of an agent: creating it, changing its instructions, backing it up and retiring it. That matters once you have dozens of agents and someone needs to know which ones exist and what they are told to do.

- `GET /api/v1/w/{wId}/assistant/agent_configurations` lists the agents in a workspace.
- `GET /api/v1/w/{wId}/assistant/agent_configurations/{sId}` shows one agent's instructions and tools.
- `PATCH /api/v1/w/{wId}/assistant/agent_configurations/{sId}` changes an agent's instructions or settings.
- `GET /api/v1/w/{wId}/assistant/agent_configurations/{sId}/export/yaml` exports an agent as a file you can keep as a backup.
- `POST /api/v1/w/{wId}/assistant/agent_configurations/import` creates a new agent from a definition.
- `DELETE /api/v1/w/{wId}/assistant/agent_configurations/{sId}` archives an agent so its triggers stop.

## Workflows that put it together

A workflow is a recipe of several calls made in order to finish one job. We describe these as Arazzo workflows, an open format for writing those recipes down so software can follow them.

- [Converse with an Agent](https://apis.io/arazzos/dust-tt/dust-tt-converse-with-agent-workflow/) starts a conversation, mentions an agent and waits until it answers.
- [Attach a File and Ask an Agent](https://apis.io/arazzos/dust-tt/dust-tt-attach-file-and-ask-workflow/) uploads a file and asks an agent about it.
- [Approve a Pending Agent Tool Action](https://apis.io/arazzos/dust-tt/dust-tt-approve-agent-action-workflow/) lets a person approve or reject an action an agent wants to take.
- [Create a Table and Upsert Rows](https://apis.io/arazzos/dust-tt/dust-tt-create-table-and-upsert-rows-workflow/) loads structured rows into a data source.
- [Import an Agent and Start a Conversation](https://apis.io/arazzos/dust-tt/dust-tt-import-agent-and-converse-workflow/) creates an agent from a definition and opens a conversation with it.
- [Message an Agent and Submit Feedback](https://apis.io/arazzos/dust-tt/dust-tt-message-and-submit-feedback-workflow/) sends a message, waits for the reply and records a thumbs up or down.

## Ask for it in plain language

We also publish a conversational overlay, a layer that maps everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions it maps:

- "Which agent configurations exist in my workspace?"
- "How do I change an agent's instructions or generation settings?"
- "Can I export an agent's configuration for backup?"
- "How do I add a document to a data source?"
- "How do I remove a document from a data source?"

You can see one of them in the [Dust Agents API phrasing overlay](https://apis.io/overlays/dust-tt/dust-tt-agents-api-phrasing-overlay/).

## Getting started

Dust is freemium with self-serve signup, and it is a hosted service, so you call their endpoint rather than running anything yourself. Plans are listed in the [pricing section of the Dust profile](https://apis.io/providers/dust-tt/#pricing), which starts with a Free plan at 0€. The [Dust API reference](https://docs.dust.tt/reference) is the place to read before building. On APIs.io, start from the [Dust profile](https://apis.io/providers/dust-tt/), then the [Agents API](https://apis.io/apis/dust-tt/dust-tt-agents-api/), the [Conversations API](https://apis.io/apis/dust-tt/dust-tt-conversations-api/) and the [Search API](https://apis.io/apis/dust-tt/dust-tt-search-api/).

If your team keeps asking the same questions of the same documents, load those documents into one Dust data source and point one agent at them before building anything bigger.
