---
published: true
layout: post
title: "Which Agents Get In Is the Next API Access Fight"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/which-agents-get-in-is-the-next-api-access-fight.png
date: 2027-01-08 16:00:00 +0000
author: Kin Lane
tags:
  - Agents
  - Standards
  - APIs.io
  - Authentication
  - Agent Readiness
  - Regulation
---

One of the 2027 predictions I read over the holidays stuck with me. It says that this year a major platform will face a competition or regulatory challenge over how it restricts independent AI agents. The examples it lays out are all from the last few months. A US court [dismissed some of Amazon's claims against Perplexity](https://www.reuters.com/legal/government/perplexity-fends-off-some-claims-amazon-lawsuit-over-ai-shopping-agents-2026-12-01/) over AI shopping agents in desktop browsers, while letting claims involving the iOS app proceed. United Airlines [announced restrictions](https://united.mediaroom.com/news-releases?item=125496) on unauthorized third-party agents, citing shared credentials, unintended bookings and account changes. Charles Schwab [said it was blocking unauthorized agents](https://content.schwab.com/web/retail/public/about-schwab/schwab_fall_business_update_transcript_10152026.pdf#page=3), and Wells Fargo's [updated online access agreement](https://www.wellsfargo.com/mobile-online-banking/updates/) reserves the right to restrict particular AI tools. Coinbase went the other way, [opening its services to third-party agents](https://www.coinbase.com/agents) through MCP and a command-line interface, with permission limits the customer controls.

On the other side, the agent platforms are building the directories and the identity layers. Anthropic opened a [Claude directory submission portal](https://claude.com/changelog/claude-directory-submission-portal) in September and introduced a [beta of Sign in with Claude](https://claude.com/changelog/sign-in-with-claude-is-now-available) for third-party services. OpenAI's [plugin submission process](https://developers.openai.com/plugins/deploy/submission) reviews listings before they are published. The prediction's closing point is the one I want to pick up: open protocols make an application technically reachable by many agents, but they don't guarantee that a provider lets every agent in, or that a platform distributes every integration.

## Blocking is what you do when you can't tell agents apart

Read the reasons the restricting companies give, and most of them are not about agents as such. Shared credentials. Bookings nobody meant to make. Account changes. Information a traveler has to acknowledge. Those are the symptoms of an agent logging in as a person, with the person's password, through a screen built for a human. When the only way in is to impersonate the customer, the provider can't see who is acting, can't scope what they can do, and can't tell a well-behaved agent from a bad one. So it blocks all of them. I wrote about this in [who was the agent acting for](https://apievangelist.com/2026/12/19/who-was-the-agent-acting-for/), and it is the same problem at a bigger scale.

Coinbase's approach is the alternative in one sentence: a published door for agents, with limits the customer sets. That is an API decision, not a legal one.

## What the catalog shows about the doors

This is where our [APIs.io](https://apis.io) and [standards](https://standards.apievangelist.com/) work gives me some numbers to stand on. We measure which agent-facing standards providers actually serve across the catalog. As of our December 7 measurement:

- About 9,786 providers have an [MCP](https://standards.apievangelist.com/store/model-context-protocol/) presence.
- About 5,795 serve [OAuth protected resource metadata](https://standards.apievangelist.com/store/protected-resource-metadata/), and about 5,569 support [dynamic client registration](https://standards.apievangelist.com/store/dynamic-client-registration/), the pieces that let an agent find the authorization server and register itself without a person filling out a form.
- About 1,669 serve an [A2A agent card](https://standards.apievangelist.com/store/agent2agent/).
- About 906 publish a [Personal Agent Protocol](https://standards.apievangelist.com/store/personal-agent-protocol/) file, the one built for a person's own agent to act with a company on their behalf.
- About 317 publish [auth.md](https://standards.apievangelist.com/store/auth-md/), and about 279 support [Web Bot Auth](https://standards.apievangelist.com/store/web-bot-auth/), where a bot proves who it is by signing its requests.

Some of those numbers are bigger than I would have guessed a year ago. But set them against a catalog of tens of thousands of providers, and the doors that let a provider know which agent is calling, for whom, and with what permissions are still the minority. The ones that tell a provider which agent is at the door, like Web Bot Auth, are the smallest of all.

## Discrimination needs a way to discriminate

The legal question in that prediction is whether platforms may discriminate between independent agents. I'd put a technical question in front of it. A provider can only make a fair, defensible decision about which agents to let in if it can tell them apart, and if what it decides is written down somewhere an agent can read. Today most providers can do neither, which is why the decisions look like blanket blocks and updated terms of service. I covered the terms side in the [terms of service for agents](https://guidance.apievangelist.com/store/terms-of-service/) guidance, and the platform side in [walled gardens and agent gates](https://guidance.apievangelist.com/store/walled-gardens/).

The pieces exist and they are standards, not products. Protected resource metadata and dynamic client registration for getting in. Delegated, scoped tokens so an agent acts for a person without holding their password. Signed requests and agent cards so the provider knows which agent it is talking to. Machine-readable terms and AI preferences so the rules are published rather than discovered in court. We track every one of these on the standards site and score them on APIs.io, and they are exactly what a regulator or a judge is going to ask about: could the provider have let agents in safely, and did it publish how?

## The distribution side is the same fight

The other half of the prediction is that the agent platforms become the new distribution channel, with submission portals, review, and sign-in. I'm not against directories. We run one. But I'd like providers to keep the source of truth on their own domain: the [API catalog](https://standards.apievangelist.com/store/api-catalog/), the agent card, the MCP server card, the APIs.json index. If the description of what you offer lives at a well-known location you control, any platform can read it and no single platform owns it. That is the same argument we made about developer portals and API marketplaces fifteen years ago, and it holds up better with agents, because agents can actually read the machine-readable version.

My advice for 2027, whether you're a bank, an airline, or a SaaS company: don't wait for a court case to decide your agent policy for you. Publish a door, make it tell you who is knocking and for whom, write down the rules in a form an agent can read, and keep the description on your own domain. The providers that do that will be the ones that get to choose which agents come in, instead of having that choice made for them.
