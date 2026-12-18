---
published: true
layout: post
title: 'Certifying APIs Runs Into the Key Wall'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/certifying-apis-runs-into-the-key-wall.png
date: 2027-01-04 16:00:00 +0000
author: Kin Lane
tags:
  - Certification
  - Onboarding
  - API Keys
  - Security
  - APIs.io
---
My Google project got frozen recently because of activity that looked like it was hacked, which I don't doubt. When it came back, every key and token was deleted, and I spent hours rebuilding. I wrote up [the full story of my Google project getting frozen](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/) as a call to action for API providers. This post is about how that same wall shows up in the work I most want to be doing.

## The inventory keeps growing

When I went back to APIs.io full time in June, I had about 10,000 companies and about 25,000 APIs. Now I have about 50,000 companies, 250,000 APIs, and 1.3 million operations. That is discovery, and discovery is valuable. But I keep asking myself how I certify these APIs, let alone integrate with them at any scale. I can't do that manually.

## What I want to do every day

In my head, the plan is simple. Every day, I onboard with as many of these APIs as I can. I record the process, document it, and certify the API. If I can onboard, get an app, get a key or token, make a Hello World call, iterate through the APIs, and certify them, that's valuable to me. That's interesting to me. That's useful to me, and potentially the provider and other potential consumers.

A certification that says "a real consumer signed up, got credentials, and successfully called this" is worth more than anything I can infer from a spec or a docs page. It tells you onboarding actually works. It tells you the API actually answers.

## But then what?

Here is where I hit the wall. Once I've onboarded, I'm holding a credential. Then what? I can't rotate the keys. I can't manage them securely. And each one is a slightly different process:

- Is it a project?
- Is it an app?
- What is the bounded context for what I'm setting up?
- Can I set up OAuth clients?
- Can I just set up keys?
- And then what can I manage? Can I rotate those keys?

Every provider answers those questions differently, and almost none of them let me answer them through an API. So the keys go into my password manager. They go into .env files. And now I've got to manage hundreds or thousands of potential tokens and keys, manually, every time. That becomes very cumbersome and very difficult for me to do. Certifying one is very useful. Certifying thousands means sitting on a pile of credentials I have no way to govern.

My Google experience is the cautionary tale here. One project, a handful of keys and OAuth clients I never rotated because the console made it too painful, and it ended in a freeze and a wipe. Multiply that by every API I would certify.

## What providers can do

The certification work isn't blocked by me. It's blocked by the absence of a handful of APIs on the provider side. If you want your API certified, by me or by anyone's agent, give consumers:

- A consistent, documented bounded context for credentials, app, project or whatever you call it.
- An API to create and delete those apps and their keys or OAuth clients.
- An API to rotate keys, and the ability to set expirations.
- Visibility into usage and when a key was last used.
- Ideally, a sandbox where I can sign up and get a key without any billing relationship.

Do that and onboarding becomes something a machine can repeat, record and certify, and something I can clean up after. That is what I'll be looking for as I keep certifying APIs, and those are the providers I'll be pointing people to.
