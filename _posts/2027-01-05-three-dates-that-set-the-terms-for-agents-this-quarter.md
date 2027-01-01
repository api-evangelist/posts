---
published: true
layout: post
title: "Three Dates That Set the Terms for Agents This Quarter"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/three-dates-that-set-the-terms-for-agents-this-quarter.png
date: 2027-01-05 16:00:00 +0000
author: Kin Lane
tags:
  - Agents
  - Banking
  - Regulation
  - Terms of Service
  - Authentication
  - APIs
---

I've been building a running list of the companies taking a position on AI agents, the ones blocking them, suing over them, or opening a door for them. Three items on that list land in the first quarter of 2027, and together they tell you a lot about where agent access is heading: a bank, an ad platform, and a regulator.

## January 1: Chase asks who is holding the device

Chase's [Online Services Agreement](https://static.chasecdn.com/content/dam/legal-agreements/library/en/colsa1a_la/versions/colsa1a_la.pdf) has two dates in its header, and it is worth being precise about them. The agent language took effect on October 27, 2026. It says third parties "including External AI, automated tools, or data aggregators" may not use a customer's login credentials to get into the digital platforms. In the same breath it says Chase permits third-party applications and tools, "including External AI, to access customer account data through approved application programming interfaces ("APIs") with your authorization." If a customer lets an agent in anyway, the agreement treats the agent's actions "as if you personally took or gave those actions or instructions," and the indemnity covers actions "that were not within the scope of your agent's authority."

What starts January 1 is the identity piece: Chase may require customers to download its mobile app and use a Trusted Device to verify who they are, and may deny access until they do. Put the two together and the shape is clear. Sharing your password with an agent is out. Proving it is really you, on a device Chase recognizes, is in. Agents are welcome through approved APIs, and if you let one in through the front door, its mistakes are yours.

I don't read that as anti-agent. I read it as a bank saying the screen-scraping era is over for agents the same way it ended for data aggregators, and pointing at the API as the way in. That is the part I want every provider to copy, with one addition: publish how an agent gets to that approved API, so the door is something an agent can actually find.

## January: Google's ad platforms want the official APIs

Google reportedly emailed advertisers in December saying its ad platform policies, covering Ad Manager, Display & Video 360, Search Ads 360, Campaign Manager 360 and Authorized Buyers, will bar autonomous browsers and AI agents "except as expressly permitted by Google" starting this month, and point people to the official APIs instead. Google Ads itself is not covered. I want to be careful here. I didn't find the new language on Google's [published platform policy page](https://support.google.com/platformspolicy/answer/3013851), which still shows a 2025 update date, and I didn't find an exact effective day. So treat this one as reported until the policy text goes live.

Even so, the direction matches Chase. Don't drive our screens with an agent. Use the API. The difference is that ad platforms already have deep APIs, so the ask is reasonable. The test is whether everything an agent needs is actually available through those APIs, or whether the browser was how people got around the gaps.

## February 16: New York wants to hear from you

The New York Department of Financial Services issued a [request for information on consumer-facing agentic AI](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI) on December 3, and responses are due February 16. It asks about how agentic AI is being used for consumer finance, how data is used and trained on, how institutions tell agent actions apart from human ones, verify authorization, and monitor for fraud, and about cybersecurity and consumer protections. Responses go to innovation@dfs.ny.gov with the subject line "Request for Information Regarding Agentic AI."

This lines up with what Federal Reserve Governor Michael Barr said in Milan in November. In [his remarks](https://www.federalreserve.gov/newsevents/speech/files/barr20261116a.pdf), he said "major banks now report finding AI agents attempting to take actions in retail customer accounts, without the bank being able to verify authenticity, consent, and alignment with customer instructions," and called for strict authentication, explicit consent for specific actions, and technical controls limiting what agents can do.

If you build agents, APIs, or the identity layer between them, I'd send DFS a response. Most of its questions have an answer that already exists as a standard: [OAuth protected resource metadata](https://standards.apievangelist.com/store/protected-resource-metadata/) and [dynamic client registration](https://standards.apievangelist.com/store/dynamic-client-registration/) for getting in, delegated and scoped tokens for acting on someone's behalf, [Web Bot Auth](https://standards.apievangelist.com/store/web-bot-auth/) for knowing which agent is calling, and the [Personal Agent Protocol](https://standards.apievangelist.com/store/personal-agent-protocol/) for a person's own agent. We measure adoption of each of these across [APIs.io](https://apis.io). A regulator asking how to verify an agent's authorization should hear that the answer is mostly built, and mostly not deployed.

## What the three have in common

A bank, an ad platform and a regulator are all converging on the same point: an agent pretending to be a person, with the person's credentials, in a screen built for a person, is the problem. The fix each of them reaches for is an identified agent using an API, with authority the customer granted and the provider can check. I wrote about that in [who was the agent acting for](https://apievangelist.com/2026/12/19/who-was-the-agent-acting-for/), and these dates are the first deadlines attached to it.

My advice for the quarter: if you're a provider, publish the API door and make it discoverable before your terms close the screen door. If you're building agents, move off credential sharing and browser automation now, because January 1 is already behind us. And if you have a view on how agents should be authorized in consumer finance, you have until February 16 to tell New York.
