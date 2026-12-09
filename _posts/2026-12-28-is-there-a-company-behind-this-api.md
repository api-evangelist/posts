---
published: true
layout: post
title: 'Is There A Company Behind This API?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/is-there-a-company-behind-this-api.png
date: '2026-12-28 21:00:00 +0000'
author: Kin Lane
tags:
  - Developer Community
  - Trust
  - Discovery
  - Fix Kits
---
Before a developer builds on an API, they want to know there is a company behind it that will still be there next year. They look for a few simple signs. Where does the code live? Who do I ask when I'm stuck? What have they shipped lately? Who runs the place?

None of that is technical. All of it is usually already on the company's website. But it is scattered across the footer, the about page and a blog on a different subdomain, and nothing ties it to the API.

An agent doing the same evaluation has a harder time. It can find your reference. It has a much harder time working out that the GitHub org it found is really yours, that your support forum is the right place to ask, or that the blog it stumbled on is current. If those links are declared alongside your API, it doesn't have to guess.

## What the catalog sees

In the [APIs.io](https://apis.io) scoring run of November 21st, 66% of providers miss a declared GitHub organization. 59% miss a support channel. 46% miss a blog. 86% miss a newsroom, and 94% miss a leadership page.

For many of them, the page exists. It is just not declared where a machine looks.

## What good looks like

Twilio is a tidy example. It has a [leadership page](https://www.twilio.com/en-us/company/leadership) and a [press page](https://www.twilio.com/en-us/press), and its API contracts live in a public [GitHub repository](https://github.com/twilio/twilio-oai). GitHub has a [support site](https://support.github.com/) and a [blog](https://github.blog/). Stripe keeps a [changelog](https://docs.stripe.com/changelog) and a community on Discord. Each of these answers one of the questions above, in one click.

None of this is a big investment. It is a list of links you already have, written down in one place.

## Why it matters

I'll be honest about the points. These checks are worth 1 or 2 points each, 7 in total on the Kin Score. That isn't much. But the work is about an hour, which makes it one of the best points-per-hour fixes in the whole rubric.

And the signal matters more than the points. An API with a visible company, a visible team, a place to get help and a record of recent shipping is an API people trust. An API that is just a reference page with no context looks like it could vanish next quarter, whether or not that is true.

## The kit

The [Company & Community fix kit](https://kits.apievangelist.com/kits/company-and-community/) is one of the quickest kits in the set. It gives you the exact rules the scorer runs, including which pointer types it reads and which aliases it accepts for each page. It shows you how to gather the links you already have and declare each one so the catalog counts it. It includes a check so you know it passes before you publish.

A kit doesn't move a score. Publishing does, when the public pipeline reads it. Then request a re-check from your provider page.

If you have the pages already, this is an hour well spent. [Start with the kit](https://kits.apievangelist.com/kits/company-and-community/).
