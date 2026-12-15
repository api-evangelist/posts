---
published: true
layout: post
title: 'You Already Govern Your APIs. Now Govern What Agents See.'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/you-already-govern-your-apis-now-govern-what-agents-see.png
date: 2026-12-17 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - MCP
  - Agent Skills
  - OpenLint
  - Policy
---

If you run API governance today, there is a good chance someone above you has recently said the MCP servers and the Agent Skills are yours too. Your teams are shipping both on top of the APIs you spent years getting consistent, and neither one goes through your style guide, your linter or your review.

I put together [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/) for exactly that person. It is a program for carrying the governance work you already have forward to the two new surfaces, instead of rebuilding it from scratch.

## The new surfaces are shipping without rules

An MCP tool is an API operation with a description an agent reads to decide whether to call it. A skill is documentation an agent executes. The numbers from our market sweeps show what happens when nobody governs them:

- **62.8% of 53,567 tools** on 3,370 public MCP servers declare no output schema, and **25.7%** carry no annotations telling an agent whether a tool is safe to call (APIs.io MCP market sweep, December 8).
- **37% of Agent Skills** say nothing about when to use them, and **more than a third** run destructive commands without a confirm step (Agent Skills sweep, December 10).

These are the same kinds of problems API governance was created to solve: inconsistent descriptions, missing schemas, unmarked risk.

## Policy is the constant, the rules change shape

The core idea is simple. A policy says why. A rule says how, for one kind of artifact. "Everything is described so a consumer can use it" is a policy you probably already have. For an OpenAPI it means operations have summaries and descriptions. For an MCP tool it means the description says when to use it. For a skill it means the frontmatter says when to load it. Write the policy once, and give it a rule for each surface.

Everything above the rule carries forward unchanged: your policies, owners, waiver process, review, provenance and training. What changes is the artifact a rule reads, and where in the lifecycle you can catch it. The [translation page](https://governance.apievangelist.com/translate/) walks through it policy by policy.

## One linter across all three

The program runs on [OpenLint](https://openlint.org), the community fork of Spectral. It reads your existing rulesets unchanged, so moving is a package name, not a rewrite, and it is where the draft MCP and skills rules are being written in the open. The [lifecycle page](https://governance.apievangelist.com/lifecycle/) maps what exists today at each stage and what is still coming.

## Start inside your own agent

The easiest way in is the free [governance Agent Skill](https://governance.apievangelist.com/skill/) for Claude, Claude Code, Codex and other agents. It lints an OpenAPI, an MCP server or a SKILL.md with OpenLint and the API Commons rules, explains each finding against the policy behind it, and tells you where your program stands. It never invents a result, and draft rules are labelled as drafts.

From there, the [seven-step program](https://governance.apievangelist.com/program/) is free for the first three steps, and you can stop after any of them. If you want to talk it through, [start here](https://governance.apievangelist.com/start/).
