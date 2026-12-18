---
published: true
layout: post
title: 'Frozen Out of the Services You Cannot Replace'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/frozen-out-of-the-services-you-cannot-replace.png
date: 2026-12-21 16:00:00 +0000
author: Kin Lane
tags:
  - Dependencies
  - Platforms
  - Competition
  - SEO
  - API Keys
---
Last week my Google Cloud project was frozen for suspected hacking, and I wrote up the [whole story and a call to action for API providers](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/). I want to pull out one piece of it, because it stuck with me the most while I waited a full day for my appeal to go through. Not every dependency is the same, and you don't really know which ones you can live without until they are all switched off at once.

## Sorting my dependencies under pressure

When the project froze, everything that ran through it stopped. YouTube uploads. Webmaster Tools. Analytics. The Gemini calls that generate my daily blog images. I had no idea if the appeal would take hours or days, so I started sorting what I could do about each of them, and they fell into three buckets pretty quickly.

Some I can switch and do without. Some I could switch and suffer. Some, I'd be in a world of hurt.

## Switch and do without

Image generation was the easy one. I looked at Amazon and a couple of other options and landed on [fal](https://fal.ai), which had a modern purchasing onboarding. Get a key, buy some credits, get similar images. Two or three hours of casual work, maybe 25 minutes of hands-on work, and my blog images were flowing again. That is what a healthy, competitive market looks like. When one provider goes away, another one is a key and a few credits away.

## Switch and suffer

Then there are things I could move, but it would cost me. Google Analytics is the obvious one. There are definitely other things I want to use, could use, should use. But moving means migrating history, rewiring integrations, retraining habits, and losing whatever audience or data gravity has built up over the years. I could do it, but I'd feel it for months.

## A world of hurt

And then there is the stuff that can't be replaced. Search Console. Analytics. AdWords. AdSense. YouTube. Google is the SEO and search monopoly, so I have to go there. If I want to know how people find API Evangelist and APIs.io, and if I want my work to be found at all, there is no second option that matters. Nobody else holds that data about my own sites.

That is the bucket that should make all of us nervous. These aren't services I chose because they won on features. They are services I'm stuck with because they are where the audience and the signal live.

## Dependency on dominant platforms

When a provider you can replace freezes you out, it's an inconvenience. When a provider you can't replace freezes you out, it's leverage, and it's all on their side. You wait. You appeal. You hope. And as I learned when it came back, you might get unfrozen with everything deleted and no logs explaining what happened.

This is why I keep coming back to Cory Doctorow's framing of interoperability, competition, and regulation. The fal story is what competition looks like when it works. The Search Console story is what it looks like when it doesn't. And for the dominant platforms, the answer isn't asking nicely. It's standards for what a programmable, manageable API should provide, naming and shaming the ones that don't, and pushing on regulatory buttons where monopoly position lets a provider skip the basics.

## Know your buckets before the freeze

If you build on APIs, and everyone does now, sit down and sort your providers into these three buckets before something forces you to. Which ones could you swap in an afternoon? Which ones would hurt? Which ones would take you down? Then ask whether the providers in that last bucket give you any of what you'd need to survive a bad day: exportable configuration, programmatic key management, logs, and a straight answer about what happened.

Mine mostly don't. I depend on 50-60 providers, and the ones I can't replace are the ones least likely to let me automate any of it.
