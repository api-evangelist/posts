---
published: true
layout: post
title: 'A Skill Is A Context Budget Someone Else Pays For'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/a-skill-is-a-context-budget-someone-else-pays-for.png
date: '2026-12-30 13:00:00 +0000'
author: Kin Lane
tags:
  - Agent Skills
  - AI Agents
  - Agent Readiness
  - Fix Kits
---
More API providers are publishing agent skills now. A skill is a folder with a `SKILL.md` file in it that teaches an agent how to do something with your API. That is a good instinct. It meets developers where their agents already are.

But a skill works differently from a doc page, and most of the skills I read are written like doc pages.

Here is how a skill actually gets used. An agent reads the name and description of every installed skill, on every session. It only opens a skill's body when the description matches the job in front of it. So a skill has three design surfaces. The description is the trigger. The body is a context budget that someone else pays for, every time it loads. And the folder gets copied, mirrored and indexed in ways you will never see.

A vague description means your skill never fires, or fires when it shouldn't. A bloated body crowds out the user's actual work. A folder full of duplicates and test fixtures shows up in someone else's index as noise.

## What the catalog sees

We linted 1,855 published skills from 156 provider repositories in the [APIs.io](https://apis.io) catalog on November 26th. 1,677 of them pass every error-level rule, which is good. Only 207 pass every rule.

The gaps are telling. 1,109 skills don't link the contract they depend on, whether that is an OpenAPI, an MCP server or reference docs. 528 overlap with another skill in the same set and don't say what they are not for. 458 don't say what to do when a call fails. 396 don't say when to use the skill at all.

## What good looks like

Some of the best guidance here comes from the providers who publish skills about skills. OpenAI's and Apollo GraphQL's published skill-creator skills set clear limits on body size and description length. Confluent's published skill-reviewer asks overlapping skills to say what they are not for, and keeps references one level below the skill folder. Those are exactly the habits that make a set of skills easy for an agent to choose between.

Put together, a good skill has a sharp description that says what it does and when to use it. A body that fits the budget and links the contract it relies on. A clear note on where credentials come from and what to do when a call fails. And one canonical copy, not three slightly different ones in three folders.

I wrote all of this up in [Agent Skills Design](https://papers.apievangelist.com/papers/agent-skills-design-guide/), with the reasoning behind each rule.

## Why it matters

The check is worth 5 points of Agent Readiness. The bigger reason is that skills are becoming a front door. If your skill is the one an agent loads when someone asks it to work with your API, the quality of that skill is the quality of your developer experience, for that user.

## The kit

The [Agent Skills Design fix kit](https://kits.apievangelist.com/kits/agent-skills-design/) lints a skills folder, or a single `SKILL.md`, against the seventeen checkable rules in the paper, and reports each failure by rule. It is the same check behind the numbers above. It takes about an hour to run, and about a day to fix a typical set of five to fifteen skills.

A kit doesn't move a score. Publishing the improved skills does, when the public pipeline reads them. Then request a re-check from your provider page.

Read [the paper](https://papers.apievangelist.com/papers/agent-skills-design-guide/) for the why. [Start with the kit](https://kits.apievangelist.com/kits/agent-skills-design/) to see where your skills stand.
