---
published: true
layout: post
title: 'Publish Site Content And Run A Customer Community With Salesforce Experience Cloud'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/publish-site-content-and-run-a-customer-community-with-salesforce-experience-cloud.png
date: 2026-12-31 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Salesforce Experience Cloud
  - Content Management
  - Social Networks & Community
  - Content Marketing Management
  - Customer Portal
  - Community
---

If you run a customer portal, a partner portal or a support community, a lot of the work is keeping it fed. Articles need to be written, published and updated. The same content needs to show up in your app, your site and your help center. Posts in the community need answers, and some of them need to come down. Doing all of that by hand inside an admin screen gets old fast. [Salesforce Experience Cloud](https://apis.io/providers/salesforce-experience-cloud/) does this work, and it does it through an API, which is a way for your software, or an AI assistant working for you, to ask Experience Cloud to do the job directly instead of someone clicking through the setup pages.

## What Salesforce Experience Cloud does

Experience Cloud is the part of Salesforce for building sites, communities and digital experiences on top of your CRM data. That covers content management, theming, navigation and portals powered by Lightning Web Runtime, which is the Salesforce framework for building fast, modern site pages. If your customers, partners or members already live in Salesforce, Experience Cloud is how you give them a front door. You can learn more on the [Salesforce Experience Cloud website](https://www.salesforce.com/products/experience-cloud/overview/).

## What you can get done

### Deliver published content anywhere

[Content management](https://apis.io/capabilities/content-management/) here is mostly about delivery. Once content is published, you want to pull it into a mobile app, another website or a help widget without copying and pasting. Experience Cloud organizes published content into delivery channels, and your software can query, search and fetch from those channels directly. This is what people mean by headless content: the content lives in one place and any front end can ask for it.

- `GET /cms/delivery/channels/{channelId}/contents/query` gets the published content from a delivery channel.
- `GET /cms/delivery/channels/{channelId}/contents/search` searches a channel's published content by keyword.
- `GET /cms/delivery/channels/{channelId}/contents/{contentKeyOrId}` fetches one published content item by its key or ID.
- `GET /communities/{communityId}/managed-content/delivery` gets the published content for a specific Experience Cloud site.
- `GET /communities/{communityId}/managed-content/delivery/search` searches the published content of one site.

### Write, update and publish content

[Content marketing management](https://apis.io/capabilities/content-marketing-management/) is the authoring side. Instead of building each article in the editor, your systems can create content items, revise them, and publish them to the channels you choose. That is useful when content starts somewhere else, like a product catalog, a knowledge source or a marketing team's planning tool.

- `POST /contents` creates a new article or page in the CMS.
- `GET /contents` lists the CMS content items, with filters for type, language or channel.
- `PATCH /contents/{contentId}` edits the title, body or URL name of existing content.
- `POST /contents/{contentId}/publish` publishes content so it goes live on its channels.
- `DELETE /contents/{contentId}` removes a content item.

### Keep the community conversation moving

[Social networks and community](https://apis.io/capabilities/social-networks-community/) covers the feed inside your community site. Your software can read what members are posting, post updates, reply to people and take down posts that should not be there. That makes it possible to route community questions to the right team, or post announcements without logging in.

- `GET /communities/{communityId}/chatter/feeds/news/me/feed-elements` reads the community's news feed.
- `POST /communities/{communityId}/chatter/feeds/news/me/feed-elements` posts an update to the feed.
- `GET /communities/{communityId}/chatter/feed-elements/{feedElementId}/capabilities/comments/items` lists the comments on one post.
- `POST /communities/{communityId}/chatter/feed-elements/{feedElementId}/capabilities/comments/items` replies to a post.
- `DELETE /communities/{communityId}/chatter/feed-elements/{feedElementId}` deletes a post from the feed.

## Workflows that put it together

A workflow is a recipe of several API calls run in order to finish one job. Experience Cloud's are written in Arazzo, an open format for describing those recipes, and there are 21 of them on APIs.io. A few worth starting with:

- [CMS Content Publish](https://apis.io/arazzos/salesforce-experience-cloud/salesforce-experience-cloud-cms-content-publish-workflow/) creates a content item, reads it back, then publishes it to channels.
- [CMS Content Revise and Republish](https://apis.io/arazzos/salesforce-experience-cloud/salesforce-experience-cloud-cms-content-revise-republish-workflow/) updates an existing item, then republishes it.
- [Feed Element Moderation Delete](https://apis.io/arazzos/salesforce-experience-cloud/salesforce-experience-cloud-feed-element-moderation-delete-workflow/) fetches a post, checks its comments, then deletes it.
- [Contact and Case Intake](https://apis.io/arazzos/salesforce-experience-cloud/salesforce-experience-cloud-contact-case-intake-workflow/) creates a contact, then opens a support case linked to them.
- [Branding Set Revision](https://apis.io/arazzos/salesforce-experience-cloud/salesforce-experience-cloud-branding-set-revise-workflow/) reads a site's branding set, then updates its name, description and properties.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to Experience Cloud's operations, so an assistant knows which call answers which question:

- How do I publish CMS content so it becomes live?
- How do I create a new article or page in Experience Cloud CMS?
- How do I search the published content of an Experience Cloud site?
- How do I reply to a post on my Experience Cloud community feed?
- How do I delete a post from my Experience Cloud community feed?

You can see how the mapping works in the [Channels API phrasing overlay](https://apis.io/overlays/salesforce-experience-cloud/salesforce-experience-cloud-channels-api-phrasing-overlay/).

## Getting started

Experience Cloud is a hosted service you call, with self-serve signup. For what it costs, see the [pricing section of the Experience Cloud profile](https://apis.io/providers/salesforce-experience-cloud/#pricing), which lists Salesforce Foundations at $0 as one entry point. The [Experience Cloud API documentation](https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_apis.meta/exp_cloud_apis/), the [LWR sites guide](https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/intro.htm) and the [authentication guide](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_oauth_and_connected_apps.htm) are the place to begin. On APIs.io, start with the [Experience Cloud profile](https://apis.io/providers/salesforce-experience-cloud/), then the [Content API](https://apis.io/apis/salesforce-experience-cloud/salesforce-experience-cloud-content-api/), the [Content Delivery API](https://apis.io/apis/salesforce-experience-cloud/salesforce-experience-cloud-content-delivery-api/) and the [Metadata API (Experience Cloud)](https://apis.io/apis/salesforce-experience-cloud/metadata-api-experience-cloud/). If keeping your portal's content current is where the time goes, start with the publish workflow and build out from there.
