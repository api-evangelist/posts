---
published: true
layout: post
title: 'Cite The Kin Score The Way Sulagna Sasmal Did'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/cite-the-kin-score-the-way-sulagna-sasmal-did.png
date: 2027-01-02 16:00:00 +0000
author: Kin Lane
tags:
  - Kin Score
  - Documentation
  - Banking
  - Agent Readiness
---

Sulagna Sasmal published [Developer documentation in composable banking: what is working, and why](https://sulagnasasmal.github.io/blog/posts/dev-docs-composable-banking/). It is the most careful use of the Kin Score by someone outside API Evangelist that I have read. I want to point at it and ask more of you to do the same thing.

She compares nine banking and payments companies across five layers of developer documentation: the contract, the reference, the guides, a place to try it, and the machine layer that agents read. She uses the Kin Score and Agent Readiness numbers as one input, not as the conclusion. Plaid scored 83.2 and Stripe 82.1. Temenos came in at 54.5, Razorpay at 52.0, BP at 48.8, Mambu at 37.0, Thought Machine at 34.4, Tuum at 32.1 and Constantinople at 19.4. Then she does the work the score can't do, which is argue about what the sector should look like. She suggests mapping APIs to BIAN service domains, generating everything from the spec, publishing your own llms.txt, opening a sandbox, and keeping a public breaking-changes page.

What I appreciate most is the method:

- **She dated the numbers.** She says she read the scores on 19 December 2026. The Kin Score changes as companies publish more and as the rubric changes, so a score with no date is only half a fact.
- **She noted the rubric version.** She points out that Mambu's score was calculated on an earlier version of the rubric. Few people notice that, and it matters when you put numbers side by side.
- **She said what it measures.** She describes the Kin Score as "an automated 0 to 100 rating that checks only what a company publishes openly." That is exactly right. Documentation behind a login scores low, and she treats that as part of the finding instead of a flaw to explain away.
- **She disclosed her position.** She works for a banking technology company that partners with some of the vendors she names, and she says so up front.
- **She kept the score in its lane.** In her words, the Kin Score is "reproducible and useful, but it is a score per company, not an argument about a sector." I agree. The score is evidence. The argument is hers, and it is better for it.

She also asks a question I want to answer in public: who owns the accuracy of a profile an outsider builds? Her piece started with our BP profile and its record of where each file came from. My answer is that the company does, if it wants to, and we do until it does. Every profile on [APIs.io](https://apis.io) records where each artifact came from, so you can check our work. Any provider can claim its listing, correct the facts, submit its own artifacts, or dispute a finding, and a person works every one of those requests. The goal is for the profile to be the provider's own, with us as the people who keep checking.

So here is my ask. If you write about APIs in a sector, whether banking, healthcare, logistics or anything else, use the Kin Score the way Sulagna did. Date it. Note the rubric version. Say what it can't see. Disclose where you sit. Then make the argument the number can't make on its own. Send me the link when you publish, and I will share it. When people cite the score this way, it gets better, and so do the profiles behind it.
