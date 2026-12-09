---
published: true
layout: post
title: 'The Other Half of Your API Contract'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-other-half-of-your-api-contract.png
date: '2026-12-23 21:00:00 +0000'
author: Kin Lane
tags:
  - Kin Score
  - AsyncAPI
  - Event-Driven
  - Fix Kits
---
Your OpenAPI describes the calls a client makes to you. That's half the conversation. The other half is what you send back on your own schedule: the webhook when an order is cancelled, the event when a device goes offline, the message on a stream or a queue.

Most providers document that half in prose. A page lists the event names. Another page shows a sample payload. The signature check is explained in a paragraph near the bottom. A developer can piece it together. An agent that has to react to an event, or a tool that has to generate a handler for it, has to guess.

## The contract for events

AsyncAPI is the contract for that side. It names each channel your events travel on, describes each message with a real payload schema, says which protocol and bindings a client needs to connect, and says how to prove the sender is you. It's also the only one of the two specifications that can describe a broker, like Kafka, MQTT or AMQP, or a WebSocket stream.

The AsyncAPI checks in the APIs.io Kin Score are worth 31 check points. Do you publish an AsyncAPI document? Is it on the 3.x line? Does it define channels? Do the messages carry payload schemas? Do the servers carry protocol bindings? Is security declared? And if you have no event surface at all, none of it counts against you.

## Where the market is

Of the providers with an event surface, 92% don't publish an AsyncAPI document. Among those who do, the gaps are smaller but real: 23% fall short on the 3.x line, 29% miss protocol bindings on their servers, and 11% have messages without payload schemas.

That tells me the hard part is starting. Once a provider has written one AsyncAPI document, most of the quality follows. The 92% are mostly providers who already send events every day and have never described them in a contract.

## What good looks like

Good looks like one document that matches what you actually send. Every event you emit has a channel. Every message has a payload schema, ideally the same schema your OpenAPI uses for the same object. The server says how to connect and the security scheme says how to verify. An agent reading it knows what can arrive, what it will look like, and whether to trust it.

If you already describe your webhooks in your OpenAPI, that's good, and it's covered by the [Typed Event Surface kit](https://kits.apievangelist.com/kits/typed-event-surface/). Keep it. An AsyncAPI document using the same schemas is the companion, not a replacement.

## What the kit gives you

The [AsyncAPI fix kit](https://kits.apievangelist.com/kits/asyncapi/) covers all six checks. It explains exactly what the scorer reads in each document, how AsyncAPI 3.0's channel message maps are handled, and what doesn't count, like a JSON file in the wrong place. It helps you inventory the events you already send, gives you a 3.0 starter document, explains how this fits with webhooks in your OpenAPI, and includes a check script that reads your document the way the scorer does.

If you already send events, it's a day or two. Buying the kit doesn't move your score. Publishing the document does, when the public pipeline reads it.

Write down the other half of the conversation. [Get the kit](https://kits.apievangelist.com/kits/asyncapi/).
