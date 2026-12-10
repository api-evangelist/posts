---
published: true
layout: post
title: 'What 288 API Providers Publish As Open Source'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-288-api-providers-publish-as-open-source.png
date: '2026-12-10 12:00:00 +0000'
author: Kin Lane
tags:
  - Open Source
  - Agent Readiness
  - SDKs
  - MCP
  - Agent Skills
  - Supply Chain
---
Over the last couple of weeks I have been working through the GitHub organizations of the API providers in the [APIs.io](https://apis.io) catalog. I wasn't counting stars. I wanted to know what each provider actually publishes and what any of it is worth to the developer, or the agent, trying to use their API. I looked at 288 providers and 6,738 repositories. I only counted repos that are current, original work: nothing archived, no forks, and nothing untouched in a year. For each repo I asked what it is, who it is for, whether there is a license, whether an agent could find it, install it and use it, and whether the install instructions in the README actually resolve to something real.

The per-provider results are being published as open-source artifacts alongside each provider profile. Here is what the whole sample says.

## Most of it is aimed at you

86% of the repos are meant for people outside the company. SDKs, CLIs, plugins, demos, docs, agent skills, MCP servers, Terraform providers and GitHub Actions. The rest is internal CI and infrastructure that happens to be public. API providers are mostly publishing for their consumers, which is good to see.

## Agent skills showed up fast

The biggest shift is agent skills. 218 of the 288 providers (76%) now publish at least one. 95% of those skills are usable by an agent out of the box. They make up nearly half of the 657 repos I'd call built for agents. For 62 providers, a skill is the only thing they publish that reaches that bar.

A skill is cheap to write, which explains both how fast they spread and why they so often stand alone. MCP servers and agent toolkits are the second biggest group, with 195 repos built for agents. 91% of providers now have at least one repo designed for agents. A year ago that number would have been a lot smaller.

## SDKs carry the value, but they were built for developers

202 providers ship an SDK, 1,072 SDK repos in all. For most providers the SDK is still the most useful thing they publish. 60% of them are installable and usable by an agent simply because they are a real package with a decent README. Only 26 are designed with an agent in mind, meaning there is a skill, a tool manifest or an MCP server built on top of them.

So we have SDKs over here, and skills and MCP servers over there, published side by side and rarely connected. I think the next obvious step is building the agent surface on the SDK the provider already maintains.

## Demos are the biggest category, and the license gap lives there

Demos and examples are the biggest category, at 1,209 repos. Nearly all of them are for humans to read. A third of all the unlicensed repos in the sample are demos.

Licensing is the gap that shows up everywhere. A quarter of the repos aimed at outside users have no license GitHub can read. That includes 104 agent skills, 62 MCP servers and agent toolkits, and 136 SDKs. Quite a few say MIT in package.json or the README but have no LICENSE file. A developer can probably work out what you meant. An agent, or a legal review, sees "none."

## MCP servers have outrun the registry

165 of the 288 providers run a hosted MCP server. Only 99 have their own entry in the official MCP Registry. For 24 providers, the only entries under their name were published by someone else. The same handful of third-party publishers showed up under other companies' names again and again across the sample.

If you run an MCP server and haven't claimed your entry, someone else is describing you to agents. It takes an afternoon to fix.

## The install line is a supply chain

This was the part that surprised me most. Agents copy install commands out of READMEs literally. So I checked every install string against the registry it names. Most resolve cleanly. But across the sample I found README install lines that name a package nobody has registered. Others point to a package with the right name that belongs to a completely unrelated author. There were image namespaces that don't exist yet, and private-index installs that would happily pull a public package of the same name. In almost every case the cause was ordinary: a package got renamed, moved under a scope, or never published, and the README never caught up.

I am not naming anyone here. Those findings went privately to the providers, with the fix. The fix is usually a one-line README change. None of those install strings appear in the public artifacts either. The pattern is worth saying out loud, though. Typosquatting used to depend on a human mistyping something. With agents, all it takes is a README that is out of date.

## Registries and releases disagree

Almost every provider had at least one package whose registry version and GitHub release disagree. Sometimes the registry is ahead, sometimes the release is, and sometimes the README pins a version several majors behind. Each one is a place where an agent installs something other than what your docs describe.

## What I am doing with this

The same six things came up at almost every provider:

1. User-facing repos with no license.
2. No MCP Registry entry of their own.
3. A hosted MCP server nobody has listed.
4. README install names that don't resolve to the provider.
5. Registry versions that don't match releases.
6. SDKs with no agent surface.

Every one of them can be checked by a machine, so they are being proposed as Kin Score and Agent Readiness checks. The open-source artifacts are being wired into each provider's profile on APIs.io.

None of this is about grading anyone's GitHub. Every provider in this sample is publishing real work for the people who use their APIs, and most of it is good. The point is that the open source you publish is now part of your API. Agents read it, install it and run it. If it is current, licensed, listed and resolves to you, it does its job. If your provider profile on [APIs.io](https://apis.io) shows one of these gaps, it is likely a small fix, and I'm happy to help.
