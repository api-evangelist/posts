---
published: true
layout: post
title: 'Pull Encyclopedia Articles And Structured Facts Into Your App With Wikipedia'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/pull-encyclopedia-articles-and-structured-facts-into-your-app-with-wikipedia.png
date: 2026-12-15 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Wikipedia / MediaWiki
  - Content Management
  - Web Data
  - Open Data
  - Open Knowledge
---

A lot of businesses need reliable background information on things: a product page that explains a place, a research tool that needs a company's founding date, a catalog that wants a short description of every artist or species or city. Copying it from Wikipedia by hand works for ten items and falls apart at ten thousand. [Wikipedia](https://apis.io/providers/wikipedia/) offers this through APIs, which are a way for your own software, or an AI assistant acting for you, to fetch an article, read structured facts or even make an edit, without anyone copying and pasting.

## What Wikipedia does

Wikipedia is the free, multilingual online encyclopedia run by the non-profit Wikimedia Foundation. Its content and structured data are available through several public APIs: the original MediaWiki Action API, the MediaWiki Core REST API for reading, editing and searching pages, the Wikimedia REST API for page summaries, mobile HTML, math, citations and reading lists, the Wikidata Query Service for questions across the knowledge graph, and the commercial Wikimedia Enterprise APIs. The free APIs come with usage guidelines: identify yourself with a contactable User-Agent, make requests one after another, and have bots back off when the servers are busy. The site itself is at [wikipedia.org](https://www.wikipedia.org).

## What you can get done

### [Content Management](https://apis.io/capabilities/content-management/)

This is working with the articles themselves. You can pull a page ready to display, read its source, check its details without downloading the whole thing, and, if you are a contributor, create or edit pages.

- `GET /page/{title}/html` returns a page rendered as HTML, ready to show.
- `GET /page/{title}` returns a page's wikitext, the markup it is written in.
- `GET /page/{title}/bare` returns a page's details without its content.
- `GET /page/{title}/with_html` returns the details and the HTML in one call.
- `PUT /page/{title}` edits an existing page or creates it.
- `POST /page` creates a new page.

### [Web Data](https://apis.io/capabilities/web-data/)

Wikidata is Wikipedia's sister project: facts stored as structured data instead of prose, each thing an item (Q42 is Douglas Adams) and each kind of fact a property (P31 means "instance of"). This is how you get a date, a location or an identifier you can put straight into a database.

- `GET /v2/wikidata/items/{identifier}` reads a Wikidata item and everything it says.
- `GET /v2/wikidata/properties/{identifier}` reads what a property describes.
- `GET /v2/wikidata/labels/{identifier}` reads the label on an item or property.
- `POST /v2/wikidata/items/{identifier}` creates a new item.
- `POST /v2/wikidata/labels/{identifier}` adds a label.

## Ask for it in plain language

We publish a conversational overlay that maps plain questions onto these operations, so an assistant knows which call answers which question. These are the kinds of things you can ask:

- "How do I get the rendered HTML of a Wikipedia page?"
- "How do I read the wikitext of a Wikipedia page?"
- "Can I fetch both a page's metadata and its rendered HTML in one call?"
- "What does a Wikidata item Q42 contain?"
- "What does a Wikidata property P31 describe?"
- "How do I edit an existing Wikipedia page?"

You can see one of them in the [Wikipedia / MediaWiki Articles Api Phrasing Overlay](https://apis.io/overlays/wikipedia/wikipedia-articles-api-phrasing-overlay/).

## Getting started

Wikipedia is a hosted service you call over the web, with self-serve signup and a freemium model. The [pricing section of the Wikipedia profile](https://apis.io/providers/wikipedia/#pricing) lists a Free account, and the paid tier is [Wikimedia Enterprise](https://enterprise.wikimedia.com/pricing/), for businesses that need snapshots or a realtime feed at volume. The [MediaWiki API main page](https://www.mediawiki.org/wiki/API:Main_page), the [REST API reference](https://www.mediawiki.org/wiki/API:REST_API/Reference) and the [Wikimedia REST API](https://en.wikipedia.org/api/rest_v1/) are where to read next. On the [APIs.io profile](https://apis.io/providers/wikipedia/) you can open the individual APIs, such as the [articles API](https://apis.io/apis/wikipedia/wikipedia-articles-api/), the [Citation API](https://apis.io/apis/wikipedia/wikipedia-citation-api/) and the [Mobile API](https://apis.io/apis/wikipedia/wikipedia-mobile-api/).

If you only need a short description next to each item you sell or track, start by reading pages as HTML, and send a proper User-Agent from day one.
