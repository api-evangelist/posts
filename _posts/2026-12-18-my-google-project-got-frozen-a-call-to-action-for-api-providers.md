---
published: true
layout: post
title: 'My Google Project Got Frozen: A Call to Action for API Providers'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/my-google-project-got-frozen-a-call-to-action-for-api-providers.png
date: 2026-12-18 17:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - API Keys
  - Security
  - Pricing
  - FinOps
  - Agents
  - Regulation
---
My Google Cloud project got frozen this week. Google detected activity that looked similar to it being hacked, which I don't doubt. I'm going to be transparent about it, because what happened next is a pretty good map of everything that is broken about how API providers let us manage our keys, our tokens, and our spend. And I think it is something API providers need to hear.

## One project doing a myriad of things

I had one Google project with multiple API keys and OAuth clients doing a myriad of things. YouTube uploads. Webmaster Tools. Analytics. The Gemini calls that generate the images for my blog posts every day. The Google developer console is very, very difficult to use, so I don't rotate things, I don't change things up, it's all manual. If I can expand an existing token, key, or client to do what I need, I do that.

That is not a confession of laziness so much as an honest description of what the console trains you to do. Navigation disappears. New projects take minutes to show up. And let alone I can't automate it. That's the part that really gets me.

When the project froze, everything stopped. Even Gemini froze, and its key lives over in AI Studio, which actually has more modern key management and spend management, what I would expect of a modern solution. It didn't matter. It all went down together.

## Swapping out what I could

I appealed, with no idea whether it would take hours or days. It took the full day. While I waited I looked at Amazon and a couple of other image options, and landed on [fal](https://fal.ai), which had a modern purchasing onboarding. Get a key, buy some credits, get similar images. That took two or three hours of casual work, and maybe 25 minutes of hands-on work.

But some things can't be swapped out. Search Console, Analytics, AdWords, AdSense, YouTube. Google is the SEO and search monopoly, so I have to go there. Some I can switch and do without. Some I could switch and suffer. Some, I'd be in a world of hurt.

## Unfrozen, and everything was gone

The appeal went through. But all my tokens and keys were just deleted. The Gemini key. The billing. The credits, probably 20, 30, 40, no more than 100 dollars, but it's gone, and I don't even have any record of it. I don't have access to any of the logs of what happened. Did I do something wrong? Did something get hacked? It's all gone.

I had my keys in 1Password, and I had Claude help me parse which tokens, client IDs, secrets, and scopes did what. So I rebuilt quickly, and this time I split things into separate projects. A Google login project for APIs.io and one for API Evangelist. A YouTube project for each. One SEO project for Ads keywords, Analytics, and Search Console across all my domains. One for Gmail and Calendar. And the Gemini key kept on its own. It took about three or four hours. The blast radius is smaller. But if for some reason they all get out, I still have to set them all up again by hand.

## What I should be able to do

Here is the wish list, and none of it is exotic:

- **Export** everything I have set up as a machine-readable artifact.
- **Create projects**, bounded contexts, whatever you want to call them, through an API.
- **Add clients and keys**, search for services, add them, and set **scopes**, programmatically.
- **Rotate** automatically. Just frickin' turn them over every week.
- **Expire** keys in 30, 60, or 90 days, not a year, let alone in perpetuity.
- See **usage**, and when a key was last used.
- Read **logs** programmatically.
- Get **webhooks** when something strange is happening.

## Now multiply it by 50 or 60

That is one provider. I have the same problem across 50-60 providers I depend on. Amazon is the exception, it is actually pretty robust and gives me a lot more API access. Anthropic, OpenAI, and Cloudflare each offer pieces. But none of this exists at scale. And I don't understand how any top-tier provider, let alone a mid or low-tier startup, can say we're going to do agentic at scale without any of this in place. Sorry, it's just not possible.

## Certification runs into the same wall

It gets worse when you look at what I'm doing with [APIs.io](https://apis.io). I'm at about 50,000 companies, 250,000 APIs, and 1.3 million operations. The plan is to onboard with as many APIs as I can each day, get an app and a key, make a Hello World call, then iterate through the APIs and certify them. That is valuable to me, and potentially to the provider and other consumers.

But then what? I can't rotate the keys. Every provider is different. Is it a project? Is it an app? Can I set up OAuth clients? Can I just set up keys? Hundreds or thousands of tokens end up in 1Password and `.env` files, managed by hand. Certification at scale needs key management at scale, and it isn't there.

## Cost, sandboxes, and credits

Ideally every provider would have a sandbox, so I could sign up and get a token and key without any billing relationship. That's not the case. I loaded $25 in credits with an image generation provider, found out the API was deprecated, and they wouldn't refund it. I need budget management across all of this. I can't see what images cost me per property, or segment my Claude and ChatGPT spend by area of work. I want to tag spend and do a kind of FinOps across every provider.

## The modern pricing baseline

My own agent-first sites already work this way: a modern pay for what you use. Load up $10, $20, $25, and use up to that. Create an app, get your keys, load credits, set your usage, turn on auto-renew. That is the baseline. All APIs should be like that. And then there should be an API to manage my spend on top of it.

## The Mechanical Turk trap

The obvious response is, boom, I'm the startup that's going to win the game by building this layer, right? That's what we all tell ourselves. But it would mean a bunch of humans behind the scenes, Mechanical Turk style, because none of these providers will provide an API to automate any of this. And they are simultaneously all in on programmability, all in on agentic, and then blocking bots and automation. They're going to block you and then freeze your account.

I don't want to be some janky Mechanical Turk automation layer violating terms of service. That's not sustainable. That's not what the agentic promise is. The providers have to make the change, or it ain't gonna happen.

## Standards, name and shame, and regulation

So the path is to standardize what these APIs should look like, and track who has them: pricing plans, rate limits, SLAs, status (is it up, is it down, have I used too much, do I need to back off), billing, invoicing, logging, keys, tokens, and rotation. Then I'm going to incentivize, name and shame, and provide providers with the standards. May the best, newest, most modern providers win. I'll showcase the exemplars. And for the laggards using their monopoly position, I'm going to push on regulatory buttons and help inform regulatory action against anti-competitive behavior.

The playbook comes from Cory Doctorow's work on enshittification: interoperability, competition, and regulation. APIs.io discovery is the interoperability. API Evangelist governance and the Kin Score create the competition, shifting the inventory toward what is programmable. Regulation is for the ones who won't move.

## Programmable surface area

I don't really believe in the whole agentic thing. I believe the surface area of businesses should be programmable. I've held that belief since 2010. Keys, scopes, rotation, usage, logs, and spend are part of that surface area, and right now most of it is locked behind consoles that can't be automated.

## A call to action for API providers

If you are an API provider, here is what I'm asking you to do:

1. Give me an API to create projects, apps, clients, and keys, and to set scopes.
2. Let me export my configuration as a machine-readable artifact.
3. Let me rotate and expire keys automatically, on my schedule.
4. Show me usage and last-used dates, and give me logs and webhooks programmatically.
5. Offer a sandbox with no billing relationship, plus pay-as-you-go credits, usage limits, and auto-renew.
6. Give me an API for my spend that I can tag and segment.
7. Publish your pricing plans, rate limits, SLAs, and status in a machine-readable way.

Do this and I'll showcase you. Don't, and I'll name you right alongside the ones who did. The ones who make their surface area programmable are the ones who are gonna win, and they are the ones I'm going to support.
