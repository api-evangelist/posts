---
published: true
layout: post
title: 'Seven Steps To An API, MCP And Agent Skills Governance Program'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/seven-steps-to-an-api-mcp-and-agent-skills-governance-program.png
date: 2027-01-05 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - MCP
  - Agent Skills
  - OpenLint
  - API Lifecycle
---

A lot of people are starting the year with a new line in their job description. They ran API governance, and now the MCP servers and Agent Skills their teams are shipping are theirs too. I laid out [a program in seven steps](https://governance.apievangelist.com/program/) for exactly that moment, as part of [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/). The first three steps are free, and you can stop after any of them.

## You already have most of it

Most governance leads already have a mandatory platform, gateway or publishing pipeline, a style guide with a Spectral ruleset enforcing part of it, a breaking-change detector, and an inventory of specs somewhere. The program builds on all of it. Nothing asks you to replace your gateway, your registry or your pipeline.

## The seven steps

1. **Find out what's already there.** Your specs, every MCP server your teams run or connect to, every skill in repos, marketplaces and IDE folders, your style guide and rulesets, and the owners across product, engineering, platform and now the AI teams. Derive rules from the patterns that dominate your estate, not from a blank page.
2. **Lint one of each.** One API, one MCP server and one skill, with the free [governance skill](https://governance.apievangelist.com/skill/), so you can see where the gaps are.
3. **Have the conversation.** A [free 45-minute conversation](https://governance.apievangelist.com/start/), and a one-page note within two business days: which policies need an MCP rule, a skill rule or both, the two or three lifecycle stages to wire first, and who needs to learn what.
4. **Carry the policies forward.** Give each policy a rule per surface, each linked back through `documentationUrl` so every finding is guidance. New rules start as hints and get promoted as teams catch up.
5. **Wire OpenLint into the lifecycle.** Move from Spectral to [OpenLint](https://openlint.org) with no rule changes, then place it where each surface can be caught, from pull request to catalog, and export the rules to AGENTS.md so coding agents follow them before the linter ever runs.
6. **Exceptions, provenance and measurement.** Waivers that are sanctioned, owned and expiring, a record of what was reviewed and waived, and rule coverage rolled up into the observability stack you already run.
7. **Teach it.** Guidance generated from the rules, short walkthroughs per surface, and office hours where teams bring their own findings. The program isn't running until teams know what an agent needs from a tool description and why a destructive step needs a guard.

## What it isn't

It isn't a platform you buy. The pieces are open and composable. I don't run your agent gateway, since runtime enforcement is your gateway's job. I help you write the rules, and your teams own them, in your Git. And I never need access to your tracker, cloud or repos.

If this is your year to take on MCP and skills governance, [start with step one](https://governance.apievangelist.com/program/).
