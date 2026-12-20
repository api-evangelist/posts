---
published: true
layout: post
title: 'What The Secondary Market Says About Programmable Companies'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-the-secondary-market-says-about-programmable-companies.png
date: 2027-01-21 15:30:00 +0000
author: Kin Lane
tags:
  - Secondary Market
  - Private Markets
  - Research
  - APIs.io
  - Agent Readiness
---

I have spent the last couple of months working through every company I could find listed on the private secondary markets: Forge, Hiive, EquityZen, Nasdaq Private Market, Caplight, Linqto and Augment. These are the companies people are trading shares in before an IPO, and I wanted to know a simple thing about them. How many of them are programmable?

## The list

Across the seven venues there are just under 18,000 distinct companies. Once you take out duplicates, defunct companies and the ones that asked not to be listed, that leaves about 17,500. Most venues only link to their own listing page, not to the company, so a lot of the work was just finding each company's actual website and confirming it was the right one before profiling it.

As of this week about 10,500 of them, around 60%, are profiled in the [APIs.io](https://apis.io) catalog. The rest are working their way through the profiling pipeline a batch at a time.

## How many are programmable

Of the roughly 10,000 profiled secondary-market companies, about 27% publish an API I can find. That number is not uniform. It depends heavily on what the company does:

| Sector | Companies | Publishing APIs |
|---|---|---|
| Security & Identity | 506 | 64% |
| AI & Agents | 1,598 | 55% |
| Media, Marketing & Entertainment | 722 | 54% |
| Work & HR | 562 | 52% |
| Data & Developer Infrastructure | 1,806 | 49% |
| Fintech & Finance | 1,082 | 49% |
| Commerce & Retail | 934 | 47% |
| Mobility & Logistics | 597 | 39% |
| Industrial & Hardware | 1,042 | 32% |
| Healthcare & Medtech | 1,228 | 29% |
| Energy & Climate | 614 | 28% |
| Biotech & Pharma | 966 | 23% |

A company can sit in more than one sector, so the rows overlap. I grouped the sectors by hand from the tags on each profile, because the automated groupings kept folding artificial intelligence into a generic "company" bucket, and AI turns out to be the second-largest sector on the secondary market.

## What I take from it

The private market is split in two. Security, AI, media and HR companies are mostly programmable before they ever go public. Biotech, energy and healthcare are some of the biggest sectors by count, and most of those companies have no public API surface at all. That is not a judgment of the businesses. A drug developer doesn't need a developer portal. But it does tell you where the next wave of public APIs is, and isn't, going to come from.

To be clear, this is not investment advice and it is not a prediction of anything. It is a way of assessing a company: whether it is programmable, how agent-ready it is, how it presents itself at the front door, and whether there is a heartbeat behind it. The same signals I use for every provider in the catalog.

## What changes month to month

The venues add and drop companies constantly, so I now snapshot their listings on the first of every month and diff them against the last snapshot. New listings get queued for profiling, and the removals tell their own story about which companies were acquired, went public or quietly went away. I'll report on those changes as they accumulate.

Most of the companies still waiting to be profiled are stubs with nothing but a name and a website, which is why about a third of the profiled set has no sector yet. That share will shrink as the profiling catches up, and I'll update the numbers when it does. If you run one of these companies and want to see how you are represented, look yourself up on [APIs.io](https://apis.io) and tell me what I got wrong.
