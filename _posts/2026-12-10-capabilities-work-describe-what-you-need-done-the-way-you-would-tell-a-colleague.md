---
published: true
layout: post
title: "Capabilities.work: Describe What You Need Done The Way You'd Tell A Colleague"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/capabilities-work-describe-what-you-need-done-the-way-you-would-tell-a-colleague.png
date: 2026-12-10 17:00:00 +0000
author: Kin Lane
tags:
  - Capabilities
  - Business
  - Agents
  - MCP
  - APIs.io
---

"What do you need to get done? Describe it the way you'd tell a colleague. We'll find the one service that does it, and help you get access."

That is the whole pitch of [capabilities.work](https://capabilities.work/), and it is the most important thing I have been working on this fall. Two weeks ago I wrote about [translating the first batch of API operations into real world capabilities](https://apievangelist.com/2026/11/25/translating-the-first-batch-of-api-operations-into-real-world-capabilities/). That first batch was 248,644 tasks from 1,926 companies. Today the site holds:

- **376,536 tasks**
- **2,632 companies**
- **774 capabilities**
- **196 business areas**
- **848 reference apps**

## Who it is for

Sixteen years of API work has mostly been aimed at developers. Developers already know what an API is and roughly which company they want. The person I have been missing is the owner, operator or manager who knows exactly what they need done, sending an invoice, checking an address, reminding a customer, refunding a payment, and has no idea there is an API for it, let alone which one.

So capabilities.work doesn't start with an API. It starts with a sentence. Type "send an invoice" and the best answer comes back as "Send Invoice," under the Invoicing & Statement Management capability, from Stripe, with Chargebee and others as alternatives. The method, path and API are still there, one click down, for whoever ends up wiring it in. But the answer leads with the job, not the endpoint.

## Five ways in

- **Tasks:** the 376,536 individual things an API can do for you, each phrased the way people ask for them.
- **Companies:** the 2,632 businesses behind those answers, each with what it is for.
- **Capabilities:** 774 business capabilities, so you can browse by "Accounts Receivable" or "Payment Initiation" instead of by vendor.
- **Business areas:** 196 areas that group those capabilities the way a business is actually organized.
- **Reference apps:** 848 blueprints answering "what does it take to build an app like this," because a lot of people start with the thing they want to run, a clinic, a store, a newsletter, rather than a single task.

## Getting access is part of the product

Finding the right API was never the whole problem. Signing up, picking a plan and getting keys is the fiddly part, and it is where most business people give up. Every answer has a "Get me set up" button, so a person can help set it up with you, usually within a business day, and a "Send to my developer" button for people who have one.

## Built for agents too

The same translation works for AI assistants. There is an MCP server at `https://capabilities.work/mcp` with `find_solution`, `get_solution` and `request_setup`, a search API, and an `llms.txt`. An agent that is asked to "get our invoices out" can find the capability, the company and the exact operation without anyone reading API documentation first.

## Where it comes from

Nothing on capabilities.work is authored there. It is a plain-language view of the APIs.io catalog: the conversational phrasing overlays, business capability maps, Arazzo workflows and application blueprints we build for every provider. When coverage grows on APIs.io, it shows up on capabilities.work on the next sync, which is why the numbers went up by more than half in two weeks. There are well over a million operations on APIs.io, so there is a lot more to translate.

## Try it

Go to [capabilities.work](https://capabilities.work/), type what you need done the way you'd say it to someone at work, and tell me where the answer is wrong or missing. If you are an API provider and you don't see your company, the fastest way in is the same as it is for the Kin Score: publish a complete OpenAPI and tell us, in plain language, what your API is for.
