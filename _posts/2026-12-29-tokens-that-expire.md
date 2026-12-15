---
published: true
layout: post
title: 'Tokens That Expire'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/tokens-that-expire.png
date: 2026-12-29 16:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - OAuth
  - Integrations
  - API Literacy
  - Security
---
Here is a story I see play out again and again, in different shapes, with different names. It's so ordinary that most people don't even recognize it as an API problem.

An upstream provider changes how authentication works. Maybe they move to OAuth. Maybe they start issuing access tokens that expire after an hour instead of keys that live forever. They announce it. They update the docs. They probably even give people a migration window. From their perspective, they did the right thing, and they did.

A downstream vendor has an integration with that provider. Their product pulls data from it on behalf of their customers. They update their code just enough to get a token. What they don't quite understand is the refresh token. So the access token expires, and their integration stops working.

And then the end customer gets an email. "Please reconnect your account." Or a banner in the app. Or a support ticket that ends with "can you just log in again?" And then it happens again. And again. Every few days, sometimes every few hours, the customer is told to re-authenticate.

## Everyone thinks it's somebody else's fault

The customer thinks the product is flaky. The vendor thinks the upstream provider made things complicated for no reason. The upstream provider sees a spike in authorization requests and wonders why people keep logging in. Support teams on every side spend hours on it.

Nobody calls it what it is. It's an API literacy failure.

## What refresh tokens are for

I'm going to keep this simple because that's the whole point.

When you authorize an application with OAuth, you usually get two things back. An access token, which is what you send with each API call, and which expires fairly quickly on purpose. And a refresh token, which lives longer, and whose job is to get you a new access token when the old one runs out, without bothering the human.

That's it. The short-lived access token limits the damage if it leaks. The refresh token keeps the experience smooth. If you store the refresh token securely and use it when the access token expires, the customer authorizes once and never thinks about it again.

If you don't, you've built an integration that asks a human to do a machine's job every few hours.

## This is everywhere

I don't want to make this about one vendor or one provider, because it isn't. I see versions of it all over the place:

- Integrations that only ever store the access token and throw the refresh token away.
- Code that refreshes, but doesn't save the new refresh token when the provider rotates it.
- Teams that treat a 401 as "the customer must log in again" instead of "try refreshing first."
- Products that hide all of this behind a generic "connection error" so nobody can tell what actually went wrong.

None of this is exotic. It's in the spec. It's in most provider docs. It's just that the people building the integration never had the time or the reason to understand it, so they got it working once and shipped it.

## The customer pays for it

What gets me is who ends up paying. Not the provider. Not really the vendor. The end customer, who has no idea what a token is and shouldn't have to, gets trained to believe that software just randomly forgets who they are. That erodes trust in everyone in the chain.

## What I'd ask

If you're a provider changing auth, over-explain refresh tokens. Put a working example right in the migration guide. Watch for clients that re-authorize constantly and reach out to them.

If you're a vendor building on someone else's API, make sure the person writing the integration actually understands the token lifecycle. Test what happens an hour after the customer connects, and a week after.

And if you're the customer being told to log in again for the fifth time this month, know that it's not you. It's a small piece of API knowledge that didn't make it to the right person.
