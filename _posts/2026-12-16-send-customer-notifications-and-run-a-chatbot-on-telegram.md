---
published: true
layout: post
title: 'Send Customer Notifications And Run A Chatbot On Telegram'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/send-customer-notifications-and-run-a-chatbot-on-telegram.png
date: 2026-12-16 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Telegram
  - SMS & Messaging Apps
  - Messaging
  - Chatbots
---

Plenty of small businesses already talk to customers on Telegram, usually by hand, from someone's phone. The moment you want to send an order update automatically, answer the same question for the hundredth time without typing it, or tidy up a message you posted to a group, you are looking for a bot. [Telegram](https://apis.io/providers/telegram/) lets you build one through its Bot API. An API is simply a way for software to do something on your behalf, so your store, your booking system, or an AI assistant can post, edit and remove messages in Telegram without a person in the loop.

## What Telegram does

[Telegram](https://www.telegram.org/) is a cloud-based instant messaging and voice-over-IP service. For businesses, the interesting part is the Bot API, which lets developers build bots, automate workflows, send notifications and create interactive experiences on the platform. It supports text messages, media sharing, payments, inline keyboards (buttons under a message), inline queries, webhooks (Telegram calling your system when something happens) and live location sharing.

On APIs.io the surface is broken into focused areas: the [Messaging API](https://apis.io/apis/telegram/telegram-messaging-api/) for sending messages and media, [Chat Management](https://apis.io/apis/telegram/telegram-chat-management-api/) and [Member Management](https://apis.io/apis/telegram/telegram-member-management-api/) for running groups and channels, [Invites](https://apis.io/apis/telegram/telegram-invites-api/) for invite links, [Getting Updates](https://apis.io/apis/telegram/telegram-getting-updates-api/) for receiving what customers send, and a [Payments API](https://apis.io/apis/telegram/telegram-payments-api/) for taking payment inside a chat. There is also [TDLib](https://apis.io/apis/telegram/telegram-tdlib/), a full client library for developers who want to build their own Telegram app rather than a bot.

## What you can get done

### [SMS & Messaging Apps](https://apis.io/capabilities/sms-messaging-apps/)

The capability we have mapped so far on APIs.io is programmable chat messaging, and specifically the part people forget about until they need it: fixing what you already sent. A bot that posts a price, a delivery time or an event link will eventually post the wrong one. Being able to correct it in place, rather than posting a second message that says "sorry, ignore that", keeps a customer channel clean.

- `POST /editMessageText` changes the text of a message your bot already sent.
- `POST /editMessageCaption` changes the caption on a photo or video, including switching between HTML and Markdown formatting.
- `POST /deleteMessage` removes a message your bot sent, or a service message from a chat.

Everything else a notification bot needs, from sending the first message to managing who is in the group, sits in the APIs linked above. Each method in the Bot API is a single call named after what it does, which makes it one of the more readable APIs to hand to a developer or an assistant.

## Ask for it in plain language

We publish 9 conversational overlays for Telegram on APIs.io. They map everyday questions to the call that answers them, so an AI assistant knows which operation to use. These are the kinds of things you can ask:

- "How do I change the text of a message sent by my bot?"
- "How do I change the caption of a photo or video my bot already sent?"
- "How do I delete a message my bot sent?"
- "Can I remove a service message from a chat?"

The [Telegram Chat Management API phrasing overlay](https://apis.io/overlays/telegram/telegram-chat-management-api-phrasing-overlay/) shows the same idea applied to running a group.

## Getting started

You sign yourself up, and Telegram's Bot API is free to use; our [pricing section](https://apis.io/providers/telegram/#pricing) lists a Free option at no cost. Your bot gets a token, and the [authorization guide](https://core.telegram.org/bots/api#authorizing-your-bot) explains how to use it. The [Bot API documentation](https://core.telegram.org/bots/api) is the full reference, and the [TDLib documentation](https://core.telegram.org/tdlib) covers the client library. On APIs.io, start with the [Telegram profile](https://apis.io/providers/telegram/), then the [Messaging API](https://apis.io/apis/telegram/telegram-messaging-api/) and [Message Editing API](https://apis.io/apis/telegram/telegram-message-editing-api/).

If you already answer customers on Telegram by hand, pick the one message you send most often and make that the first thing your bot sends for you.
