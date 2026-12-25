---
published: true
layout: post
title: 'Add A Custom Search Engine To Your Website With Google Custom Search'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/add-a-custom-search-engine-to-your-website-with-google-custom-search.png
date: 2026-12-25 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Google Custom Search
  - Web Data
  - Search
  - Web Search
---

If you run a website, a knowledge base, or a small online store, sooner or later someone asks for a search box that actually works. Maybe you want visitors to search only your own pages, or a handful of trusted sites in your industry, and get results that look like the ones they already know from Google. [Google Custom Search](https://apis.io/providers/google-custom-search/) lets you do that through an API, which is a way for software, or an AI assistant working on your behalf, to ask Google for search results and get them back as structured data your site or app can display however it likes.

## What Google Custom Search does

The Google Custom Search JSON API runs searches over a website or a collection of websites that you choose. When you ask it something, it hands back the search results, including web pages and images, along with information about the search that was performed and the search engine that performed it. You set up the engine once, deciding which sites it covers, and then your software sends queries to it. It comes from [Google](https://www.google.com/).

That is the whole idea, and it is a useful one. Instead of building and maintaining your own search index, you borrow Google's and point it at the sites that matter to you.

## What you can get done

### [Web Data](https://apis.io/capabilities/web-data/)

This is search over the open web delivered as data, so another application can use it. For a business that means a search page on your own site, a research tool that only looks at sources you trust, or an internal app where staff can look things up across a set of partner or supplier sites without leaving the screen they are working in. Two operations, which are individual calls the API answers, cover it:

- `GET /customsearch/v1` searches the web with your Programmable Search Engine, the configured engine that decides which sites are in scope, and returns the matching results.
- `GET /customsearch/v1/siterestrict` searches within a site restriction, for when you want results limited tightly to the specific sites you have set up.

Both are reads. You send a query, you get results back, and nothing about your account or anyone else's data is changed. That makes it one of the simpler APIs to put to work.

## Ask for it in plain language

We publish a conversational overlay for this API, a layer that maps everyday questions to the operation that answers them, so an AI assistant knows which call to make when you ask it something. These are the kinds of questions it maps:

- How do I search the web with my Programmable Search Engine?
- Can I limit a web search to a single site?
- Can I limit a Custom Search Engine query to a single website?
- Which parameters restrict search results to a site or its country?

You can see the full mapping on the [Google Custom Search phrasing overlay](https://apis.io/overlays/google-custom-search/google-custom-search-cse-api-phrasing-overlay/). If you are wiring search into a chatbot or an assistant for your customers, this is the piece that lets it go from a plain question to a real search.

## Getting started

Access is freemium with self-serve signup, and it is a hosted service, so you call Google's endpoint and do not run anything yourself. On cost, Google's free tier allows 100 search queries per day for free, and you can see the rest of the plans in the [pricing section of the APIs.io profile](https://apis.io/providers/google-custom-search/#pricing). Google's [introduction and authentication guide](https://developers.google.com/custom-search/v1/introduction) explains how to get a key and set up your engine, and the [REST reference](https://developers.google.com/custom-search/v1/reference/rest) lists every parameter you can send.

The [Google Custom Search profile on APIs.io](https://apis.io/providers/google-custom-search/) collects all of this in one place, and the [Custom Search API page](https://apis.io/apis/google-custom-search/google-custom-search-cse-api/) carries the OpenAPI definition your developer, or your assistant, can work from directly.

If what you need is a search box that only looks where you tell it to, set up a Programmable Search Engine with your list of sites and try a few queries against it today.
