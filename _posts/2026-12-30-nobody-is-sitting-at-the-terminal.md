---
published: true
layout: post
title: 'Nobody Is Sitting At The Terminal'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/nobody-is-sitting-at-the-terminal.png
date: '2026-12-30 21:00:00 +0000'
author: Kin Lane
tags:
  - CLI
  - AI Agents
  - Developer Experience
  - Fix Kits
---
Command-line tools were designed for a person sitting at a terminal. Colors to make output easier to scan. Spinners so you know it's working. A prompt that asks "are you sure?" A login that pops open a browser window. All of that is good design for a human.

More and more, nobody is sitting at the terminal. A coding agent uses your CLI the way a script does. It installs it. It reads `--help`. It runs a command, reads stdout, stderr and the exit code, and decides what to do next. It can't see color. It can't answer a prompt. It can't finish a login that opens a browser. When it hits any of those, it stalls, and the person who asked it for help comes back to a stuck session.

So a CLI now has two design surfaces. How it behaves in a terminal with nobody at it. And the reference that tells a person, an agent or a catalog what the tool does before anyone runs it.

## What the catalog sees

We linted 2,450 CLIs in the [APIs.io](https://apis.io) catalog on December 7th. 2,418 of them pass every error-level rule. None pass every rule.

The gaps are exactly the ones an agent trips on. 82.6% show no `--json` output, so an agent has to parse text that was formatted for human eyes. 94.4% document no exit codes, so an agent can't reliably tell success from failure. 79.0% show no way to run without prompts.

None of those are hard to fix. They are just things nobody asked for when the user was always a person.

## What good looks like

The GitHub CLI is a good model. It reads a token from the `GH_TOKEN` environment variable, so it can authenticate without a browser. Many of its commands take a `--json` flag, so output comes back as data instead of a table. And it has `gh api`, a raw passthrough that lets you call any endpoint in the API through the same tool, with the same auth. That last one matters a lot to an agent. When the CLI doesn't have a command for something, the agent isn't stuck. It drops down to the API without leaving the tool.

Put together, an agent-friendly CLI has pinned, package-managed installs. Token auth that works headless. Machine-readable output and documented exit codes. A way to turn off color, spinners and prompts. A `--yes` or `--dry-run` on anything destructive. A raw API passthrough. And a reference, published where it can be read, that lists all of it.

## Why it matters

The check is worth 8 points of Agent Readiness. The real reason is that agents are already using your CLI, if you ship one. Every prompt it can't answer and every table it can't parse is a failed task with your name on it.

If you don't ship a CLI yet, start with the [SDKs & CLI kit](https://kits.apievangelist.com/kits/sdks-and-cli/). This one is about making the CLI you have one an agent can drive.

## The kit

The [CLI Design fix kit](https://kits.apievangelist.com/kits/cli-design/) lints either surface, your published CLI reference or the captured output of your tool's help, against twenty-four checkable rules, and reports each failure by rule. It is the same check behind the numbers above. It takes about an hour to run, and a day or two to publish a full command reference.

A kit doesn't move a score. Publishing the change does, when the public pipeline reads it. Then request a re-check from your provider page.

Assume nobody is sitting at the terminal, and design for that. [Start with the kit](https://kits.apievangelist.com/kits/cli-design/).
