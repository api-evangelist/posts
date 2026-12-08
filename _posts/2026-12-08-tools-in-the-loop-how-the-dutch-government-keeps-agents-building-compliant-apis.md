---
published: true
layout: post
title: 'Tools in the Loop: How the Dutch Government Keeps Agents Building Compliant APIs'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/tools-in-the-loop-how-the-dutch-government-keeps-agents-building-compliant-apis.png
date: '2026-12-08 15:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - API Governance
  - OpenAPI
  - Government
  - AI Agents
  - Standards
---
One of the talks I keep coming back to from apidays Paris was Dimitri van Hees walking through the developer ecosystem the Dutch government has built around [developer.overheid.nl](https://developer.overheid.nl/). Dimitri is the former product owner of the portal and works at [Geonovum](https://www.geonovum.nl/), a Dutch standardization organization. He opened by saying his biggest achievement was getting the OpenAPI specification onto the Netherlands' list of mandatory standards for government APIs, about eight years ago. Version 3.0 went on the list then, and he said 3.1 joins it on the first of January. That checks out: the [Forum Standaardisatie](https://www.forumstandaardisatie.nl/open-standaarden/openapi-specification) records the OBDO decision of 29 September 2026 that makes OpenAPI 3.1 "comply or explain" (pas toe of leg uit) from 1 January 2027.

That one line tells you most of what you need to know. Everything else in the talk sits on top of a standard that is required, not suggested.

## An ecosystem, not a portal

Dimitri described developer.overheid.nl as one central place for information, resources, tools and code examples from the government for developers. Over the last two or three years the team has worked on getting a whole set of tools and registries to work together, and he was clear that it is never really done, but the ecosystem is now in place. Everything they build is open source, so other governments can reuse it.

The pieces he walked through:

- **A knowledge base** built on Docusaurus, with every page also available as markdown, an llms.txt, and a widget to open content in chatbots. It is accessible by default, and he invites other organizations to fork it rather than build their own.
- **An open source register**, driven by [publiccode.yml](https://yml.publiccode.tools/), which supports the Dutch policy that code paid for with tax money should be open source unless there is a good reason.
- **An [API register](https://apis.developer.overheid.nl)** you can filter by OpenAPI version and security setup. If you do not have an OpenAPI document, you are not in the register. Because OpenAPI still has no standard way to say where an API is in its lifecycle, they added two extensions to the `info` object, `x-deprecated` and `x-sunset`, each a date. The [register documentation](https://github.com/developer-overheid-nl/don-register-site/blob/main/apps/api-register/src/pages/apis/toevoegen.md) derives the status from them: no dates means active, a future date shows a warning, a past `x-deprecated` date means deprecated (still usable, no longer supported), a future `x-sunset` means it is being phased out, and a past `x-sunset` date means retired. APIs are not deleted from the register, they are retired.
- **A [schema register](https://schemas.developer.overheid.nl)** for reusable government JSON Schemas, which had just gone live with seven schemas.
- **A skills register** for agent skills, which was about to launch. He made the point that skills are written in human language, so they help developers who are learning the standards as well as agents.

## How an API gets built now

The core of the talk was a walkthrough of building a government API with an agent. You ask your agent to build an API. It finds the API skill in the skills register, which tells it the API has to follow the mandatory API design rules. You and the agent work out a small input configuration file, and the agent checks the schema register for something reusable, like an existing event schema, before inventing one.

That input file goes into the [OAS Generator](https://github.com/developer-overheid-nl/oas-generator), which turns a few lines of configuration into a boilerplate OpenAPI document that already follows the design rules, including the shared components those rules require, like the API version header. Then the [DON Checker](https://github.com/developer-overheid-nl/don-checker) (DON is short for developer.overheid.nl, and it ships on npm as `@developer-overheid-nl/don-checker`) checks the contract against the design rules and exits non-zero when it fails. From the valid OpenAPI, [code templates](https://github.com/developer-overheid-nl/codegen-templates) generate server code that already respects the design rules, in Node.js with Express, NestJS with Fastify, Go with Gin, Java with Spring Boot, Rust with Axum, and Python with FastAPI, leaving the team to write business logic. A [repository docs generator](https://github.com/developer-overheid-nl/repo-docs-generator) produces the README, licenses, contributing files and publiccode.yml, and the DON Checker validates that file too. Finally the OpenAPI location goes into the API register and the project into the open source register.

He also said the team "rediscovered the command line." The tools started as browser tools for humans, but agents need to run them, so everything now works from the terminal too, and the skills point agents at those commands.

## Tools in the loop

His main takeaway was what he called tools in the loop. We talk a lot about humans in the loop, but if an agent is doing a repetitive task that a script could do, use the script. It costs fewer tokens, leaves less room for hallucination, and gives you the same output every time. Keep generators for the things that do not need to be reinvented, keep validators in the loop to check what the agent produced, and send it back when the output is not valid. He stressed that the validators were there for human developers long before agents showed up.

He also argued for picking one answer to the endless debates. On versioning, they chose one approach so the discussion could stop, knowing they can change it later, and that it is easier to change when everyone does it the same way. Their next step is schema design rules: requiring a title and description that are not the same, and possibly adding extensions for semantics or for marking sensitive properties.

In the Q&A, someone asked about metrics. Dimitri said they do not have them yet, and that the harder problem is adoption: there is no single ministry that can tell everyone to use the tools, and "not invented here" is strong in government. His evidence was personal. After more than ten years working on APIs, he had never designed one from scratch, and with an earlier version of this tooling he had a compliant first API running within an hour.

## My take

This is the clearest example I have seen of governance working as a pipeline instead of a review board. The Dutch did not start with agents. They started by making OpenAPI mandatory, writing design rules, and building validators. When agents arrived, they had something to give them: skills that explain the rules, generators that produce the right shape, and validators that say no. The agent is just one more consumer of the same governance humans already use.

It also matches what I see in the [APIs.io](https://apis.io) catalog and the Kin Score. Machine-readable artifacts are what make everything else possible. The API register only works because every entry has an OpenAPI document, and the open source register only works because of publiccode.yml. Lifecycle status living in a custom extension is a gap the rest of us share, and I see the same gap in deprecation signals across the catalog.

I need to be upfront about OpenLint, because I am involved with it. The deck (slide 33) says the DON Checker is "built on OpenLint, the successor of Spectral," and the code backs that up: the rulesets and the checker engine depend on the `@openlint/*` packages. The team's own [blog post from 4 November 2026](https://github.com/developer-overheid-nl/don-site/blob/main/blog/2026/11/04-openlint-vervangt-spectral.md) says all of the developer.overheid.nl tooling moved from Spectral to [OpenLint](https://openlint.org), that they have been involved in the ruleset format since July, and that OpenLint was tested in July as a fork under API Commons, which is my project. On stage Dimitri went further and said they implemented OpenLint across the Dutch government, but he hedged it himself: "at least where we can and that we know of." The developer.overheid.nl part is documented; the wider rollout is his word, and I will leave it at his word. Either way, I am glad to see it running inside a government pipeline. Rules that a CLI can run are rules an agent can follow. If you are governing APIs right now, Dimitri's sequence is a good one to copy: make the standards mandatory, make the tools runnable from the command line, publish skills that point to them, and keep the validators in the loop.
