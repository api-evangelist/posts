---
published: true
layout: post
title: 'Every Consumer Writes The Same Plumbing'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/every-consumer-writes-the-same-plumbing.png
date: '2026-12-25 13:00:00 +0000'
author: Kin Lane
tags:
  - SDKs
  - CLI
  - Developer Experience
  - Fix Kits
---
When an API has no client library, every consumer writes the same code before they write anything of their own. Auth headers. Retries. Pagination. Error parsing. A thousand teams write it a thousand slightly different ways, and each version has its own bugs.

When an API has no command-line tool, nobody can script it from a terminal or drop it into a CI job without writing that plumbing first. That used to be an inconvenience for developers. Now it is a wall for agents. A coding agent is very good at running a command, reading the output and deciding what to do next. It is much less reliable when it has to invent an HTTP client from a reference page every time it touches your API.

## What the catalog sees

On [APIs.io](https://apis.io), in the November 21st scoring run, 85% of providers miss the check for at least one SDK. 99% miss the check for three or more. 94% miss the check for a command-line interface.

Some of those providers really don't ship an SDK. Some of them do. They have a GitHub org full of client libraries and a CLI on Homebrew, and none of it is declared anywhere the catalog reads. So, as far as the catalog and every agent asking it are concerned, those libraries don't exist.

## What good looks like

GitHub is the obvious example. It ships the GitHub CLI, and it keeps a [libraries page](https://docs.github.com/en/rest/overview/libraries) that points developers at client libraries for the languages they write. Stripe ships the Stripe CLI, which lets you call the API, listen for webhooks and trigger test events from a terminal. Twilio ships a CLI as well. In all three cases the CLI is not a side project. It is how a lot of developers make their first call, and it is how an agent can make one too.

The pattern is simple. Pick the languages your users actually write. Ship a library for each one that handles the boring parts the same way every time. Ship one command-line tool that covers the common operations. Then list each of them where they can be found.

## Why it matters now

Points are part of it. These checks are worth 11 on the Kin Score. But the bigger reason is that SDKs and CLIs are where your API's behaviour gets encoded once, correctly, instead of re-guessed by every consumer. If your retry logic lives in your SDK, nobody's agent retries a payment the wrong way. If your CLI returns clean output, an agent can chain it with everything else in a terminal.

If you're going to ship a CLI, also look at the [CLI Design kit](https://kits.apievangelist.com/kits/cli-design/), which is about making that tool one an agent can actually drive.

## The kit

The [SDKs & CLI fix kit](https://kits.apievangelist.com/kits/sdks-and-cli/) gives you the scoring rules exactly as the scorer runs them, including how it counts SDKs and what counts as a CLI. It shows you how to inventory what you already ship, which for many providers is most of the work. It covers how to choose languages and how to declare each library and tool so the catalog counts it, and it includes a check so you know it passes before you publish.

Buying a kit doesn't move a score. Publishing the change does, once the public pipeline reads it. Then request a re-check from your provider page.

If your users are all writing the same plumbing, write it once for them. [Start with the kit](https://kits.apievangelist.com/kits/sdks-and-cli/).
