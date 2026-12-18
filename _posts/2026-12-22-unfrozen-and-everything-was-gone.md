---
published: true
layout: post
title: 'Unfrozen, and Everything Was Gone'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/unfrozen-and-everything-was-gone.png
date: 2026-12-22 16:00:00 +0000
author: Kin Lane
tags:
  - API Keys
  - Logging
  - Billing
  - Security
  - Transparency
---
My Google Cloud project was frozen last week for activity that looked similar to it being hacked, which I don't doubt. I've told the [full story, and what I want API providers to change](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/). This post is about the moment that felt worse than the freeze itself, which was getting my project back.

## The appeal worked

I filed an appeal with no idea if it would take hours or days. It took the full day. When it came back, the project was unfrozen. Good news, right?

Then I went to start using it again, and all my tokens and keys were just deleted.

## What was deleted

Every API key. Every OAuth client. The Gemini key, which lives in AI Studio and has a more modern key and spend management experience, was gone too. The billing setup was gone. And the credits I had loaded, probably 20, 30, 40, no more than 100 dollars, were gone. I don't even have any record of that. I can't tell you the exact number, because there is nothing left to look at.

## No logs, no record

This is the part I keep chewing on. I don't have access to any of the logs of what happened at Google. Did I do something wrong? Did something get hacked? Which key? Which client? What was it doing, and when did it start? It's all gone.

If one of my keys really was compromised, I'd like to know which one, so I don't make the same mistake again. If it wasn't, I'd like to know what tripped the alarm, so I don't trip it again. Instead, I got a freeze, a day of waiting, and a clean slate with no explanation. That's not security. That's a reset button with the lights off.

## Deleting the evidence is not remediation

I understand why a provider would revoke credentials it thinks are compromised. I'd want them to. But revoking is different from erasing. A good response would have looked something like this:

- Tell me which keys and clients were flagged, and why.
- Revoke them, but keep their metadata, scopes, and usage history visible.
- Give me the logs of the suspicious activity, through an API, not just a console.
- Send me a webhook the moment something strange starts, not after it's over.
- Leave my billing and my credits alone, or at least show me what happened to them.

Instead the whole history disappeared along with the keys, which means I learned nothing, and neither did they from me.

## Did I do something wrong?

Probably, a little. I was running one project with multiple API keys and OAuth clients doing a myriad of things. I didn't rotate. I expanded existing keys to cover new work because the Google developer console is very, very difficult to use and I can't automate it. I own that. That's why I've since rebuilt everything into isolated projects.

But the reason I never rotated is the same reason I'm in the dark now. If I could create, rotate, expire, and audit keys through an API, I would have been doing it every week. If I could pull logs programmatically, I'd know what happened. The tooling shapes the behavior, and the behavior shapes the incident.

## What providers should take from this

When you freeze or unfreeze an account, the consumer's state is part of what you're responsible for. Keys, scopes, billing, credits, and the logs of what happened are records, and they belong to me as much as to you. Let me export them as a machine-readable artifact before anything happens, and let me see them after. I'm dealing with this across 50-60 providers, and almost none of them would do better than Google did here.
