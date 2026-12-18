---
published: true
layout: post
title: "I Can't Segment What I Spend on APIs"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/i-cant-segment-what-i-spend-on-apis.png
date: 2026-12-31 16:00:00 +0000
author: Kin Lane
tags:
  - FinOps
  - Pricing
  - Billing
  - API Management
  - Providers
---
I spent a day recently with my Google project frozen for activity that looked like it had been hacked, which I don't doubt. I wrote up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/), and it is a call to action for API providers. One of the threads I keep pulling on from that day has nothing to do with security. It is about money.

## I don't know what my images cost

Every API Evangelist and APIs.io blog post gets a header image. For a long time those came from Gemini. When Google froze my project, the images stopped, and I went shopping for a replacement. That got me thinking about what I actually spend on images.

I think I am spending roughly $100 across the two properties every two or three months. I think. I really don't have much visibility into it, let alone an API to help me see it, pull it, report on it and manage it. How much does it cost me to generate images for API Evangelist? How much for APIs.io? I can't tell you. I have a rough number in my head and a credit card statement.

## Same problem with the models

It isn't just images. I can't segment what I'm spending on Claude in any specific area of my work. I can't segment what I'm spending on ChatGPT in any specific area. I run several properties and a bunch of different workloads, writing, research, catalog enrichment, support, and the spend all rolls up into one bucket per provider. When I want to know what a line of work costs me, I'm guessing.

When Google unfroze my project, all my keys and tokens were deleted, including the billing and credits on the Gemini side. Probably 20, 30, 40, no more than 100 dollars, but it's gone, and I don't even have any record of that. That is what spend management looks like for me today.

## What I want

I rebuilt my Google setup as separate projects, one bounded context per property and per service. That shrank the blast radius on the security side. It also made me realize I want the same boundaries on the money side. I want to say: this is image generation for API Evangelist, this is image generation for APIs.io, this is research, and see what each one costs.

So here is what I want from every API provider I depend on:

- **An API to tag spend.** Let me label keys, apps or projects with the property and the area of work they belong to.
- **An API to report on spend.** Let me pull usage and cost by those tags, on a schedule, into my own systems.
- **An API to manage spend.** Let me set budgets, load credits, cap usage and turn on auto-renew without logging into a dashboard.

Basically, let me do a kind of FinOps across all of the APIs I use, and help me automate it. I can't do that today. And it's a problem.

## The baseline is already here for some

The thing is, a lot of the newer providers already price in a way that makes this possible. Create an app, get your keys, load credits, set your usage, turn on auto-renew. Load up $10, $20, $25 and use up to that. I've modeled my own APIs at APIs.io and API Evangelist on that. I would say that's the baseline. Gemini has it. A lot of new providers have it. A lot of old ones don't.

What almost nobody has is the API on top of that baseline, the one that lets me manage the money the same way I manage the calls. If you are an API provider selling into an agentic future, your consumers are going to be running many workloads against your API at once, and they are going to need to know what each one costs. Give us the API to tag it, report on it and manage it. I'll be the first to showcase you when you do.
