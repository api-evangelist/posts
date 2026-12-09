---
published: true
layout: post
title: 'The Deal Waits On The Security Review'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-deal-waits-on-the-security-review.png
date: '2026-12-25 21:00:00 +0000'
author: Kin Lane
tags:
  - Trust
  - Security
  - Compliance
  - Fix Kits
---
Nobody puts an API into production because the reference looked nice. Before that happens, somebody on the buyer's side opens a security questionnaire and starts looking for your legal and security pages. What are we agreeing to? What do you do with our data? How do we report a hole? What have you been audited against?

If those pages are easy to find, that review takes an afternoon. If they aren't, the deal waits on an email thread with your sales team, who forward it to your security team, who are busy.

Agents are starting to do the first pass of that review. A procurement agent, or a developer's assistant asked "is this vendor OK to use with customer data", goes looking for the same pages a human reviewer does. It can't send an email and wait a week. If it can't find a trust center, it says so, and you lose the comparison to a competitor who published one.

## What the catalog sees

On [APIs.io](https://apis.io), in the November 21st scoring run, 51% of providers miss a declared terms of service. 44% miss a privacy policy. 78% miss a way to report a security vulnerability. 89% have not published their compliance, and 87% have no trust center the catalog can find.

The first two are surprising, because nearly every company has terms and a privacy policy. They are linked in the footer. They just aren't declared anywhere a machine reads. The last three are a real gap. Many API providers have SOC 2 reports and a security team, and no public page that says so.

## What good looks like

Twilio is a good example. It publishes a [privacy policy](https://www.twilio.com/legal/privacy), a trust center, and a vulnerability disclosure program, and each is a page a reviewer can go straight to. Stripe does the same, with a trust center and a published way for researchers to report problems. Neither makes a reviewer hunt. Each page answers one question.

That is the whole idea. One page for terms. One for privacy. One for how to report a vulnerability. One for what you've been audited against. One trust center that ties them together. Each page says what a reviewer needs, and each one is declared.

There is a second tier here too. The scorer gives extra credit when the same information is published as data, so a machine can read your terms, your data processing and your attestations without parsing a web page. It is a newer part of the rubric, and a good way to stand out.

## The kit

These checks are worth 26 points on the Kin Score, and most of the work is gathering pages you already have. The [Trust & Legal fix kit](https://kits.apievangelist.com/kits/trust-and-legal/) gives you the exact rules, including the pointer types and aliases the scorer accepts. It covers what each page should say to satisfy a reviewer, how to publish the machine-readable versions, and a check you can run before you publish.

A kit doesn't move a score. Publishing the change does, once the public pipeline reads it, and then you can request a re-check from your provider page.

If your deals keep stalling at the security review, the pages are the fix. [Start with the kit](https://kits.apievangelist.com/kits/trust-and-legal/).
