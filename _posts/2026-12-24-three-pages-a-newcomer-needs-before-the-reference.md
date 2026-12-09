---
published: true
layout: post
title: 'Three Pages A Newcomer Needs Before The Reference'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/three-pages-a-newcomer-needs-before-the-reference.png
date: '2026-12-24 21:00:00 +0000'
author: Kin Lane
tags:
  - Developer Experience
  - Documentation
  - Agent Readiness
  - Fix Kits
---
A developer who lands on your API wants three things, in order. They want to make one successful call. Then they want to understand how to authenticate properly. Then they want to look things up. Those are three different jobs, and they need three different pages.

Most API providers ship one of them. Usually it is the reference. Sometimes it is a single long page that tries to do all three and does none of them well. A human can push through that. They scroll, they search, they open a support ticket. An agent can't. An agent that has been asked to "get this integration working" needs to find the page that says where to start, and it needs to find it without guessing.

## What the catalog sees

When we score providers on [APIs.io](https://apis.io), we look for each of these pages on its own, declared where the scorer reads it. Across the providers each check applies to, in the scoring run of November 21st, 73% miss a getting started guide. 67% miss a page that documents authentication. 74% miss a declared API reference. Half are missing a pointer to their narrative documentation at all.

That last number surprises people. Almost every one of these companies has documentation. It just isn't declared anywhere a machine looks for it. So the catalog, and every agent that asks the catalog about you, behaves as if it isn't there.

## What good looks like

GitHub is a good model for the split. It has a [getting started guide for the REST API](https://docs.github.com/en/rest/using-the-rest-api/getting-started-with-the-rest-api?apiVersion=2022-11-28) that walks you through one call. It has separate material on authentication. It has a reference you can look things up in. Each page has one job. A newcomer knows where to go first, and so does an agent.

Stripe and Twilio do the same thing in their own ways. Each documents authentication as its own topic, apart from the reference. That sounds like a small editorial choice. In practice it is the difference between a developer making their first call in five minutes and a developer giving up on the second page.

None of this needs a new product or a platform migration. It is writing, and then declaring what you wrote.

## Why it is worth a day

These checks are worth 21 points on the Kin Score, which is a lot for something that is mostly prose. The work is usually a day or two. You probably have the raw material already, spread across a blended page or a set of blog posts. The job is to give each of the three tasks its own page, make each page usable by someone who has never seen your API, and then list each one in your APIs.json so the catalog can find it.

## The kit

The [Developer Docs fix kit](https://kits.apievangelist.com/kits/developer-docs/) covers all of this. It gives you the exact rules the scorer runs, including which pointer types it reads and which aliases it accepts. It shows you how to find out what you already have before you write anything new. It walks through what each page needs to contain to be useful to a newcomer, with starter files you can edit, and a check you can run so you know it passes before you publish.

Buying a kit doesn't move your score. Publishing the change does, when the public pipeline reads it, the same as for everyone else. Then ask for a re-check from your provider page.

If your developers are making their first call on the reference page, that is the page to fix. [Start with the kit](https://kits.apievangelist.com/kits/developer-docs/).
