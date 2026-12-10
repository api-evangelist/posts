---
published: true
layout: post
title: 'APIs.io Is The Street View'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/apis-io-is-the-street-view.png
date: 2026-12-13 16:00:00 +0000
author: Kin Lane
tags:
  - APIs.io
  - Discovery
  - Standards
  - Search
  - Governance
---
I started out as a database person. I lived through the phase of my career where I believed I could model the perfect world, and that if the schema was right, everything else would follow. It took me a long time to accept that you can't. The world is messy, and the mess is where the interesting stuff is. That lesson is why [APIs.io](https://apis.io) works the way it does. It is not a master plan for the API economy. It is a street view of it.

## What is actually out there

APIs.io started as an [APIs.json](https://apisjson.org) search engine back in 2014. The domain spent most of a decade with a partner company through two acquisitions, and when I got it back I started reinvesting in it with one question: what is actually out there? As of today it holds 52,554 providers, 211,955 OpenAPI documents, 212,164 JSON Schemas, and a growing pile of MCP servers, agent cards, agent skills, rate limits, plans, deprecation policies and every other artifact I can find.

I didn't get there by designing a taxonomy and filling it in. I started with lists: the Fortune 1000, industry lists, companies that come up in the tech press. Then I pulled the companies trading on the private secondary markets, the portfolios of the top venture firms, and the analyst quadrants, because I wanted the business view and not just the developer view. Then I organized what I found into estates, because Google, Microsoft and Amazon are not one provider each, and acquisitions matter. The tag vocabulary is at 19,624 tags. There is an RDF graph and JSON-LD behind it. All of it was derived from what providers publish, not imposed on them.

## Weights and measures, not winners

The other thing I let go of is the idea that we need a handful of protocols and patterns to rule them all. I used to think that way. Then MCP broke open, and every vendor and every consortium started shipping its own agent protocol, discovery file and onboarding scheme. My reaction now is: great, go create your standard. The good ones will sort themselves out, and I want to be the place where you can watch that happen.

That means APIs.io doesn't tell you what the best API is. It gives you the inventory and the weights and measures. The [Kin Score](https://apis.io) rates every provider across facets: the contract, documentation, onboarding, security, governance, agent readiness. You can dial in what matters to you. If schema quality is what you care about, filter on that. If it's onboarding, look there. I'm not the source of truth for any of these things. I'm the street map.

Street mapping also means calling out what's actually there. When a new agent protocol announces hundreds of adopters, I go look at the files. A lot of them are a couple of required properties and an empty array, published so the company could be listed in a directory. That's still a signal. It tells you a protocol has reach and not yet substance. You can only see it if you look at every file rather than counting the logos.

## Why the street matters to standards

Standards bodies do important work, and I'm not against them. But most of what ends up standardized started as someone solving their own problem, unilaterally, on the street. A schema somebody needed for their own API gets copied, then adopted, then argued over, and if it's lucky it finds a home in a standards body. The street view is how you see that progression while it's happening: which shapes are spreading, which patterns keep showing up independently, and which "standards" exist only in a press release.

That's what I want APIs.io to be for the people building standards: evidence of what's in use, measured the same way across tens of thousands of providers. It's also what I want it to be for everyone else. If you're picking a provider, designing an API, or wiring up an agent, you should be able to see the street as it is, not as somebody's diagram says it should be.

It's my baby. There's no venture capital behind it, and I'd like to keep it that way: an inventory, a set of measures, and an honest look at what's out there. [Search it](https://apis.io), and if your company is in it and something is wrong, tell me. That's how a street map gets better.
