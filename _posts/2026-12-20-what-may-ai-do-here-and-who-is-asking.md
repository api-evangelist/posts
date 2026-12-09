---
published: true
layout: post
title: 'What May AI Do Here, and Who Is Asking?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-may-ai-do-here-and-who-is-asking.png
date: '2026-12-20 13:00:00 +0000'
author: Kin Lane
tags:
  - Agent Readiness
  - AI Preferences
  - Web Bot Auth
  - Fix Kits
---
Two questions are going to sit in front of every API and every website for the next few years. The first is what AI systems may do with your content. Index it for search? Use it to answer a question? Train on it? The second is who the bot calling you actually is.

Today most providers answer neither in a form a machine can read. Their terms of service say something, in prose, on a page an agent won't parse. And they identify bots by User-Agent string, which anyone can fake in one line.

## The standards are arriving

A handful of new standards answer both questions. A `Content-Signal` or `Content-Usage` line in robots.txt states your AI usage preferences. A Web Bot Auth key directory at `/.well-known/http-message-signatures-directory` publishes the keys you sign requests with, so the systems you call can verify it was really you. It is also how you start to think about verifying the agents that call you.

The Consent & Bot Identity check on APIs.io grades what you actually deploy, not what you claim. A served key directory with real keys earns full credit. A usage line in robots.txt earns half, because a CDN default line looks the same as a deliberate policy. A pointer in your profile with nothing behind it earns nothing.

## Where the market is

This is frontier territory, which is why it's worth only 3 points. Of the 43,745 providers it applies to, 43,504 don't get full credit. 241 do. Another 3,012 get the half credit, mostly from a robots.txt line.

That's not a failing of the market. It's a market that hasn't got here yet. Which means the providers who do are setting the pattern for everyone else.

## What good looks like

[Anakin](https://apis.io/providers/anakin/), [SingleFax](https://apis.io/providers/singlefax-com/) and [Semantic Visions](https://apis.io/providers/semantic-visions-s-r-o/) are graded as deployed on APIs.io. Each serves a key directory our probe found and could verify was really there. They made a deliberate decision about bot identity and published it where machines can find it.

## What the kit gives you

The [Consent & Bot Identity fix kit](https://kits.apievangelist.com/kits/consent-identity/) covers this one check. It explains exactly what the probe reads and why a robots.txt line earns half. It helps you decide what your AI usage preferences actually are before you publish anything, gives you starter files for the preference line and the key directory, explains which profile pointers to declare, and includes a check script that tests what you serve the way the scorer does.

The files take a morning. Verifying signed agents takes longer, and the kit is honest about that. Buying it doesn't move your score. Deploying the files does, when the public probe finds them.

Decide what AI may do with your work, and say it in a way a machine can read. [Get the kit](https://kits.apievangelist.com/kits/consent-identity/).
