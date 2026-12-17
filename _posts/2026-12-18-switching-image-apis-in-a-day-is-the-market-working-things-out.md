---
published: true
layout: post
title: 'Switching Image APIs In A Day Is The Market Working Things Out'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/switching-image-apis-in-a-day-is-the-market-working-things-out.png
date: 2026-12-18 15:00:00 +0000
author: Kin Lane
tags:
  - API Keys
  - Onboarding
  - Outages
  - Image Generation
  - API Providers
  - Discovery
---

Yesterday I wrote about [Google suspending one of my Google Cloud projects](https://apievangelist.com/2026/12/17/my-keys-were-hijacked-and-all-i-got-was-a-suspension/) over leaked keys, with no data about what happened and no way in to clean it up. One of the casualties was the Gemini key that generates the header image for every post on this blog and on [APIs.io](https://apis.io). The image call started coming back 403 permission denied, and with an appeal pending I had no idea when it would come back. I wasn't going to stop publishing while I waited, so I went looking for another image API. Here's how the day went.

## Amazon Bedrock, where I already had an account

I already run most of my world on AWS, so Amazon Bedrock was the obvious first stop. No new vendor, no new bill, and Bedrock lists Amazon's own Nova Canvas plus a whole shelf of Stability AI image models. On paper it was the easy answer.

In practice I never got a single image out of it. The text-to-image Stability models were marked Legacy and refused me because I hadn't "been actively using the model in the last 30 days." Nova Canvas wasn't listed in the regions I use. The active Stability models had never been switched on, and the model access page that used to do that has been retired in favor of automatic enablement on first call. Except the first call has to subscribe you through AWS Marketplace, and mine failed with a message about missing Marketplace permissions. I tried my CLI user, then CloudShell as my console user, then finally root on the organization's management account, which has every permission there is. Same refusal. Underneath the misleading permissions error was the real one: "Your subscription cannot be completed at this time." No reason, no next step.

That's a lot of hours for zero images from the provider I was already paying.

## Stability AI, directly

If Bedrock couldn't broker Stability's models, I figured I'd go to Stability itself. I signed up, added $25 in credits, created a key, put it in my `.env` and 1Password, and made my first calls. All three came back `410 endpoint_sunset`.

Stability AI retired its entire image API on December 10th, a week before I signed up. Every endpoint under `/v2beta/stable-image` is gone, and the API now focuses on audio. Their documentation pages and the search results still described the image endpoints as if nothing had changed, which is how I ended up handing them money for a product they no longer sell. It also probably explains why the Stability models on Bedrock were stuck in Legacy and wouldn't subscribe. I've asked for a refund.

## fal.ai, and Flux

The third try took minutes. Before signing up, I made an unauthenticated call to the Flux endpoints on fal.ai and Replicate to make sure they returned a 401 asking for a key, not a 410 telling me the product was gone. fal.ai answered, so I signed up, created a key, added $10 in credits, and was generating images a few minutes later.

I ran the same prompts side by side through three Flux models. For the API Evangelist blog, Flux Kontext won: it takes one of my existing headers as a style reference and holds the dark neon Tron-and-codex look better than a long style prompt ever did. For APIs.io, plain Flux 1.1 Pro won, because it actually illustrated each post's subject instead of copying the reference. Each image takes four to seven seconds and costs about four cents. Both pipelines were switched over, tested and committed the same afternoon, with Gemini left in as a fallback for whenever Google decides to let me back in.

## What the journey says about API providers

None of this was about image quality. All three providers can make a good picture. What decided it was everything around the model:

- **Google** couldn't tell me what happened to my keys, and wouldn't let me in to fix it.
- **Amazon** had the models but hid them behind a Marketplace subscription that failed for the most privileged account I have, with an error that named the wrong cause.
- **Stability** had shut the product down and was still taking signups and money for it, with docs that hadn't caught up.
- **fal.ai** let me check the endpoint was alive before I signed up, issued a key in one step, took a card, and worked on the first call.

When a provider makes keys hard to manage, can't explain an outage, or makes access a maze, I don't wait. I change providers. And I'm not unusual. I'm just a developer with a publishing schedule. More and more of the work like this is going to be done by agents, which will be even less patient than I am.

## The market working things out

This is what the market working things out looks like now. Not a procurement cycle, not a migration project, but an afternoon where you go from a broken dependency to a working replacement. How fast that happens depends on four things, and every one of them is in the provider's hands:

1. **Discovery.** Can I find a provider that does what I need, and tell whether its API is actually live today and not retired last week? This is what [APIs.io](https://apis.io) is for, and it's why I want machine-readable status, deprecation and sunset information on every listing.
2. **Onboarding.** Can I sign up and understand what I'm getting without talking to anyone or untangling a marketplace?
3. **Keys.** Can I get a key in one step, and later rotate, scope and revoke it just as easily, by API?
4. **Credits.** Can I put money on the account and start calling right away?

The providers who make those four things fast will pick up the customers whose providers make them slow. Every outage, suspension and sunset turns into a quick search for an alternative, and the ones who are easy to find, easy to start with and easy to pay are the ones that win it. My downtime this week was measured in hours, not days, only because one provider got all four right.
