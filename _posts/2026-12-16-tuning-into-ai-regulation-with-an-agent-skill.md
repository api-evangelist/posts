---
published: true
layout: post
title: 'Tuning Into AI Regulation With an Agent Skill'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/tuning-into-ai-regulation-with-an-agent-skill.png
date: 2026-12-16 14:00:00 +0000
author: Kin Lane
tags:
  - Regulation
  - Agent Skills
  - Artificial Intelligence
  - Fix Kits
  - Kin Score
---

A LinkedIn post said KYC is coming to open-weight AI. It was about the TRACE Act, H.R. 11301, introduced in the House on 9 December. It's a good hook. So I went and read the bill.

## What the bill actually says

The TRACE Act would have model platforms collect a name, country, affiliation, and a verified email and phone number before someone downloads a covered model. Individuals uploading one would show a government ID. Organizations would document their formation and verify their beneficial owners.

But "covered model" is doing a lot of work. Under §2(f)(5) it means a foundation model, agent or tool developed or provided by a foreign entity of concern, or derived from one. Fine-tuning, distilling, merging and quantizing all count as derived. A model also has to be over a parameter threshold Commerce sets later, be designated by Commerce, or be declared for offensive cyber or weapons use. A Llama or Mistral fine-tune isn't covered. A large Qwen or DeepSeek derivative would be. The bill has been referred to Energy and Commerce, and that's all so far.

Then there's the part that made me want to keep watching. In §2(f)(9), a download includes any transfer of the weights "through a website, command-line tool, or application programming interface." The safe harbor in §2(d)(3)(C) asks platforms to act within ten business days when a model card or repository description shows a model is covered. That's API surface, and it's model metadata that has to be machine-readable to work at scale. Things I can see from the outside.

## Why I'm watching

The [Kin Score](https://apievangelist.com/rating/) already has a regulatory layer. Some industries carry regimes with their own checks, like open banking and health interoperability. AI regulation is going to add regimes. I'd rather have the checks drafted while bills are moving than scramble after one passes.

The rule I'm holding myself to: an introduced bill is a preview. It's worth knowing about and writing up. It doesn't move a score until it's enacted, with an effective date. Most bills die. A rating shouldn't chase every one.

## Five legislatures, five APIs

I wanted the US Congress, all fifty states, the UK, Canada and the EU. That means five different APIs:

- **[Congress.gov](https://api.congress.gov/)** for federal bills, with a free key.
- **[Open States](https://open.pluralpolicy.com/)** for the states, with a free key.
- **The [UK Parliament Bills API](https://bills-api.parliament.uk/)**, no key.
- **[LEGISinfo](https://www.parl.ca/legisinfo/)** for Canada, a single JSON export of every bill since 2001.
- **[EUR-Lex](https://eur-lex.europa.eu/)** through the Publications Office SPARQL endpoint, for Commission proposals and adopted acts.

Each one has its own vocabulary for what a bill is and what stage it's at. Each one also has its own quirks:

- Congress.gov answers Python's default client with a Cloudflare 403. It looks like a bad key and isn't.
- Canada's export leaves the last-activity date blank on nearly every bill.
- Open States counts a record refresh as an update. Dozens of Hawaii bills nobody touched came back as new.
- Short titles hide the subject. "TRACE Act" matches no keyword, so the watcher reads the opening text of new federal bills.

The first pass went through about 4,400 bills from the five sources and kept 140 candidates. A daily digest now shows only what's new and what has changed stage.

A few things that are moving right now:
- New Jersey's data broker bills and its chatbot disclosure bills, out of committee.
- California's AB 21 on AI audits.
- Missouri's pre-filed frontier AI transparency act.
- The EU's Digital Omnibus on AI, already adopted as an amendment to the AI Act.
- Canada's C-36, the Protecting Privacy and Consumer Data Act.

## A collage, not a workflow

Wrapping this up taught me something about Agent Skills.

When I think about multiple API calls, I usually think about workflows. Call this, take the ID, call that. [Arazzo](https://www.openapis.org/arazzo) describes those sequences well. This isn't one. Nothing flows from Congress.gov into EUR-Lex. Each source stands alone and answers for its own jurisdiction. A sovereign legislature is a bounded context, with its own terms, its own stages, its own pace, and its own idea of what an update is. What I need is a collage: many sources laid side by side, each framed by its jurisdiction, so I can see the whole picture without pretending they're one system.

The calls aren't the hard part. The hard part is everything around them:
- getting the keys;
- knowing which source lies about dates and how;
- deciding which bills to ignore, which to watch, and which to track;
- reading a bill's definitions before believing its headline;
- turning a duty into a check you can verify from outside;
- running it every day;
- tuning the keywords when the language shifts.

That's setup, judgment and maintenance. None of it fits in an OpenAPI or an Arazzo document.

A skill holds all of it in one place. The scripts make the calls. The references hold the quirks and the triage method. The template and the worked example show what done looks like. The schedules keep it running. The rules travel with it: introduced isn't law, quote the section, it isn't legal advice. An agent can load all of that and do the work the way I'd do it. So can the person who has to maintain it next year.

I think this is where skills are strongest. Not as one more wrapper around one API, but as the bundle that spans many providers and the human process needed to make sense of them.

## The skill

I've packaged all of this as [AI Legislation Watch](https://skills.apievangelist.com/kits/ai-legislation-watch/). It includes:
- the watcher for all five sources and the daily digest;
- the triage method;
- a bill write-up template, with the TRACE Act write-up as the worked example;
- keyword tuning for health, finance, identity and telecom;
- schedules for launchd, cron and GitHub Actions.

It's standard-library Python, and three of the five sources need no key.

I'm running it every morning now. When a bill that touches APIs starts moving, I'll write it up here, with the section numbers.
