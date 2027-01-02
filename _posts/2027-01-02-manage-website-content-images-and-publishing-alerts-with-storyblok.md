---
published: true
layout: post
title: 'Manage Website Content, Images And Publishing Alerts With Storyblok'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-website-content-images-and-publishing-alerts-with-storyblok.png
date: 2027-01-02 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Storyblok
  - Content Management
  - Webhook & Event Subscription Management
  - Headless CMS
  - CMS
---

If you run a website, an online store or a set of marketing sites, you probably want the people writing the words and choosing the pictures to be able to do it without waiting on a developer, and you want the same content to show up on your site, your app and wherever else your customers are. Storyblok is built for that, and it exposes its content through an API, which is a way for other software, or an AI assistant, to ask Storyblok to upload an image, publish a page or tell you when something changed. I keep a profile of what Storyblok offers [on APIs.io](https://apis.io/providers/storyblok/), and this is a plain-language walk through what you can get done with it.

## What Storyblok does

Storyblok is a headless content management system (CMS) with a visual editor. "Headless" means the place you write and store content is separate from the website that displays it, so the same content can feed a website, a mobile app or anything else. Editors work in a visual editor, developers build reusable components, and Storyblok supports multiple languages and multiple sites with real-time collaboration. It offers APIs for content delivery, content management, image optimization and webhook notifications. You can learn more on the [Storyblok website](https://www.storyblok.com/).

## What you can get done

### [Content Management](https://apis.io/capabilities/content-management/)

This is the heart of it: the stories (Storyblok's name for pages and content entries) and the library of images and files that go with them. For a business, being able to manage the asset library from software means product photos, PDFs and brand images can flow in from wherever they are made, instead of being dragged in by hand.

- `GET /spaces/{space_id}/assets` lists the images and files in a space, and can narrow them to a folder or file type.
- `POST /spaces/{space_id}/assets` requests a signed address to upload a new file into the library, including into a specific folder.
- `GET /spaces/{space_id}/assets/{asset_id}` returns one asset's details, such as its CDN address and dimensions.
- `DELETE /spaces/{space_id}/assets/{asset_id}` permanently removes an asset from the library.

### [Webhook & Event Subscription Management](https://apis.io/capabilities/webhook-event-subscription-management/)

A webhook is a message Storyblok sends to an address you choose the moment something happens, such as a story being published. That is how you rebuild your site, clear a cache or tell your team in chat as soon as content goes live, without anyone checking by hand.

- `POST /spaces/{space_id}/webhook_endpoints` registers a new address to receive events, optionally signed with a secret.
- `GET /spaces/{space_id}/webhook_endpoints` lists every webhook set up for a space.
- `PUT /spaces/{space_id}/webhook_endpoints/{webhook_id}` points a webhook at a new address or changes the events it listens for.
- `DELETE /spaces/{space_id}/webhook_endpoints/{webhook_id}` stops events going to an address.

## Workflows that put it together

A workflow is a recipe of several calls made in order, written in a standard format called Arazzo so software can follow it. These are some of the Storyblok recipes I have mapped:

- [Author and Publish Story](https://apis.io/arazzos/storyblok/storyblok-author-and-publish-story-workflow/) creates a draft, reads it back, updates it and publishes it.
- [Asset to Story](https://apis.io/arazzos/storyblok/storyblok-asset-to-story-workflow/) uploads an image, creates a story that uses it and publishes it.
- [Publish and Verify Delivery](https://apis.io/arazzos/storyblok/storyblok-publish-and-verify-delivery-workflow/) publishes a story and confirms it is live through the delivery API.
- [Build Navigation](https://apis.io/arazzos/storyblok/storyblok-build-navigation-workflow/) pulls the link tree for a folder to build a site menu.
- [Onboard Collaborator](https://apis.io/arazzos/storyblok/storyblok-onboard-collaborator-workflow/) invites a new team member with a role and confirms the invitation.
- [Component to Story](https://apis.io/arazzos/storyblok/storyblok-component-to-story-workflow/) defines a reusable component, uses it in a story and publishes.

## Ask for it in plain language

I also publish conversational overlays, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions the overlay connects to Storyblok operations:

- How do I upload a file to Storyblok's asset library?
- Which images and files are in my Storyblok space?
- How do I get Storyblok events pushed to my own URL?
- How do I point an existing webhook at a new URL?
- How do I permanently remove an image from my space?

You can see one in the [Storyblok Assets API phrasing overlay](https://apis.io/overlays/storyblok/storyblok-assets-api-phrasing-overlay/).

## Getting started

Storyblok is a hosted service you call directly, on paid plans with a free tier, and the Growth plan is listed at $99.00/mo; the rest is on the [pricing section of the APIs.io profile](https://apis.io/providers/storyblok/#pricing). Storyblok's documentation covers [webhooks](https://www.storyblok.com/docs/concepts/webhooks), its [GraphQL API](https://www.storyblok.com/docs/api/graphql) and its [image service](https://www.storyblok.com/docs/api/image-service). The [APIs.io profile](https://apis.io/providers/storyblok/) lists everything, including the [Assets API](https://apis.io/apis/storyblok/storyblok-assets-api/), the [Components API](https://apis.io/apis/storyblok/storyblok-components-api/) and [Webhooks](https://apis.io/apis/storyblok/storyblok-webhooks/). If your editors are waiting on developers to publish, start with the author-and-publish workflow and hand that job to software.
