---
published: true
layout: post
title: 'Manage Website Tags, Builds And Marketing Consent Automatically With Adobe Launch'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-website-tags-builds-and-marketing-consent-automatically-with-adobe-launch.png
date: 2026-12-11 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Adobe Launch
  - Continuous Integration Management
  - Webhook & Event Subscription Management
  - Consent & Preferences
  - Tag Management
  - Marketing Technology
---

If you run a website with marketing on it, you probably have a pile of little snippets of tracking code, called tags, that tell your analytics, advertising and personalization tools what visitors are doing. Keeping those tags organized, publishing changes safely, and remembering who said yes or no to marketing is a job that eats time every week. Adobe Launch can do that work, and it does it through an API, which means software, or an AI assistant you trust, can make the changes for you instead of someone clicking through screens. I keep a profile of Adobe Launch on [APIs.io](https://apis.io/providers/adobe-launch/) if you want the full picture.

## What Adobe Launch does

Adobe Launch, which Adobe now calls Adobe Experience Platform Tags, is a tag management system. It pulls the code your marketing tools need on your site into one place, and it lets developers, partners and customers build extensions that plug more tools in. It also handles event forwarding, which sends the data your site collects onward from Adobe's servers rather than from each visitor's browser. You can learn more on [Adobe's website](https://www.adobe.com/).

## What you can get done

### Build and publish your tag library

The [Continuous Integration Management](https://apis.io/capabilities/continuous-integration-management/) capability is about taking the changes you have made to your tags and compiling them into a finished package, a build, that can go live on your site. It means you can publish tag changes on a schedule, check whether they worked, and push a good version out again without starting over.

- `POST /libraries/{LIBRARY_ID}/builds` kicks off a new build of a tag library.
- `GET /builds/{BUILD_ID}` checks the status of a build so you know whether it succeeded.
- `GET /libraries/{LIBRARY_ID}/builds` lists every build made from a library, so you can spot the failed ones.
- `PATCH /builds/{BUILD_ID}` republishes an existing build without rebuilding it.
- `POST /libraries/{libraryId}/builds` compiles an event forwarding library into a build you can deploy.

### Get notified when something changes

The [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/) capability lets you be told when something happens in your tags setup. A webhook, or callback here, is simply a web address Adobe calls when an event happens, so your own systems can react, log it, or alert someone.

- `POST /properties/{PROPERTY_ID}/callbacks` registers a new callback on a tags property.
- `GET /properties/{PROPERTY_ID}/callbacks` lists the callbacks registered on a property.
- `GET /callbacks/{CALLBACK_ID}` shows a callback's address and which events it listens for.
- `PATCH /callbacks/{CALLBACK_ID}` points a callback at a new address or changes what it listens for.
- `DELETE /callbacks/{CALLBACK_ID}` stops a callback from firing.

### Record marketing consent

The [Consent & Preferences](https://apis.io/capabilities/consent-preferences/) capability is about keeping track of what each visitor agreed to. When someone opts in or out of marketing, you can record that choice so the rest of your tools respect it.

- `POST /v1/privacy/set-consent` records a visitor's marketing consent preferences through Adobe's Edge Network.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish one bigger job. Adobe Launch has 13 of them described on APIs.io, and these are some of the most useful:

- [Build a Library and Poll for Completion](https://apis.io/arazzos/adobe-launch/adobe-launch-library-build-and-poll-workflow/) creates a library, adds a rule, starts a build, and checks it until it finishes.
- [Audit a Property's Contents](https://apis.io/arazzos/adobe-launch/adobe-launch-audit-property-contents-workflow/) reads a property and takes inventory of its rules, data elements and installed extensions.
- [Bootstrap a Property with a Rule](https://apis.io/arazzos/adobe-launch/adobe-launch-bootstrap-property-rule-workflow/) stands up a new tags property with a first rule in it.
- [Bootstrap an Event Forwarding Property](https://apis.io/arazzos/adobe-launch/adobe-launch-bootstrap-event-forwarding-workflow/) creates a server-side property, then adds a rule and a data element.
- [Install an Extension from a Package](https://apis.io/arazzos/adobe-launch/adobe-launch-install-extension-workflow/) finds an extension by name, installs it, and confirms it is there.
- [Create an Event Forwarding Secret](https://apis.io/arazzos/adobe-launch/adobe-launch-create-event-forwarding-secret-workflow/) stores a secret for one environment and reads it back.

## Ask for it in plain language

We publish 36 conversational overlays for Adobe Launch. An overlay maps plain questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions it maps:

- "How can I check whether a tag build succeeded?"
- "Can I push an existing tag build out again without rebuilding?"
- "How do I get notified at my URL when something changes in a tags property?"
- "How do I stop a callback from firing to my endpoint?"
- "How do I record a visitor's opt-in or opt-out for marketing through the Edge Network?"

You can see one of them in the [App Configurations phrasing overlay](https://apis.io/overlays/adobe-launch/adobe-launch-app-configurations-api-phrasing-overlay/).

## Getting started

Adobe Launch is an enterprise product, offered as a hosted service where your software calls Adobe's endpoints. For cost, see the [pricing section on its APIs.io profile](https://apis.io/providers/adobe-launch/#pricing). Start with the [tags API overview](https://experienceleague.adobe.com/en/docs/experience-platform/tags/api/overview), then [getting started](https://experienceleague.adobe.com/en/docs/experience-platform/tags/api/getting-started) and [authentication](https://developer.adobe.com/data-collection-apis/docs/getting-started/authentication). If you forward events from the server, read the [event forwarding overview](https://experienceleague.adobe.com/en/docs/experience-platform/tags/event-forwarding/overview). On APIs.io, look at the [Builds API](https://apis.io/apis/adobe-launch/adobe-launch-builds-api/), the [Callbacks API](https://apis.io/apis/adobe-launch/adobe-launch-callbacks-api/) and the [Edge Network API](https://apis.io/apis/adobe-launch/adobe-launch-edge-network-api-api/), all from the [Adobe Launch profile](https://apis.io/providers/adobe-launch/).

If your marketing team keeps waiting on someone to publish tag changes, hand the build workflow to whoever runs your automation and let it do the publishing.
