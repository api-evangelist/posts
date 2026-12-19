---
published: true
layout: post
title: 'Look Up Facts About Any Person, Place Or Thing With Wikidata'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/look-up-facts-about-any-person-place-or-thing-with-wikidata.png
date: 2026-12-19 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Wikidata
  - Data & Reference Information Services
  - Knowledge Graph
  - Open Data
---

Sometimes your business just needs to know things. What is this company, where is this city, what language is this product description written in, how do I describe this item to a French customer? You could pay someone to look it up and type it in, or you could ask Wikidata, the structured, machine-readable side of Wikipedia. It is reachable through an API, which means your software, or an AI assistant, can ask it questions directly and get clean answers back. I keep a profile of it on [APIs.io](https://apis.io/providers/wikidata/).

## What Wikidata does

Wikidata is a free, collaborative, multilingual knowledge graph hosted by the Wikimedia Foundation. A knowledge graph is a database of things (people, places, companies, products, ideas) and the facts that connect them. Wikidata provides structured linked data for Wikipedia and other Wikimedia projects, and it is a public platform anyone can read and edit. It exposes a Wikibase REST API for reading and writing entities, the MediaWiki Action API for batch retrieval and editing, a SPARQL endpoint for complex questions across the whole graph, linked data addresses for individual entities, a real-time stream of changes, and full database dumps for bulk processing. You can explore it on the [Wikidata website](https://www.wikidata.org/).

## What you can get done

I map what a provider offers into business capabilities, the outcomes you are after, and then to the operations, the individual API calls, that deliver them.

### [Data & Reference Information Services](https://apis.io/capabilities/data-reference-information-services/)

This is reference data: facts that other applications use. For a business, that might mean filling in a product catalog, enriching a customer record with the right description of a company or a place, or showing content to customers in their own language. Wikidata stores descriptions of each item in many languages, so a single lookup can give you the right text for the market you are selling into.

- `GET /entities/items/{item_id}/descriptions/{language_code}` gets an item's description in a given language.

Beyond that one capability, the profile lists separate APIs for [items](https://apis.io/apis/wikidata/wikidata-items-api/), [properties](https://apis.io/apis/wikidata/wikidata-properties-api/), [labels](https://apis.io/apis/wikidata/wikidata-labels-api/), [statements](https://apis.io/apis/wikidata/wikidata-statements-api/) and [descriptions](https://apis.io/apis/wikidata/wikidata-descriptions-api/). Statements are the individual facts, such as "this company was founded in this year", and labels are the names of things in each language.

## Ask for it in plain language

We publish conversational overlays for the Wikidata APIs, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- How do I get the description of a Wikidata item in a given language?
- What does a specific item say about itself in French or German?

You can see how it works on the [Wikidata Items phrasing overlay](https://apis.io/overlays/wikidata/wikidata-items-api-phrasing-overlay/), with more for [descriptions](https://apis.io/overlays/wikidata/wikidata-descriptions-api-phrasing-overlay/) and [labels](https://apis.io/overlays/wikidata/wikidata-labels-api-phrasing-overlay/).

## Getting started

Wikidata is a hosted service you call directly, and it is free to use, with an account if you want to edit. I keep what I know about cost in the [pricing section of the profile](https://apis.io/providers/wikidata/#pricing). The [Wikibase API documentation](https://www.mediawiki.org/wiki/Wikibase/API) covers reading and writing entities, the [Query Service user manual](https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual) covers asking bigger questions across the whole graph, and the [data access page](https://www.wikidata.org/wiki/Wikidata:Data_access#Linked_Data_Interface) explains the linked data interface. On APIs.io, start with the [Wikidata profile](https://apis.io/providers/wikidata/), the [MediaWiki Action API](https://apis.io/apis/wikidata/mediawiki-action-api/), the [SPARQL Query Service](https://apis.io/apis/wikidata/sparql-query-service/) and the [Recent Changes Event Stream](https://apis.io/apis/wikidata/event-stream/). If you have a spreadsheet of companies or places you keep filling in by hand, try looking a few of them up in Wikidata first.
