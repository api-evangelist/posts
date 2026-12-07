---
published: true
layout: post
title: 'Do Not Turn the Crank: Designing MCP From the Outside In'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/do-not-turn-the-crank-designing-mcp-from-the-outside-in.png
date: '2026-12-11 15:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - Model Context Protocol
  - AI Gateways
  - Agent Management
  - API Management
  - AI Agents
---
One of the talks I wanted to catch at apidays Paris this month was [Mark O'Neill](https://www.gartner.com/en/experts/mark-o-neill)'s. Mark leads API research at [Gartner](https://www.gartner.com/), and before that he co-founded Vordel, one of the early API and SOA gateway companies, which was acquired in 2012. He has been watching this space as long as I have, from the vendor side and then the analyst side, so when he gets up to talk about AI and APIs I pay attention. His talk was called "AI and APIs Better Together," and a lot of it was about how much of what we are doing right now is a return to things we already learned.

## The hype cycle, with MCP at the top

Mark opened with Gartner's 2026 hype cycle for APIs. The headline is not surprising: MCP sits at the peak of inflated expectations, the spot that REST and microservices held in earlier years. Agentic commerce is down at the very start, and he pointed out that part of the reason is that we have standards for payments but not for things like price negotiation or returns. AI gateways are climbing toward the peak, with a Gartner Magic Quadrant on them about to land. GraphQL and service mesh are down in the trough, which he was careful to say does not mean people stopped using them, only that they have learned where the value is and is not.

## The consumer is where the value is

The part I liked most was Mark reaching back to the API economy of ten or twelve years ago. The lesson Gartner took from that era is that the value of an API is not found by looking at the API itself, it is found by looking at whoever is building on it. He made the point that a lot of API management focuses on the provider, when the consumer is where the value shows up. Then he updated the picture for 2026: the consumer is now increasingly an agent. Agents consume APIs to get context and tools, and in some cases they provide APIs too.

This is the same thing I have been trying to measure with the Kin Score and the agent readiness work on [APIs.io](https://apis.io). You cannot tell whether an API is ready for an agent by reading the provider's marketing. You have to look at it from the consuming side: can it be found, does it describe itself, are the terms, rate limits and authentication knowable before you start making calls.

## Agent management is API management, plus a kill switch

Mark argued that agent management, which Gartner now has a Magic Quadrant for, looks a lot like API management. It is gateways plus a registry, the same way API management was gateways plus a catalog. Discovery, catalogs, monetization (still a stretch goal, he said, just like it was with APIs) all carry over. He also pushed back on the old habit of equating API management with the gateway. The catalog, the portal and the visibility into who is using what were always half of it, and plenty of organizations buy those from a different vendor than their gateway, or run several gateways.

What is new is the kill switch. He said large organizations like banks managing agents want a way to shut down all of their agents, or specific ones, which is not something people talked about for APIs. The gateway also has to do much more: LLM routing, semantic caching, decisions based on the content of prompts, MCP mediation and observability. He noted the irony that gateway vendors spent years shaving latency down to milliseconds, and now people accept seconds of latency from an AI gateway, though he does not expect that to last. Gartner's surveys show much more MCP than A2A, with A2A still mostly in the Google ecosystem but growing. And he does not expect organizations to run one AI gateway any more than they ran one API gateway.

## Agent native is penalized for scale

Mark drew a useful contrast between cloud native and what he called agent native. Cloud native was about containers and scaling out without much penalty for going from a thousand instances to a hundred thousand. With agents, you are penalized for scale, because every instance costs you inference. The unit of thought shifts from the container to the sandbox the agent runs in. Containers do not go away, but the sandbox becomes the thing you design around, alongside access to inference, access to context, and the AI gateway.

## Do not turn the crank

The part I will be repeating is his reminder of ROAST, which was REST built by flipping a switch on existing SOAP services. Products let you turn a crank and your SOAP web services came out the other end as REST APIs, with the same operations and often the same SOAP namespaces still inside them. They were not the APIs you would have built if you had started from the client. His warning is that we are about to do the same thing with MCP: point a tool at your existing APIs, press a button, and call the result an MCP server. Instead, he said, design from the outside in and optimize for the agent experience. He even asked the room to come up with a good name for API-ish MCP servers.

I agree with this completely, and it is the thing I see most in the catalog. A lot of the MCP servers showing up are a thin wrapper around an OpenAPI, one tool per operation, carrying all the naming, pagination and error habits of an API that was designed for a human developer reading docs. That is better than nothing, but it is the ROAST pattern again. The governance work I do is mostly about making the API itself clear enough that whatever you generate from it is usable, and then being honest that the agent-facing layer deserves its own design pass.

## From single player to multiplayer

Mark closed with a Gartner prediction that AI has to move from single player to multiplayer. Right now adoption inside organizations is jagged: some engineers are very productive with AI and others are not, and it happens individual by individual rather than team by team. He said the way out revolves around shared context, gathering the organizational knowledge and the way people make decisions so that teams and agents can work from the same place.

That last point is where APIs come back in for me. Shared context does not happen by itself. It happens through well-described, discoverable, governed interfaces that both people and agents can rely on. Mark's talk was a good reminder that we have done most of this before, and that the shortcuts we regretted last time are still sitting right there, waiting for us to turn the crank again.
