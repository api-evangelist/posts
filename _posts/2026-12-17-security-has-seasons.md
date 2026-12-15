---
published: true
layout: post
title: 'Security Has Seasons'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/security-has-seasons.png
date: 2026-12-17 16:00:00 +0000
author: Kin Lane
tags:
  - Security
  - MCP
  - API Sprawl
  - Evangelism
---
I'm going to say something that might get me in trouble with security folks. Security has seasons and cycles. The majority of the time people are talking about security, it doesn't actually matter.

I don't mean security doesn't matter. It matters a great deal. I mean that most of the talk about it doesn't land with anyone who can do something about it.

## The short seasons

Security people only care about a specific security problem for very short seasons, and you've got to get them in those moments. Something happens. A new class of attack shows up. An audit is coming. A regulation lands. A peer company has a bad week. For a short stretch, everyone is listening, budgets open up, and the questions are real.

Then the season ends. Everyone goes back to the hundred other things on their plate. Your carefully written post about API authorization patterns goes back to being something people intend to read.

I've watched this cycle play out for sixteen years. I don't think it's a character flaw on anyone's part. It's what happens when people have more risk than attention.

## Stop selling fear

The response from a lot of the industry is to try and manufacture the season. Scare people. Every vendor deck opens with a breach headline and a scary number. I don't do that, and I think it mostly backfires.

Fear-selling trains people to tune you out. If every week is an emergency, nothing is. And when the real season arrives, you've already spent your credibility on the fake ones.

What I'd rather do is be ready. Have the simple, clear, practical guidance sitting there when people come looking. Here's what your APIs look like from the outside. Here's the one or two things to fix first. Not a hundred-page framework. A short list.

## A new season may be opening

Here's why I'm thinking about this right now. We never really got API sprawl under control. Most organizations still don't know how many APIs they have, who owns them, or which ones are exposed.

Now we are layering MCP servers on top of all of that. Teams are standing up MCP servers to give agents access to systems, often quickly, often outside whatever governance existed for the APIs. So now we have MCP sprawl sitting on top of API sprawl. The surface area is growing, and a lot of it is being wired up by people who never went through the API education the rest of us did.

That feels like the beginning of a season. Not because I want it to be, but because the pieces are all there. When agents start doing things with access nobody fully mapped, someone is going to notice.

## Common language and hygiene

When that season comes, the answer isn't going to be exotic. It's going to be the same boring stuff: know what you have, describe it in a machine-readable way, use consistent authentication, know who owns it, have a way to turn it off. Strict hygiene.

And it's going to require common language. An MCP conversation is basically the same conversation as an API conversation. If security, the business, and engineering can't talk about the API layer in the same terms, they won't be able to talk about the agent layer either.

## Be ready, don't be loud

So my advice to anyone working on API security, governance, or discovery is to stop shouting and start preparing. Know your APIs. Know what's exposed. Have a short, plain-language answer ready for what to do first.

The season will come. It always does. When it does, people will listen to whoever has been quietly getting it right, not whoever has been yelling the loudest.
