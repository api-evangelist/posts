---
published: true
layout: post
title: 'What Can an Agent Actually Buy?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-can-an-agent-actually-buy.png
date: '2026-12-20 14:00:00 +0000'
author: Kin Lane
tags:
  - Agentic Commerce
  - Agents
  - Payments
  - APIs.io
---
Yesterday I wrote about [whether an agent can find your checkout](/2026/12/19/can-an-agent-find-your-checkout/). Today I wanted to answer the question that comes right after it. If an agent goes shopping right now, what is actually on the shelf?

APIs.io tracks every provider whose website publishes an agentic commerce discovery document, either a UCP (Universal Commerce Protocol) document or an ACP (Agentic Commerce Protocol) one. The last measurement, on November 25th, found [575 of them](https://apis.io/agentic-commerce/). The page tells you who they are and which protocol they speak. It doesn't tell you what they sell, so I went through all 575 and sorted them myself.

## Mostly it is Shopify

452 of the 575, or 79%, are Shopify stores. Their commerce documents point at Shopify's endpoints, not their own. Another 21 are on Wix. Only 94 publish a document of their own.

That tells you most of what you need to know. Agentic commerce didn't arrive one merchant at a time. A platform switched it on, and every store on that platform showed up at once.

## What is on the shelf

Sorted by what each one sells, roughly:

| What an agent can buy | About | For example |
|---|---|---|
| Food and drink | 105 | Liquid Death, Olipop, Cometeer, Cirkul, Kite Hill, Bassetts Ice Cream, grocery from Buncha and Haseel |
| Clothes, shoes and jewelry | 75 | Tecovas, UNTUCKit, Dolls Kill, Kizik, Pair Eyewear, Ada Diamonds, Farfetch, ThredUp |
| Supplements and wellness | 60 | Withings, Elysium Health, ZBiotics, Therabody, Hyperice, David Protein |
| Beauty and personal care | 55 | Glossier, Supergoop!, Makeup by Mario, Honest Company, Beauty Pie, Quip |
| Electronics and gadgets | 35 | EcoFlow, Wyze, Native Instruments, Soundboks, Backbone, Atari, HP |
| Kids, baby and toys | 25 | Toys R Us, Mattel, Owlet, Nanit, ByHeart, Osmo |
| Home, kitchen and furniture | 25 | Brooklinen, Caraway, Our Place, Nanoleaf, IKEA, The Home Depot, Ace Hardware |
| Sports, outdoors and bikes | 25 | Rad Power Bikes, Aventon, Super73, Arccos Golf, Biolite, Academy Sports |
| Pets | 15 | Chewy, Pet Circle, Petstore.com, Embark dog DNA tests |
| Gifts, flowers and books | 8 | UrbanStems, Lovepop, Barnes & Noble |

These counts are approximate. I sorted by each provider's tags and description, and a few land in the wrong row. The shape is right, though. If you send an agent shopping today, it is mostly buying from direct-to-consumer brands: something to drink, something to wear, something to take in the morning.

## The part I find more interesting

The 94 providers that publish their own document are a different crowd. Most of them don't sell products. They sell services an agent might need while it works:

- **APIs and data.** [Telnyx](https://apis.io/providers/telnyx/) for voice and SMS, [Firecrawl](https://apis.io/providers/firecrawl/) for web scraping, Airbyte for data integration, ipvolt for proxies, fetcher.sh for pay-per-call web data, JobsPipe for job postings.
- **Work in the physical world.** SMKlog sells shipping labels, PostalForm sends physical and certified mail, and massprint and Bolot Studio print on demand. A.X.E.L files UK company accounts.
- **Travel and going out.** Award flight search, airport lounge listings, a hotel in the Allgäu, Dubai dinner reservations, event tickets, Groupon and MoviePass.
- **Payments for agents.** PayPal, Agentcard (virtual cards issued to agents), AurasPay (stablecoins), Forter (fraud), plus a few stores built only for agents, like the SCVD General Store and the A2A Cosmetics and A2A Grocery hubs.

The Shopify stores are retail with a new front door. This smaller group is something new: an agent buying a capability in the middle of a task, like mailing a letter, pulling a page of data, or sending a text, then carrying on.

## Not everything is for sale

About 20 of the 575 have nothing an agent could buy. There's a lunar robotics company, a gene-therapy manufacturer, an electric aircraft company and an endpoint security company that no longer operates. They show up because their site is on a platform that serves the document by default. Publishing a document isn't the same as having a checkout behind it, and agents will need to tell the difference.

## Where this leaves you

At the last measurement, an agent could buy a lot of sparkling water and almost no APIs. That's starting to change, but slowly. If you sell an API, your customers' agents can't buy from you unless you publish one of these documents yourself. Your platform won't do it for you.

The [full list is on APIs.io](https://apis.io/agentic-commerce/), with the [data as JSON](https://apis.io/agentic-commerce/data.json). If you want to be on the short list of APIs an agent can buy, the [Agentic Commerce fix kit](https://kits.apievangelist.com/kits/agentic-commerce/) shows you how.
