---
published: true
layout: post
title: 'All In on Agentic While Blocking Automation'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/all-in-on-agentic-while-blocking-automation.png
date: 2027-01-05 16:00:00 +0000
author: Kin Lane
tags:
  - Agents
  - Automation
  - Terms of Service
  - Providers
  - Programmability
---
When my Google project was frozen recently for suspected hacking, I lost a day, and then lost every key and token I had in it. I wrote up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/) as a call to action for API providers. While I was rebuilding, my brain did the thing it always does.

## Boom, I'm the startup

I thought, well, I should just make a service that does this. A service that sets up your apps, gets your keys, rotates them, manages your spend across all the providers you depend on. And boom, I'm the startup that's going to win the game, right? That's what we all tell ourselves.

Then I thought about how I would actually implement it.

## The Mechanical Turk trap

I'd have to have a bunch of humans behind the scenes, Mechanical Turk style, responding to tickets and going to admin interfaces to sign up, put in keys, put in tokens, make changes and respond to changes. Because none of these providers will provide an API to automate any of this.

I have this problem across 50 to 60 providers that I depend on to run my business. Amazon gives you a lot more control and a lot more API access. A few others give me parts or pieces. Nobody gives me the full picture. So the middle service is either humans clicking through dashboards, or software pretending to be humans clicking through dashboards.

## Selling agentic, blocking bots

And this is the part that really gets me. These providers are simultaneously all in on programmability with their APIs, all in on agentic, and then blocking bots and automation. If you try to use the interface in any automated way, they're going to block you, and then freeze your account.

Think about that. The pitch is that agents will do the work. The reality is that the work of being a customer, creating an app, getting a key, rotating it, loading credits, checking usage, is only available through a web interface that is built to detect and stop anything that isn't a human. I don't rotate my keys at Google because the console is so hard to use, let alone automate. That is not a me problem. That is a design decision.

## Not what the promise is

I don't want to be the provider in the middle. I don't want to be some janky Mechanical Turk automated layer on top of this, setting up apps, getting keys, putting in credit cards, violating terms of service. That's not sustainable. That's not what the agentic promise is.

It really reveals how at odds the entire system is. And this isn't just small providers. The big providers are like this too, and the medium-sized ones.

## The providers have to make the change

So I keep landing in the same place I landed back in June when I went back to APIs.io full time. The providers have to make the change or it isn't going to happen. No middle layer can paper over it without breaking the rules.

If you are an API provider talking about agentic, here is the honest test: can an agent be your customer without a human? Can it create an app, get credentials, rotate them, see its usage, manage its spend, and read its logs, all by API, within your terms of service? If the answer is no, you aren't doing agentic. You are doing marketing.

The providers that close that gap are the ones I'm going to showcase, and the ones I'm going to support.
