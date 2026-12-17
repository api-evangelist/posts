---
published: true
layout: post
title: 'My Keys Were Hijacked And All I Got Was A Suspension'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/my-keys-were-hijacked-and-all-i-got-was-a-suspension.png
date: 2026-12-17 15:00:00 +0000
author: Kin Lane
tags:
  - Security
  - Authentication
  - API Keys
  - Key Management
  - Google
---

This week Google suspended one of my Google Cloud projects. The email said the project was "associated with abusive activity consistent with hijacking," and that my organization "may have inadvertently published the affected Service Account credentials or API keys in public sources," where a third party harvested them and used them to spin up resources in my project. The next steps were to review the activity, revoke and rotate every credential, delete anything unauthorized, and make sure keys aren't sitting in public code. If I thought it was a mistake, I could appeal.

I don't doubt something got out. I have a lot of code, a lot of repositories, and a lot of automation, and keys leak. What I don't have is any data. The notice doesn't say which key, where it was found, when it was used, or what was created with it. And while the project is suspended and the appeal is pending, I can't get in to do the very things the notice tells me to do. I can't look at the activity, revoke the keys, or clean anything up. I'm told to fix it and locked out of fixing it, and the only thing I can do is wait.

## I don't rotate my Google keys, and here's why

I'll be honest about my part in this. I don't rotate my Google keys on any regular schedule. Not because I don't know better, but because Google's key management is cumbersome enough that I've never set it up in a way I can keep up with. Between projects, API keys, service accounts, service account keys, and console screens spread across products, rotating everything is a project in itself. So, like most developers, I create a key, wire it in, and leave it until something breaks. This week something broke.

That's not a personal failing unique to me. It's what happens when the safe path is harder than the unsafe one. When rotating is work and leaving keys alone is free, people leave keys alone. I wrote yesterday that [managing API keys is a full-time job](https://apievangelist.com/2026/12/16/managing-api-keys-is-a-full-time-job/), and last month that [key and token rotation needs an API in an agentic age](https://apievangelist.com/2026/11/28/key-and-token-rotation-needs-an-api-in-an-agentic-age/). This week I got to live it.

## What our key research says

I've spent the last week looking at exactly this across the [APIs.io](https://apis.io) catalog, after Lisa Dusseault at the Data Transfer Initiative asked how many APIs offer non-expiring keys. Here's what we found:

- **Most providers don't say how long a key lives.** We read fresh documentation for over 10,500 of the best-documented providers. Of the 1,372 that say anything about key lifecycle, only 89 state a default lifetime. Most of those say keys never expire. The other 752 talk about rotating or revoking keys without ever saying how long one lasts.
- **About a quarter of APIs only offer static keys.** Of the roughly 17,500 providers whose auth we can read from their specs, 4,152 offer only an API key or basic auth, with nothing short-lived to fall back on.
- **When we asked, people told us more than the docs.** We emailed 30 providers, and the human answers were the useful ones. SignatureAPI and Agilis let you roll a key and keep the old one working for up to seven days, so you can swap it without downtime. Lockally has a rotate endpoint with an adjustable overlap and emails a warning before a key expires, and told us its own docs page was out of date. Anthropic lets you pick a key's lifetime when you create it and emails you before it runs out.

None of that is exotic. Smaller providers are already doing it.

## What big providers should do

The companies with the most keys in the wild should be leading on this, not trailing it. Here's what would have helped me this week, and what would help everyone stay ahead of the next leak:

1. **Tell me what happened.** If you know a key was harvested from a public source, say which key, where you found it, when it was used, and what it did. A suspension notice without evidence is a dead end.
2. **Let me act while you investigate.** Suspend the compromised credential and the resources it created, not my ability to revoke, rotate, and audit. Locking out the owner along with the attacker stops the cleanup too.
3. **Make rotation one action.** One button, one CLI command, one API call that issues a new key and keeps the old one working for a window I choose. Lockally, SignatureAPI, and Agilis already do this.
4. **Give keys an expiry by default.** Let me choose "never" if I really mean it, but don't make that the default for a key I'll forget about.
5. **Warn me before it breaks.** Email before a key expires, and email the moment you see a key used from somewhere new.
6. **Publish the policy.** Put default lifetime, rotation, revocation, and scoping in your docs, and ideally somewhere a machine can read it. We're now recording this on APIs.io profiles, and we'd like to see providers publish it themselves.

## Making the safe path the easy one

I'll take responsibility for my keys. But the reason I didn't rotate them is that rotating them was hard, and the reason I can't clean up now is that the cleanup is locked behind the same door as the attacker. Key leaks are going to keep happening, more so as agents start holding credentials on people's behalf. Providers can't stop every leak, but they can make the safe path the easy one, and tell us what happened when it doesn't work.
