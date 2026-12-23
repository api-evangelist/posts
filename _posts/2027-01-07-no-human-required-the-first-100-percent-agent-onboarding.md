---
published: true
layout: post
title: 'No Human Required: The First 100% Agent Onboarding, and the Provider Who Built It'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/no-human-required-the-first-100-percent-agent-onboarding.png
date: 2027-01-07 15:30:00 +0000
author: Kin Lane
tags:
  - Agent Readiness
  - Kin Score
  - Onboarding
  - APIs.io
  - OAuth
  - MCP
---

I have been recording AI agents onboarding with the top API provider in a tag on [apis.io](https://apis.io), one tag at a time. The rules are simple: take whoever ranks #1 by Kin Score, give the agent a real problem, and do only the steps a human can't avoid. For fourteen episodes there has always been a human step. Sometimes it was a credit card before any access, sometimes a puzzle and an emailed code. Last time it was a console that asked which programming language I write before it would give me a key.

Episode fifteen had none. The tag was shipping, the provider was [SMKlog](https://apis.io/providers/smklog-com/), and the problem was *my agent needs shipping rates for a package.* The agent read SMKlog's API catalog, agent card, MCP server card and OAuth metadata, and every one of them was real. It asked for a quote without a key: "a pair of running shoes in the shoe box, Boston to San Francisco". Fifteen seconds later it had an estimated box and live USPS, UPS and FedEx rates. Then it registered its own OAuth client, got a token, created a checkout for the label, and cancelled it. I didn't sign up for anything. The only step SMKlog keeps for a person is paying for the label, and that's a choice I agree with.

What makes this worth more than one episode is how SMKlog got there. On September 19th its Kin Score was 2.8 and its agent readiness was zero, labelled "human-only". By November 13th it was 100, and agent readiness has since reached 86.4, the highest I have recorded. That didn't happen on its own. Dmitrii Timin at SMKlog took our findings and worked through them, and he wrote back when we were wrong. Our A2A check was applying the 0.3 rules to a 1.0 agent card. One page said "4 published contracts" and listed three. Some checks read zero for things SMKlog plainly had, like a documented cancel operation and a webhooks object. He read each zero against the rubric and the live contract, then waited for us before changing anything. The Kin Score got better because a provider took it seriously enough to argue with it.

That is the point of the Kin Score. It isn't a grade handed down. It's a list of specific, checkable things a provider can do, each one tied to a public standard: RFC 9727 for the API catalog, RFC 8414 and RFC 9728 for OAuth metadata, RFC 7591 for dynamic client registration, A2A for the agent card, MCP for tools, OpenAPI for the contract. SMKlog did them, and an agent onboarded without me. Adobe, the episode before, scored 68.4 with an API that works well behind a human-only console. The difference between those two scores was the difference between five human steps and zero.

None of this is new technology. Every piece SMKlog used is an existing standard that any provider can adopt. What it took was a provider deciding that an agent is a customer, and a score that showed what that means one check at a time. If you want to see what agent-native looks like end to end, SMKlog is the reference now, and the recording, the scorecard and the contracts are all public. If you want your own API on that path, start with your [apis.io](https://apis.io) listing. The findings are the to-do list.
