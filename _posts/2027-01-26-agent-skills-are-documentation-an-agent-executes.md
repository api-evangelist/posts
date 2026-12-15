---
published: true
layout: post
title: 'Agent Skills Are Documentation An Agent Executes'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/agent-skills-are-documentation-an-agent-executes.png
date: 2027-01-26 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - Agent Skills
  - Security
  - OpenLint
  - Documentation
---

Of the three surfaces in [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/), skills are the newest and the easiest to underestimate. A skill looks like a markdown file. It is really documentation an agent executes, and it should be governed that way.

## Passing the wrong checks

A skill passes structural checks far more often than it passes the ones that matter. In the Agent Skills sweep, 90 to 93% of skills pass every error-level rule. The failures are routing and safety: 37% of skills say nothing about when to use them, and more than a third run destructive commands without a confirm step.

A skill that doesn't say when to use it either never gets loaded or gets loaded at the wrong time. A skill that deletes something without a guard does it the moment an agent decides to follow it.

## The same policies, a new surface

The [translation](https://governance.apievangelist.com/translate/) carries the policies you already have forward:

- **Everything is described:** the frontmatter says when to use the skill, and inputs and outputs are named.
- **Consumers can tell safe from unsafe:** a confirm or dry-run step before anything destructive.
- **Every surface is secured:** no secret literals, and no piping a download straight into a shell.
- **Licensing and terms are explicit:** a license declared with the skill.
- **Versioned, with change communicated:** a version and a changelog.

## Where to catch it

- **Lint at the pull request** that adds or changes a skill, with the same pipeline as your specs.
- **Publish through one catalog,** yours or a well-known index, so there is a place to apply policy. A bottom-up skills marketplace is fine. An ungoverned one isn't.
- **Declare dependencies.** A skill that calls an API or an MCP tool names it, so a breaking change upstream can be traced to the skills it breaks.

The skills ruleset is still incubating in OpenLint, and the program labels those rules as drafts.

## Four weeks, one program

This wraps a month of posts on the program: [the seven steps](https://apievangelist.com/2027/01/05/seven-steps-to-an-api-mcp-and-agent-skills-governance-program/), [governing the source](https://apievangelist.com/2027/01/12/govern-the-source-not-only-the-generated-mcp-server/), [governing what's deployed](https://apievangelist.com/2027/01/19/then-govern-what-is-deployed-live-and-third-party-mcp-servers/), and now skills. One set of policies, a rule for each surface, one linter across the lifecycle. Start with the free [governance skill](https://governance.apievangelist.com/skill/), browse the [resources](https://governance.apievangelist.com/resources/), or [book a free conversation](https://governance.apievangelist.com/start/).
