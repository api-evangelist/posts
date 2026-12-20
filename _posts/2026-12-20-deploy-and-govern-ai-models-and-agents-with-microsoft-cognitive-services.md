---
published: true
layout: post
title: 'Deploy And Govern AI Models And Agents With Microsoft Cognitive Services'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/deploy-and-govern-ai-models-and-agents-with-microsoft-cognitive-services.png
date: 2026-12-20 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Microsoft Cognitive Services
  - Artificial Intelligence Management
  - Agent Infrastructure & Agentic Commerce
  - Azure AI
  - Machine Learning
---

If your company has started using AI, reading documents, transcribing calls, answering customers, or running agents that take actions, the next question arrives fast: who controls it? Which models are running, which content filters are switched on, which agents are live, and who can turn one off? Microsoft Cognitive Services, now usually called Azure AI Services, lets you manage all of that through APIs, so your own tooling, or an AI assistant working on your behalf, can set it up and keep it in line instead of someone clicking through the Azure portal. I keep a profile of it on [APIs.io](https://apis.io/providers/microsoft-cognitive-services/).

## What Microsoft Cognitive Services does

Microsoft Cognitive Services provides AI APIs for vision, speech, language and access to OpenAI models, all hosted on Azure. In practice that means reading text out of images, turning speech into text and back, pulling meaning and sentiment out of written language, and calling large language models with Microsoft's enterprise controls around them. You can learn more on the [Microsoft website](https://www.microsoft.com/).

## What you can get done

I map what a provider offers into business capabilities, which are the outcomes you are after, and then to the operations, the individual API calls, that deliver them. The paths below are long because they include your Azure subscription, resource group and account; I have shortened them to the part that matters, with `.../accounts/{accountName}` standing in for the prefix.

### [Artificial Intelligence Management](https://apis.io/capabilities/artificial-intelligence-management/)

This is about running AI responsibly as a business. A *deployment* is a specific model you have switched on for your account, such as a particular language model at a particular capacity. A *RAI policy*, short for Responsible AI, is the set of content filters and blocklists that decide what that model will and will not produce. Managing these through the API means your rules are written down, repeatable, and the same in every environment.

- `GET .../accounts/{accountName}/deployments` lists the models you have deployed.
- `PUT .../accounts/{accountName}/deployments/{deploymentName}` deploys a model, or changes an existing deployment.
- `PATCH .../accounts/{accountName}/deployments/{deploymentName}` updates part of a deployment, such as its capacity.
- `GET .../accounts/{accountName}/raiPolicies` lists your content safety policies.
- `PUT .../accounts/{accountName}/raiPolicies/{raiPolicyName}` creates or updates a content safety policy.
- `DELETE .../accounts/{accountName}/raiPolicies/{raiPolicyName}` removes one.

### [Agent Infrastructure & Agentic Commerce](https://apis.io/capabilities/agent-infrastructure-agentic-commerce/)

An AI agent is software that uses a model to decide and take actions, not just answer questions. Once you have more than one, you need to know which exist, which version is live, and how to stop one quickly. Microsoft groups agents into *applications* inside a project, each with its own deployments.

- `GET .../projects/{projectName}/applications` lists the agent applications in a project.
- `PUT .../projects/{projectName}/applications/{name}` creates or updates an agent application.
- `POST .../applications/{name}/disable` switches an agent application off without deleting it.
- `POST .../applications/{name}/enable` switches it back on.
- `GET .../applications/{appName}/agentDeployments` lists the deployments of an agent application.

That disable switch is worth pointing out to anyone in the business who worries about AI: there is a clean, scriptable off button.

## The AI services themselves

The management calls sit alongside the services your teams actually use, each with its own page on APIs.io: the [Azure AI Vision API](https://apis.io/apis/microsoft-cognitive-services/vision/) for image analysis and text recognition, the [Azure AI Speech API](https://apis.io/apis/microsoft-cognitive-services/speech/) for speech-to-text, text-to-speech and translation, the [Azure AI Language API](https://apis.io/apis/microsoft-cognitive-services/language/) for sentiment, entities and summaries, and the [Azure OpenAI Service API](https://apis.io/apis/microsoft-cognitive-services/openai/) for OpenAI models.

## Getting started

This is a hosted service on Azure with self-serve signup and a free tier to start; I keep what I know about cost in the [pricing section of the profile](https://apis.io/providers/microsoft-cognitive-services/#pricing). Microsoft's own documentation is the place to begin: [Azure AI Vision](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/), [Azure AI Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/) and [Azure AI Language](https://learn.microsoft.com/en-us/azure/ai-services/language-service/). On APIs.io, start with the [Microsoft Cognitive Services profile](https://apis.io/providers/microsoft-cognitive-services/) and the [Agent Application API](https://apis.io/apis/microsoft-cognitive-services/microsoft-cognitive-services-agentapplication-api/). Before you add another model or agent, list what you already have running, and write down the content policy you want every one of them to follow.
