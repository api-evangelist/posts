---
published: true
layout: post
title: 'One Linter Across The API, MCP And Agent Skills Lifecycle'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/one-linter-across-the-api-mcp-and-agent-skills-lifecycle.png
date: 2026-12-29 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - OpenLint
  - MCP
  - Agent Skills
  - API Lifecycle
---

The last piece of the [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/) program I want to highlight this month is the [lifecycle](https://governance.apievangelist.com/lifecycle/): one linter, one ruleset format, at every stage where an API, an MCP server or a skill can be caught before an agent sees it.

## Why OpenLint

[OpenLint](https://openlint.org) is a community fork of Spectral, stewarded in the open with a published specification. For a governance program that matters for three reasons:

- **Your rulesets are an asset you own.** A specified format, tested against more than one engine, means your hundred rules aren't tied to one vendor's roadmap. This month [vacuum started running OpenLint rulesets](https://openlint.org/blog/2026/12/07/vacuum-runs-openlint-rulesets/), passing 254 of 254 conformance tests, so the same rules now run in Node.js or a single Go binary.
- **It is where the MCP and skills rules are being written.** The draft mcp-runtime rules and the skills ruleset are being built from the APIs.io market sweeps, in the open.
- **It runs everywhere your governance needs to.** A CLI, a JavaScript API, an HTTP API, an MCP server and a browser validator use the same engine and return the same findings.

Moving is low risk. Your existing Spectral rulesets and links carry over, and the advice is to run both side by side on one repository for a sprint and compare findings before you switch the gate.

## Every stage, honestly labeled

What I like about the lifecycle page is that it says plainly what exists and what doesn't yet:

- **Design:** policies as YAML in Git, each rule linked to one, with rules in AGENTS.md so coding agents follow them while they write.
- **Editor:** an OpenLint language server with CLI-identical results. The VS Code extension isn't published yet.
- **Pull request and CI:** a lint step on GitHub Actions, GitLab, Azure, Bitbucket and CodeBuild, with a fail-severity gate, baselines that fail only on new violations, and owned, expiring waivers. An official action with SARIF is on the roadmap.
- **Runtime drift:** catching an MCP server that drifted from its source. The rules are in draft.
- **Catalog:** lint before publishing to your API catalog, MCP registry or skills catalog. Available for APIs, with MCP and skills rules in draft.

Lint makes the contract explicit. Your gateway, your tests and your observability check the behavior against it.

## Where to start

If you have a Spectral ruleset today, you are most of the way there. Read the [translation](https://governance.apievangelist.com/translate/) to see which of your policies need an MCP rule, a skill rule or both, install the free [governance skill](https://governance.apievangelist.com/skill/) to lint one API, one MCP server and one skill, and follow the [seven-step program](https://governance.apievangelist.com/program/). If you want a second set of eyes, the [first conversation is free](https://governance.apievangelist.com/start/).

Next year the agents will be reading everything your teams publish. The question is whether it went through the same rules your APIs did.
