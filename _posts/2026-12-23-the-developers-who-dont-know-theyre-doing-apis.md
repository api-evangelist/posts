---
published: true
layout: post
title: "The Developers Who Don't Know They're Doing APIs"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-developers-who-dont-know-theyre-doing-apis.png
date: 2026-12-23 16:00:00 +0000
author: Kin Lane
tags:
  - Education
  - Developers
  - Kin Score
  - Standards
  - API Literacy
---
There is a developer at almost every company I talk to who is doing APIs every single day and would not describe their work that way. They are wiring up a payment provider. They are pulling data out of a CRM and pushing it into a warehouse. They are standing up a little service so the mobile team has something to call. That is API work. All of it.

They just never got the memo that there is a whole world of standards, specifications, and practices sitting around the thing they are doing.

## They show up in the scores

When I run providers through the Kin Score, I see the fingerprints of these developers everywhere. No OpenAPI. Error responses that are whatever the framework spit out. Authentication that works but isn't documented anywhere a machine could find it. No versioning story. No changelog. Nothing at a well-known location.

It is easy to look at a low score and assume somebody didn't care. I used to do that more than I'd like to admit. But when you actually talk to the people behind those APIs, the story is almost never "we knew and we didn't bother." It's "I didn't know that was a thing."

## This is an education gap

I want to be really clear about this. A developer who has never heard of OpenAPI is not negligent. They are uninformed, and that is a very different problem with a very different fix.

Nobody sat them down. Their computer science program didn't cover it. Their bootcamp taught them how to build a REST endpoint in a weekend, not how to describe it. Their first job handed them a ticket that said "integrate with X" and a deadline. They figured it out, they shipped it, and they moved on to the next ticket. That's what we asked them to do.

The API community has spent a lot of years talking to itself. Conferences full of people who already know what a spec is. Blog posts (guilty) that assume you know why a schema matters. We built a vocabulary and then acted surprised that the people who never got invited to the conversation don't speak it.

## Meet them where they are

If you want these developers to do better, you have to start from what they are already doing, not from what you wish they were doing.

Don't lead with the specification. Lead with the pain. They already know the pain of an integration breaking at 2am because someone changed a field. They already know what it's like to inherit a service with no docs. They already know what it feels like to answer the same Slack question about how auth works for the fifth time. Start there. Then show them the thing that makes that pain go away, and tell them it has a name.

A few things I've seen actually work:

- Generate an OpenAPI from what they already built, then show them what it unlocks. Docs, mocks, tests, SDKs. The value has to come before the lecture.
- Show them their own score, privately, with the two or three things that would move it most. Not a list of forty violations.
- Put the standard in their tools. A linter in the editor teaches more than a governance wiki nobody reads.
- Treat questions as signal, not as failure. Every "what is this?" is the gap showing itself to you.

## Nobody is coming to teach them

Here is the part that bothers me. There is no system responsible for this. Companies assume developers will pick it up. Developers assume someone would have told them if it mattered. Vendors assume their docs are the education. And the gap just sits there, getting wider as more people start building integrations every day.

So I'm going to keep doing what I can. Scoring things so the gap is visible. Writing it down in plain language. Trying to talk to the developer who doesn't know they are doing APIs instead of the one who has been to every conference.

If you're one of those developers, welcome. You've been doing this the whole time. There's just a lot more to it than anyone told you, and most of it will make your life easier.
