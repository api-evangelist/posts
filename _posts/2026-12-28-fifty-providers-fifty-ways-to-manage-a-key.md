---
published: true
layout: post
title: 'Fifty Providers, Fifty Ways to Manage a Key'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/fifty-providers-fifty-ways-to-manage-a-key.png
date: 2026-12-28 16:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - Keys
  - Onboarding
  - Consistency
  - Agents
---
When my Google project got frozen for suspected hacking and came back with every key deleted, the first thing I felt was frustration with Google. I've written up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/) as a call to action for API providers. But once I'd rebuilt everything, the bigger realization set in. Google is just one provider. I have the same problem across the 50-60 providers I depend on to run my business.

## Every provider does it differently

Each one has its own idea of what you're setting up. Is it a project? Is it an app? What is the bounded context for what I'm creating? Can I set up OAuth clients, or can I just set up keys? Can I rotate them? Can I see when they were last used? Can I set an expiration? The answer to every one of those questions changes depending on whose console I'm logged into.

So I do what everyone does. I put the keys in 1Password. I put them in .env files. I manage it all by hand. With a handful of providers that's annoying. With 50-60 it's a part-time job, and it means I don't rotate anything, because rotating means touching dozens of consoles that each work a little differently.

## Some do it better than others

I want to be fair here. Amazon is actually pretty robust in this way. I can do quite a bit through Amazon. I can rotate my keys and manage things, and they give you a lot more control and a lot more API access than most. That's what the rest should look like.

Anthropic, ChatGPT, Cloudflare, and the other services I use give me access to parts or pieces of what I want, but not the full picture. I can do some things by API and some things only in the dashboard, and the line between the two is different everywhere.

What I want is to do it consistently across all of them. I should be able to set up apps and have a bounded context across many services. I should be able to set up client IDs and tokens, rotate them, see usage, and see expiration, the same way everywhere, from one place, with a script.

## None of this exists at scale

That is the honest summary. None of this exists at scale. And I don't understand how any top-tier provider, let alone a mid or low-tier startup, can say they're going to do agentic at scale without any of this in place. Sorry, it's just not possible.

If an agent is going to onboard with your API, get credentials, and keep using them safely over time, those credentials have to be manageable by software. Not by me clicking through 50-60 different dashboards on a Sunday afternoon.

## Why I'm not building the middle layer

My brain keeps going to "I should just build a service that does this." But I'd have to have humans behind the scenes, Mechanical Turk style, logging into admin interfaces, because none of these providers will provide an API to automate any of this. And many of them block bots and automation while selling agentic. Automate their console and they'll freeze your account.

So the providers have to make the change. What I can do is standardize what key and credential management APIs should look like, document who has them, and showcase the ones doing it well. If you're one of the 50-60 I depend on, I'd love for you to be one of them.
