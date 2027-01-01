---
published: true
layout: post
title: 'Customer.io Let My Agent Sign Up. Then the Browser Said No.'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/customer-io-let-my-agent-sign-up-then-the-browser-said-no.png?v=2
date: 2027-01-01 15:30:00 +0000
author: Kin Lane
tags:
  - Agent Onboarding
  - Agent Readiness
  - Customer.io
  - MCP
  - CLI
  - Push Notifications
---

I have been recording myself onboarding an AI agent with the number one provider in a tag on [APIs.io](https://apis.io/), one problem at a time, counting every step a human has to take. Most episodes are a story about the front door being a dashboard click. Customer.io was different enough that I want to tell it on its own.

The problem was simple: notify one test user when something happens. Customer.io ranks first in push notifications, and before I recorded anything the agent checked every agent protocol it knows about. Customer.io had more of them than anyone else in the series so far. There is an llms.txt with a section written for agents, titled "Set up Customer.io with an AI agent." There is an auth.md. There is an API catalog, an MCP server card pointing at a hosted MCP server, and OAuth metadata that lets a client register itself. It is the most deliberate agent front door I have seen from a company of this size.

## The CLI did the signup

The part that stood out was the command line tool, which Customer.io describes as agent-first. The agent installed it, read its primer, and signed up from the terminal. The CLI emails a six digit code, the agent read it from the inbox because I asked it to, and the verify command created the account and saved the credentials. The account review cleared in about a minute. No form, no dashboard, no card. Within five minutes of starting, the agent had generated web push keys, created a source, built a little page on my laptop, and I had clicked Allow once in the browser. The agent sent a test push, and Customer.io accepted it in a third of a second.

## Then nothing appeared

Nothing showed up on my screen. Over the next ten minutes we found the browser had quietly blocked notifications, the service worker was gone, and macOS was not letting the browser notify at all. I fixed each of those by hand. A local test notification worked. The agent sent again, Customer.io accepted again in under half a second, and still nothing. Email was the obvious fallback, but it needs a sending domain verified in DNS, which is not something an agent does on its own in a recording. We stopped there.

So, does the agent path solve the problem? Not yet. But I want to be precise about where it broke, because it is not where it usually breaks. Customer.io got the agent from nothing to an account, keys, a source and a registered browser with one human click. The wall was the last mile: browser and operating system permissions that only a person can grant, and an accepted send that gives no signal when it goes nowhere. That is a different and much better problem to have than "go create an app in the dashboard and paste me the key."

## What I would ask Customer.io for

A few things came out of it that I am holding for a conversation with them rather than a list of complaints. The MCP connection is enabled read-write by default at signup. The agent guide says to treat account verification as something that happens in the background, but test sends are blocked until it clears. The agent rules say never open the user's inbox, while the only way to finish signup is a code in that inbox. The API catalog does not link the OpenAPI, even though it exists. And when a push is accepted and goes nowhere, there is nothing in the API that tells the agent why.

None of that takes away from the fact that Customer.io is ahead. They wrote instructions for agents, shipped a CLI for agents, and let an agent create its own account. The pre-flight also found our copy of their contracts sixty operations behind their live spec, including the web push send, so the [Customer.io profile on APIs.io](https://apis.io/providers/customer-io/) now carries all 280 operations, an onboarding descriptor written from what actually happened, a HowTo, a FAQ, and a skill for the CLI signup path. If you are building the agent front door for your own API, this is the one I would study first, including the part where it stopped.
