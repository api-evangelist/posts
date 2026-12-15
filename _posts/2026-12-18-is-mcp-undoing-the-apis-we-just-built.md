---
published: true
layout: post
title: 'Is MCP Undoing the APIs We Just Built?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/is-mcp-undoing-the-apis-we-just-built.png
date: 2026-12-18 16:00:00 +0000
author: Kin Lane
tags:
  - MCP
  - Agents
  - API Strategy
  - Integration
---
I'm noticing something that worries me. When I talk with people about APIs right now, the level of understanding feels like it did around 2016. Some people are deep in it. Many are starting from scratch. The difference is that in 2016 APIs were still a thing some companies did. Now the world is built on APIs.

And just as we got a lot of those APIs built, we are in danger of undoing them.

## The shortcut

Here's the pattern. A team wants an agent to do something useful with their data. Building or improving a proper API feels slow, so they take a shortcut. They give the agent direct access to a database. Or they stand up an MCP server that talks straight to a system's internals, skipping the API layer entirely.

It works in the demo. It might even work for a while in production. But you've just thrown away most of what an API is supposed to give you: a reusable, understandable, more easily secured way to access your data and functionality. Defined inputs and outputs. Authentication and authorization. Rate limits. Versioning. Someone who owns it.

A database connection handed to an agent has none of that. Neither does an MCP server wrapped around a pile of internal calls nobody documented.

## The agent ends up behind an API anyway

What I keep telling people is that you don't actually get to skip the API. You only get to choose who builds it.

Plenty of systems can't be reached at all without an API. And even when you can reach raw data, the moment more than one agent, team, or partner needs it, you need a stable interface in front of it. So someone is going to build that interface. Either you do it, or a vendor does it for you, on their terms, at their price, with their idea of what your data means.

Either way, the agent ends up sitting behind an API. The only question is whether it's a good one you control.

## MCP isn't the problem

I want to be clear. I'm not against MCP. I think it is a useful way to present capabilities to agents, and I've written plenty about [waiting for MCP's trough of disillusionment](https://apievangelist.com/2026/11/24/waiting-for-mcps-trough-of-disillusionment/) rather than wishing it away. The best MCP servers I see are thin layers over well-designed APIs. They inherit the authentication, the schemas, the documentation, and the governance that already exist.

The problem is MCP as a replacement for the API instead of a layer on top of it. When MCP becomes the excuse to skip the hard work, you end up with a new generation of integrations that are just as messy and insecure as the ones APIs were supposed to fix.

## Back to basics, quickly

So if we are back to 2016-level understanding, we need to do the 2016 work again, but faster. That means:

- Know what APIs you already have before building new paths around them.
- Put new agent access through the API layer, not around it.
- Make your MCP servers wrap APIs, not databases.
- Govern the agent layer with the same rules as the API layer.

None of this is new. That's kind of the point. We already know how to do this. We have the specifications, the patterns, and the tooling. On [APIs.io](https://apis.io) I see providers who did this work years ago, and they are the ones who are easiest to put agents on top of today.

Don't let the agent moment talk you out of the foundation that makes agents work.
