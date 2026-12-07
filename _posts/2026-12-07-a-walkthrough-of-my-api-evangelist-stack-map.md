---
published: true
layout: post
title: 'A Walkthrough of My API Evangelist Stack Map'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/api-evangelist-stack-map-walkthrough-2026-12-07.png
date: 2026-12-07
author: Kin Lane
tags:
  - Stack Map
  - API Consumption
  - Kin Score
  - Agent Readiness
  - Walkthroughs
---
In an effort to get a handle on the amount of work that goes into managing the API Evangelist platform, which includes [APIs.io](https://apis.io), I'm producing a [stack map](https://apievangelist.com/stack/) every week. It provides a snapshot of what it takes to run API Evangelist. APIs.io sits under the API Evangelist umbrella, as do the agent-first sites I use to help me understand various modular businesses and how to make them programmable by default. I recorded a quick walkthrough of this week's map, the first in a new series of short walkthroughs of the things I am building.

<iframe width="100%" height="400" src="https://www.youtube.com/embed/_Apt0N4h7iE" title="API Evangelist Stack Map Walkthrough" frameborder="0" allowfullscreen></iframe>

To help me find a balance, I track the APIs I produce and the APIs I consume. This week that is 35 APIs produced for API Evangelist, 64 APIs consumed, and 94 operations across 29 providers, plus my platform services. Technically all of these are underneath the API Evangelist umbrella, but I track the APIs that APIs.io produces and consumes separately.

I use the [Kin Score](https://apis.io/rating/) to understand the quality of the APIs I produce as well as the ones I consume. The APIs I produce come in at 64.5, and the ones I consume average 75.4. APIs.io is doing pretty good on the composite score. Then there is agent readiness across the APIs I consume and produce, where my goal is to push them all above 50. Even some of my own APIs haven't made it above 50 yet, so the goal is to get them all toward the top end.

Below that is an inventory of the actual APIs I produce, each linking to its APIs.io profile, and all the APIs I consume, broken down into the individual operations I use by provider. If I don't use an operation, it isn't listed. I have 17 GitHub operations, 8 LinkedIn, and on down through each of the Amazon services, Cloudflare, YouTube and the rest of the APIs I consume. Then there is the base platform, the 11 AWS services I use to run what I'm building, and what I schedule: 44 scheduled operations, with a handful stopped right now, to manage and automate my system. I have 17 scheduled agents running, 55 Claude sessions, and the agent skills I use to manage all of the details, with a handful of vendor skills from Amazon, Cloudflare and others at the bottom to get done what I need to do.

There is a lot of information here, more than I can hold in my brain. It accumulates over time, and I'm using the stack map to help me manage and remember what I'm running, what I produce, and what I consume, always striking a balance between them. If you have any questions about this, or would like to map your own infrastructure this way, [let me know](https://apievangelist.com/contact/). I'm happy to strike up a design partner relationship to help you walk through and understand it.
