---
published: true
layout: post
title: 'The Key Management Wish List'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-key-management-wish-list.png
date: 2026-12-24 16:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - Keys
  - Security
  - Management
  - Agents
---
My Google Cloud project got frozen this week because Google saw activity that looked like it had been hacked, which I don't doubt. When it came back, every token and key I had was gone. I wrote up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/), and I'm treating it as a call to action for API providers. This post is the most concrete part of that call. It is the list of things I should be able to do with my keys, and can't.

I'll be honest about why I was exposed. The Google developer console is very difficult to use, so I don't rotate things and I don't change things up. It's all manual. If I can expand an existing token, key, or client to do what I need, I do that. That is a terrible security posture, and it is the posture the tooling pushes me into. So here is what I want instead, from Google and from every other provider I depend on.

## Tell me what I have

I should be able to export what is set up in my account as a machine-readable artifact. What projects exist, what clients, what keys, what services are attached, what scopes they carry. What is the current state of things? Right now the only way to answer that is to click through a console where the navigation disappears and new projects take minutes to show up.

## Let me set it up programmatically

I should be able to:

- **Create projects**, a bounded context, whatever you want to call it, by API.
- **Create clients and keys** within those projects, including OAuth clients.
- **Search for services and add them** to a project.
- **Set scopes** for what each client and key can actually touch.

After the freeze I rebuilt everything as separate, isolated projects so the blast radius is smaller if one key gets out. That took three or four hours by hand. It should have been a script.

## Let me rotate and expire

I should be able to automate the rotation of my keys, just frickin' turn them over every week or whatever cadence makes sense. And I should be able to set an expiration on every one of them. None of them should live more than 30 or 60 or 90 days, let alone a year or into perpetuity. Perpetual keys are how you end up where I was.

## Show me how they're used

I should be able to see usage for each key, and when a key was last used. If a key hasn't been touched in a month, I want to know so I can kill it. If it's being hammered at three in the morning, I want to know that too.

## Give me the logs and tell me when something is off

I should be able to programmatically pull the logs every day and look for strange behavior. Better, I should get webhooks when something strange happens, in real time. After the freeze I had no access to any of the logs of what happened at Google. Did I do something wrong? Did something get hacked? What was that? I'll never know. It's all gone. Everything was reset.

## This is the baseline for agents

None of this is exotic. It is the plumbing you need before anyone, human or agent, can responsibly integrate with your API at scale. Providers are going all in on agentic while leaving key management as a manual console exercise. That doesn't add up.

If you're an API provider, take this list and check yourself against it. Export, create, scope, rotate, expire, usage, logs, webhooks. Every one of them should be an API. I'm going to keep documenting who has them, and showcasing the providers that do.
