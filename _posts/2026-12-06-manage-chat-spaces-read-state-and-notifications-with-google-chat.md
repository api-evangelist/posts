---
published: true
layout: post
title: 'Manage Chat Spaces, Read State And Notifications With Google Chat'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-chat-spaces-read-state-and-notifications-with-google-chat.png
date: 2026-12-06 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Google Chat
  - In-App Chat
  - Collaboration
  - Messaging
---

If your team lives in Google Chat, you have probably wished you could tidy it up without clicking through every space by hand. Mark a busy space as read, quiet the notifications on a noisy one, reorder the sections in someone's sidebar, or pull the media people have shared into another system. Google Chat lets software do that for you through an API, which is simply a doorway that other applications, scripts or an AI assistant can call on your behalf. You do not have to be the one clicking. I keep a profile of it on [APIs.io](https://apis.io/providers/google-chat/) for anyone trying to work out what is possible.

## What Google Chat does

Google Chat is the messaging part of Google Workspace. In Google's words, the Google Chat API "enables building Chat apps that integrate with Google Chat," with access to spaces, memberships, messages, reactions, attachments and custom emojis. That covers building conversational bots, automating messaging workflows and managing the chat resources an organization accumulates over time. You can read more on the [Google website](https://www.google.com/).

A "space" is what Google calls a room or a group conversation. Most of what you can automate hangs off spaces and the people in them.

## What you can get done

### [In-App Chat](https://apis.io/capabilities/in-app-chat/)

This is the per-person side of chat: what each user has read, how they are notified, and how their conversations are organized. For a business, that means you can build tools that keep people from drowning in unread messages, set sensible notification defaults for new hires, or report on whether an important announcement space has actually been read. The operations behind it:

- `GET /v1/users/{usersId}/spaces/{spacesId}/spaceReadState` gets how far a person has read in a space.
- `PATCH /v1/users/{usersId}/spaces/{spacesId}/spaceReadState` updates that read position, for example marking a space as read.
- `GET /v1/users/{usersId}/spaces/{spacesId}/spaceNotificationSetting` looks up how someone is notified about a space.
- `PATCH /v1/users/{usersId}/spaces/{spacesId}/spaceNotificationSetting` changes those notification settings.
- `GET /v1/users/{usersId}/spaces/{spacesId}/threads/{threadsId}/threadReadState` checks whether a person has read a particular thread.
- `POST /v1/users/{usersId}/sections/{sectionsId}:position` moves a section of conversations up or down in someone's list.

Taken together, these let an internal tool or an assistant answer practical questions like "has the team seen the policy update?" and act on them, such as quieting a space during a launch week.

## Beyond the capability

The APIs on the profile spread a little wider than the one capability I have mapped so far. The [Google Chat Spaces API](https://apis.io/apis/google-chat/google-chat-spaces-api/) works with the spaces themselves, the [Chat Media API](https://apis.io/apis/google-chat/google-chat-media-api/) handles the files and images people share, the [Chat Users API](https://apis.io/apis/google-chat/google-chat-users-api/) carries the per-user state described above, and the [Custom Emojis API](https://apis.io/apis/google-chat/google-chat-custom-emojis-api/) manages the custom emoji your organization adds. If you want to pull attachments out of Chat into a document store, or roll out a set of company emoji, those are the places to look.

I could not find Arazzo workflows or conversational overlays for Google Chat yet, so there are no ready-made recipes to point at here. The individual operations are straightforward enough that most teams will compose them on their own.

## Getting started

Access is freemium, and it is a hosted service: you call Google's endpoint and Google runs everything. Chat itself comes with a Google Workspace subscription, and you can see the plans on the [pricing section of the profile](https://apis.io/providers/google-chat/#pricing).

Start with the [Google Chat API guides](https://developers.google.com/workspace/chat/api/guides), then read the [authentication and authorization guide](https://developers.google.com/workspace/chat/authenticate-authorize), because deciding whether your app acts as itself or on behalf of a user is the first real choice you will make. The [Google Chat profile on APIs.io](https://apis.io/providers/google-chat/) lists every API and links into each one.

If your team's chat has become a place where things get missed, pick the one space that matters most and try automating its read state and notifications first.
