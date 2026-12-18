---
published: true
layout: post
title: 'The Modern API Pricing Baseline'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-modern-api-pricing-baseline.png
date: 2026-12-29 16:00:00 +0000
author: Kin Lane
tags:
  - Pricing
  - Plans
  - Monetization
  - FinOps
  - Onboarding
---
This one came out of a bad day. My Google project got frozen for activity that looked like it had been hacked, and when it came back my keys, billing, and credits were gone. You can read [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/), which I'm treating as a call to action for API providers. While I was working through it, I kept coming back to pricing, and I wanted to give it a story of its own.

## The baseline

Here is what I consider the modern baseline for paying for an API:

1. **Create an app.**
2. **Get your keys.**
3. **Load credits.**
4. **Set your usage.**
5. **Turn on auto-renew.**

That's it. Pay for what you use. Load up $10, $20, $25, you use up to that, and if you need more you can burst. All APIs should be like that.

## Who has it and who doesn't

Google Gemini has it. The AI Studio side of Google is a more modern key management and spend management experience, what I would expect of a modern solution. A lot of these newer providers have it. A lot of the older ones don't.

When Gemini was frozen along with the rest of my project, I needed to swap out my image generation. The provider I landed on had a modern purchasing onboarding: get a key, buy credits, generate images. I was back up quickly because the buying part was an API-shaped experience, not a sales conversation or a contract.

## I run my own sites this way

This isn't just me asking providers to do something I don't. APIs.io, API Evangelist, Jobstarling, and the other agent-first sites I run all use what I'd consider a modern pay-for-what-you-use model. Load up credits, use up to that, burst if you need to. I modeled my own APIs on it because it's the model that works for a consumer who might be a person or might be an agent.

## Then give me an API for my spend

The baseline gets me in the door. What comes next is being able to manage that spend programmatically. I should have an API to manage my spend, tag it, and do a kind of FinOps across all the APIs I use.

Right now I can't. I'm spending roughly $100 every two or three months on images across API Evangelist and APIs.io, but I really don't have much visibility into that, let alone an API to see it, pull it, report on it, and manage it. I can't segment what I'm spending with Claude or ChatGPT by area. How much am I spending on images every month? I honestly can't tell you without digging.

## Why this matters for agents

An agent can't negotiate an enterprise contract. It can't fill out a "contact sales" form. It can work with an app, a key, a credit balance, a usage limit, and an auto-renew setting, as long as all of those are available by API. That's why I call this the baseline. It's the minimum surface a provider needs before agentic means anything.

Alongside pricing come rate limits, SLAs, and status. Is it up? Is it down? Have I used too much? Do I need to back off? All of that should be available by API too. I'm going to keep researching which providers expose pricing plans and rate limits this way, and showcase the ones that do. If you're a provider and you're not there yet, this is the bar.
