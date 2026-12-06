---
published: true
layout: post
title: 'What I Produce, What I Consume, and What Runs While I Sleep'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-i-produce-what-i-consume-and-what-runs-while-i-sleep.png
date: 2026-12-10 16:00:00 +0000
author: Kin Lane
tags:
  - API Stack
  - APIs.json
  - Kin Score
  - Automation
  - AI Agents
  - Operations
---
I spend most of my days looking at other people's APIs. I score them, map them, and tell their story. This fall I turned the same lens on myself, and published the result as a [stack map of API Evangelist](https://apievangelist.com/stack/): every API my operation produces, every API it consumes, the scheduled jobs that keep it moving, and the agents and skills that do more and more of the work.

I didn't draw it by hand. A script reads the code that actually runs each of my businesses, finds every API call, and matches each one against an operation in the [APIs.io](https://apis.io) catalog. An AWS SDK command matches an operationId, an HTTP call matches a method and path, and a sign-in flow matches the OAuth URLs in a security scheme. The output is one [APIs.json](http://apisjson.org) stack per business, and every operation carries the file and line where it is called. If the code changes, the stack changes. If I can't point at the line, it isn't on the map.

## The balance

API Evangelist produces 35 APIs. It consumes 94 operations across 64 APIs from 29 providers. Counting the eight agent-first sites and APIs.io, the companies under API Evangelist produce 87 APIs and lean on 33 providers.

I expected the consuming side to be AWS, and a lot of it is. S3, DynamoDB, API Gateway, CloudWatch, Lambda and the rest are where everything runs. But the provider I call the most is GitHub, at 17 operations, because so much of what I do is a commit, an issue or a pull request. After that come LinkedIn and X, then the identity providers, YouTube, Cloudflare, and a long tail of one or two operations each. That tail is where the interesting dependencies hide. A single SoundCloud upload or a single CoinGecko lookup is still something I depend on, and until this map I couldn't have listed them all.

The other surprise was how much of that consumption doesn't come from my platforms at all. Of the 94 operations, 37 are called from the platform code behind apievangelist.com and its API. 66 are called from my operations: the skills, scheduled jobs and scripts I run the business with. Some operations are called from both. The platform is the smaller part. Most of what I consume, I consume to operate.

Every call resolves. Getting there meant adding four APIs to the catalog that I was using without them being described, the GitHub OAuth web flow, X's OAuth 1.0a, Google's OpenID Connect and LinkedIn's member identity. When your own stack shows you a gap in your own catalog, that is a good week.

## Am I as good as what I depend on?

The map puts my [Kin Score](https://github.com/api-evangelist/kin-score) beside the providers I consume, weighted by how many of their operations I call. API Evangelist scores 64.5. What it consumes averages 75.4. I am producing APIs that are weaker than the APIs I build them on, and that is an uncomfortable thing to see written down when grading APIs is the job.

It isn't true everywhere. APIs.io scores 91.9 against roughly 79 for what it consumes, and most of the agent-first sites sit in the high 80s. Two of them, the inbox and the scheduler, are in the low 50s while depending on the same providers as their siblings. So the map hands me a short to-do list: API Evangelist itself, those two sites, and two more sites that aren't scored yet. That is the balance I am after. I don't need to produce more than I consume. I need what I produce to hold up against what I rely on.

## What runs while I sleep

The part of the map I keep coming back to is the automation. 43 scheduled jobs are running, and 13 more are stopped on purpose, mostly social drips I turned off this summer. Those jobs publish the daily stories, refresh the indexes, back things up, follow providers on social, count the week's numbers and run quality checks on search.

19 of those jobs are agents. They start a headless Claude session with a skill, a prompt and a short list of tools they are allowed to use, do a day's piece of work, and exit. One of them, the engine that profiles new API providers, runs on open-source models on my own machine instead of Claude, and the map says so rather than calling everything Claude. It doesn't decide which model runs where from a list. It reads it from the job.

Behind those agents are skills. There are 117 skills in my library, and 82 of them are mine. The rest are vendor skills for AWS, Cloudflare and others that I installed rather than wrote. 15 of my skills run on a schedule. Most only run when I ask for them. Only 6 call APIs directly from their own files, because most skills orchestrate the scripts and tools that make the calls. In the last 30 days I've had 55 interactive sessions still open on this work, adding up to more than 5,000 turns. That is the human half of the operation, and it doesn't show up in any stack unless you go looking for it.

## Why I'm doing this

I've been telling people for fifteen years to know what APIs they produce and consume. The honest answer for most organizations is that nobody knows, and the inventory, if it exists, is a spreadsheet somebody kept up for a quarter. Generating the stack from the code changes that. It can't drift, because it is regenerated from what runs.

Agents make this more urgent, not less. My operation now has more automated consumers than human ones, and every one of them is calling APIs on my behalf with credentials I gave it. If I can't see what they call, I can't govern it, and I can't tell when a provider I depend on is getting worse.

Next I'm bringing the same thing to [APIs.io](https://apis.io). You will be able to import a stack like this one into your account, mark what you produce and what you consume, and score the whole thing against your own priorities, not just the default Kin Score. I'll be the first customer. The map is at [apievangelist.com/stack/](https://apievangelist.com/stack/), and it is regenerated from the code, so it will keep changing as I do.
