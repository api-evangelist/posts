---
published: true
layout: post
title: "You Can Watch MCP Decide What MCP Becomes"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/you-can-watch-mcp-decide-what-mcp-becomes.png
date: 2026-12-31 17:00:00 +0000
author: Kin Lane
tags:
  - MCP
  - Standards
  - Governance
  - Specifications
  - Open Source
---

I spent some time this week on the [Model Context Protocol voting site](https://voting.modelcontextprotocol.io/), which is where the project tracks its Specification Enhancement Proposals and records how they get decided. Its homepage puts it simply: "A major change starts as a Specification Enhancement Proposal (SEP)." You can see every proposal by status, the release calendar it is working toward, which proposals are on the next Core Maintainer agenda, and the result of every recorded vote. I think it is one of the better examples I have seen of a specification making its decision-making visible, and it is worth understanding if MCP is part of your API strategy.

## How a SEP moves

The process is laid out in the [SEP guidelines](https://modelcontextprotocol.io/community/sep-guidelines). A SEP is "a design document that specifies a feature or process and explains its rationale," and its author is responsible for building consensus and recording the dissent. You need one for protocol features, breaking changes, schema changes, interoperability conventions, and process changes. Bug fixes and clarifications stay ordinary pull requests. The SEP number is the pull request number in the specification repository, which I appreciate, because it ties the proposal to the actual change.

Anyone can draft a SEP, but it needs a sponsor before it enters formal review, and most proposals start inside a working group. From there a proposal moves through draft, in-review, and then a decision: accepted, rejected, or sent back. Accepted proposals become final once the spec text, a reference implementation, and conformance work are done and merged. A proposal with no sponsor after 180 days is marked dormant and its pull request closed, and the guidelines are careful to say "Dormant is not rejected."

The vote itself belongs to the Core Maintainers. After the sponsor presents, "the sponsor opens a recorded seven-calendar-day vote and links the record from the SEP PR." Acceptance takes more than half of the Core Maintainers voting in favor, more than half against means rejection, and anything in between goes back to draft. Abstentions don't count as yes votes, and if the proposal changes materially during the vote, it goes back to review and the earlier votes don't carry over.

## What the record shows

The numbers on the site today: 25 proposed, 2 in review, 4 accepted, and 3 final. The closed polls go back to May, and several of them touch things I track closely on the [standards site](https://standards.apievangelist.com/). The [MCP Server Card](https://standards.apievangelist.com/store/mcp-server-cards/) proposal was accepted in August with 5 of 8 votes. The Skills Extension was accepted in September with 6 of 8, which matters for everyone packaging [agent skills](https://standards.apievangelist.com/store/agent-skills/). Most recent votes passed with six to eight of eight in favor. At least one in May was declined and later superseded, and one ended in a tie. Seeing the losses and the ties recorded next to the wins is what makes a record trustworthy.

The calendar is just as visible. The next release is March 30, 2027. The soft freeze is January 15, and "A SEP must be Final and merged by the soft freeze." Three proposals are scheduled for presentation at the January 6 meeting: version tags for MCP primitives, unified typed tool results, and pluggable transports. If any of those affect how you build or consume MCP servers, now is the time to read them.

## Why I care about this

I wrote at the start of December that [your standards need to be public or they won't be standard with agents](https://apievangelist.com/2026/12/01/your-standards-need-to-be-public-or-they-wont-be-standard-with-agents/). That argument was about the standards an organization applies to its own APIs, but it applies just as much to the protocols themselves. A specification that agents, platforms, and enterprises are building on needs a decision process people can read, follow, and hold to its own rules. Proposals as pull requests, a documented sponsor model, a published threshold, a seven-day recorded vote, and a calendar with a freeze date are all things I can point an enterprise architect at when they ask whether MCP is stable enough to bet on.

It is also worth being clear about what this is not. It is not a community vote. Only current Core Maintainers vote, and community input comes through working groups, pull request comments, and Discord. That is a reasonable model, and similar to how a lot of specifications work in practice, but it means influence comes from showing up in the working groups early, not from weighing in at the end. If your organization depends on MCP, someone on your team should be in the working group that covers the part you depend on.

For API providers, I'd take two things from this. First, read the SEPs that touch what you ship. Server cards, skills, typed tool results, and transports all change what your MCP server is expected to publish, and they are being decided on a fixed calendar. Second, look at this as a model for your own governance. Most of the API governance programs I see make decisions in meetings nobody else can see, with no recorded outcome and no stated threshold. MCP is showing that even a fast-moving specification can propose in the open, decide on the record, and publish what it decided. That is something every API program can copy, starting with [governing what agents see](https://apievangelist.com/2026/12/17/you-already-govern-your-apis-now-govern-what-agents-see/).
