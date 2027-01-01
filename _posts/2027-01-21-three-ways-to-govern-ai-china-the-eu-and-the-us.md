---
published: true
layout: post
title: 'Three Ways to Govern AI: China, the EU, and the US'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/three-ways-to-govern-ai-china-the-eu-and-the-us.png
date: 2027-01-21 16:00:00 +0000
author: Kin Lane
tags:
  - Regulation
  - Artificial Intelligence
  - Governance
  - China
  - Europe
  - APIs.io
---

On 28 December China's State Council sent a draft Artificial Intelligence Law to the National People's Congress Standing Committee for its first reading. It has six chapters and 81 articles. That pushed me to add China to the regulation watch I run every day. The watch now reads the NPC's draft-law portal, China's national database of laws and regulations, and the Cyberspace Administration of China (CAC), next to Congress, the US states, the UK, Canada, Australia and the EU. I put seven Chinese records into the [regulations catalog on APIs.io](https://apis.io/regulations/), each translated from the official Chinese text. Once they were sitting beside the EU and US records, the differences and the overlaps were obvious, so here is how the three compare.

The short version: the EU regulates AI by **risk**. China regulates it by **type of service**, through its internet regulator. The US regulates it **state by state, sector by sector, and after the fact**. Even so, all three are arriving at the same handful of duties that show up at the API.

## Three architectures

**The EU** has one law, the [AI Act](https://apis.io/regulations/eu-ai-act/), applied in phases. Prohibited practices and AI literacy have applied since February 2025, and general-purpose model duties since August 2025. General application, including the Article 50 transparency duties, started in August 2026. The 2026 Digital Omnibus then pushed the high-risk obligations out, to December 2027 for the Annex III uses and August 2028 for AI built into regulated products. Scope is set by a risk ladder: banned, high-risk, transparency-only, minimal. It applies to anyone whose system is placed on the EU market or whose output is used in the EU, wherever that provider is based.

**China** has never had one AI law. It has a stack of rules from the Cyberspace Administration, each written within months of a new kind of service appearing:

- [Algorithmic recommendation](https://apis.io/regulations/china-algorithmic-recommendation-provisions/), in force since March 2022.
- [Deep synthesis](https://apis.io/regulations/china-deep-synthesis-provisions/), since January 2023.
- [Generative AI](https://apis.io/regulations/china-generative-ai-measures/), since August 2023, about eight months after ChatGPT launched.
- [AI content labeling](https://apis.io/regulations/china-ai-content-labeling-measures/), since September 2025.
- [AI companions](https://apis.io/regulations/china-anthropomorphic-ai-measures/), since July 2026.

The [Cybersecurity Law amendment](https://apis.io/regulations/china-cybersecurity-law/) that took effect last January added China's first AI article to a statute. The [draft AI Law](https://apis.io/regulations/china-ai-law/) would sit on top of the whole stack.

**The US** has no federal AI law. The CHATBOT Act, the Kids Online Safety Act and the Frontier Model Visibility Act are all on my tracked list, and none has passed. The rules come from the states. Colorado has the [rewritten Colorado AI Act](https://apis.io/regulations/colorado-ai-act/) for automated decisions about people, and the [Chatbot Safety Act](https://apis.io/regulations/colorado-chatbot-safety-act/) for conversational AI from 1 January 2027. New Jersey has a run of AI disclosure and companion bills that have passed the Assembly. The FTC uses the consumer protection powers it already has.

## Where the philosophies split

**Content control is China's defining feature.** Every CAC rule carries content duties. A service must not generate content that endangers national security or goes against "core socialist values", and it must stop, remove and report illegal content. Neither the EU nor the US has anything comparable. Their content concerns are narrow, specific harms: deepfakes, child abuse material, self-harm.

**China registers services before they go live.** Under the algorithmic recommendation rules, a provider with "public opinion attributes or social mobilization capacity" files its algorithm within ten working days of launch. The generative AI, deep synthesis and companion rules all reuse that filing system. The companion rules also require a safety assessment once a service reaches one million registered users or 100,000 monthly active users. That is why a Chinese model API either shows a filing number or it doesn't. The EU requires conformity assessment and registration only for high-risk systems. The US requires no registration at all.

**The EU is built on fundamental rights.** High-risk uses such as hiring, credit and education bring risk management, data governance, human oversight and logging. China protects people as consumers and users instead. They can switch off recommendations, delete the profile tags used to target them, and copy or delete their chat history. They are not treated as rights-holders who can push back against the state. In the US, Colorado is the closest to the EU, with notice and an appeal route when an automated system makes a consequential decision about you.

**China pairs every control with promotion.** The Cybersecurity Law's new AI article supports research, training data and compute. The draft AI Law gives a whole chapter to promoting development. The EU added innovation measures such as sandboxes and the Omnibus simplifications after the fact. The US has mostly expressed its position through what it leaves out.

**Speed differs by an order of magnitude.** China writes a targeted rule in months. The EU spent years on one comprehensive act and is already amending it. US states move fast but unevenly, so the same chatbot faces different rules in Denver, Trenton and Olympia.

## Where they converge

I care about this part most, because the convergence happens at the interface. Strip away the politics and the same duties keep showing up:

- **Tell people they are talking to AI.** China's companion rules require it, with pop-up reminders when a user seems dependent and a reminder every two hours of continuous use. The EU's Article 50 transparency duties require it. Colorado's Chatbot Safety Act requires it.
- **Label what the model makes.** China is the most precise. Visible labels go on the content, and labels in the file metadata record that it is synthetic, the provider's name or code, and a content number. Distribution platforms must read that metadata and label what they pass on, and app stores check AI apps before listing them. It is C2PA-style content provenance made mandatory, and it is effectively a data contract. The EU requires machine-readable marking. The US has a patchwork of state deepfake laws.
- **Protect minors.** China bans virtual partners and virtual relatives for minors outright and requires a minors' mode with guardian controls. Colorado requires age estimation and protections once an operator knows a user is a minor. The EU gets there indirectly, through the Digital Services Act and the AI Act's ban on exploiting vulnerabilities.
- **Have a crisis protocol.** China requires providers to intervene and contact a guardian or emergency contact when a user threatens self-harm. Colorado requires a self-harm protocol and an annual report on it to the Attorney General.
- **Give people a route to complain.** Every CAC rule requires a complaint channel with a published process and response time. Colorado requires an appeal route. The EU pairs high-risk systems with a right to an explanation.
- **Be able to leave.** China's companion rules say a provider must stop when a user asks to exit, and may not keep talking to hold them there. That is a cancellation-flow rule for conversations, and it will look familiar to anyone who has followed click-to-cancel.

## What this means if you provide an API

China is the most prescriptive about machine-readable artifacts: the labeling metadata, the filing number, the safety assessment. The EU asks the most in documentation and process, but only for high-risk systems and general-purpose models. The US asks the least up front and produces the most variation.

The four signals that cover most of all three regimes are the ones the inference measure on APIs.io already looks for:

- an AI disclosure;
- content labeling;
- an age or minors mechanism;
- a complaint or appeal route.

Three very different governments, starting from three different theories of what AI is for, have turned those four things from good practice into law.

Two caveats. China's AI Law text isn't public yet, so we don't know what its "critical AI" tier will cover. The NPC usually opens a draft for public comment after the first reading, and my watcher checks that portal every day. And the translations in these records are mine, not official; every record links the Chinese original.

I'll keep each of these records moving as the laws do. Every Monday, the Regulation Watch post covers what changed across all of them.
