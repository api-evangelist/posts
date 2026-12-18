---
published: true
layout: post
title: 'Interoperability, Competition, and Regulation'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/interoperability-competition-regulation.png
date: 2027-01-06 16:00:00 +0000
author: Kin Lane
tags:
  - Standards
  - Governance
  - Regulation
  - Kin Score
  - APIs.io
  - Interoperability
---
My Google project was frozen recently for activity that looked like a hack, which I don't doubt, and when it came back every key, token and credit was gone. I wrote up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/) as a call to action for API providers. This post is about what I'm going to do about it, because I don't think anyone can fix this from the outside.

## The providers have to make the change

I've thought about building a service in the middle, and I don't want to be that janky layer violating terms of service. The providers have to make the change, or it ain't gonna happen. So the job is to standardize what these APIs should look like, find out who has them, and drive providers to launch them.

## What should be an API

Here is the stack I think every provider should expose:

- **Pricing plans.** What does it cost, by API.
- **Rate limits.** How much can I use.
- **SLAs and status.** Is it up? Is it down? Have I used too much? Do I need to back off? How do I do the math around that?
- **Billing and invoicing.** Load credits, set usage, auto-renew, pull invoices.
- **Logging.** What happened with my account, especially when something goes wrong.
- **Keys, tokens and rotation.** Create, scope, expire and rotate credentials without a dashboard.

All of that should be available by API. It's got to be standards, and it's got to be providers who do it.

## Incentivize, name and shame

That is the path I took when I went back to APIs.io full time in June, and seven months later these thoughts validate that decision. We have to incentivize providers, name and shame them, provide them with the standards to move forward, and may the best provider, the newest, the most modern ones, win.

I'm going to showcase the exemplar providers, the ones who have the pricing, have the onboarding, and are actually ready for agents. That part is the fun part.

## Regulatory buttons

The other part is less fun. If you're going to be slow, be behind, and use your monopoly or dominant status to maintain control, I'm going to push on regulatory buttons. I'm going to document it. I'm going to inform regulatory action to change behavior and prevent anti-competitive behaviors from taking hold. Some of the services I depend on I can switch. Some I could switch and suffer. Some I can't switch at all. That last group is where this matters.

## Borrowing from Cory Doctorow

I took this playbook from Cory Doctorow and his work on enshittification. His remedies are interoperability, competition and regulation, and they map pretty cleanly onto what I'm building:

- **Interoperability is APIs.io discovery.** Finding out who has these APIs and making them findable and comparable across about 50,000 companies and 250,000 APIs.
- **Competition is API Evangelist governance.** Standards for what pricing, rate limits, status, billing, logging and keys should look like, so providers can compete on meeting them.
- **Regulation is the Kin Score and the documentation behind it.** A rating that shifts the inventory toward being programmable, and a public record that can inform regulators when dominant providers refuse.

None of this is new to me. It's the same argument I've been making since 2010. What's new is that every provider now says it is going agentic, and these are the exact interfaces an agent needs. I'm going to keep researching who has pricing plans, who has rate limit APIs, and how much of each provider's surface area is programmable. Then I'm going to tell you who they are.
