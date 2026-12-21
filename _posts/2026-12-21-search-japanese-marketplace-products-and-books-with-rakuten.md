---
published: true
layout: post
title: 'Search Japanese Marketplace Products And Books With Rakuten'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/search-japanese-marketplace-products-and-books-with-rakuten.png
date: 2026-12-21 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Rakuten
  - Marketplaces
  - E-Commerce
  - Travel
---

If you sell into Japan, compare prices against Japanese marketplaces, or run a site that recommends books, music or games to a Japanese audience, you have probably found yourself copying product details out of a browser by hand. You do not have to. [Rakuten](https://apis.io/providers/rakuten/) offers this information through an API, which is simply a way for software, or an AI assistant working on your behalf, to ask Rakuten a question and get a structured answer back instead of a web page.

## What Rakuten does

Rakuten Group is a Japan-headquartered internet company that spans e-commerce through the Rakuten Ichiba marketplace, banking and cards, books and eBooks through Rakuten Books and Kobo, travel through Rakuten Travel, mobile service and advertising. Alongside all of that it has run a long-standing public developer platform, Rakuten Web Services, that lets anyone search its catalogs. Those search APIs use a Rakuten application ID and are read-only, meaning you can look things up but not change anything. Rakuten separately runs merchant-facing APIs for sellers and Rakuten Pay, and those are partner-gated. You can learn more about the company on the [Rakuten corporate website](https://global.rakuten.com/corp/).

## What you can get done

### [Marketplaces](https://apis.io/capabilities/marketplaces/)

The business outcome here is product discovery in one of Japan's largest online marketplaces. Rakuten Ichiba organizes everything it sells into a tree of genres, or categories, and that tree is the backbone for browsing, filtering and building your own category pages that line up with how Japanese shoppers actually navigate.

- `GET /ichibagt/api/IchibaGenre/Search/20260401` returns the Ichiba genre tree, so you can walk from broad categories down to specific ones and use them to drive search and navigation.

The capability mapping on APIs.io only covers that genre operation today, but the provider profile lists a wider set of search APIs that round out the story:

- The [Rakuten Ichiba Item Search API](https://apis.io/apis/rakuten/ichiba-item-search/) searches marketplace items by keyword and parameters, returning titles, prices, images and shop information. This is the one for price checks and product research.
- The [Rakuten Ichiba Ranking API](https://apis.io/apis/rakuten/ichiba-item-ranking/) returns top-ranked items by genre, age and gender, which is useful for trend spotting and bestseller displays.
- The [Rakuten Item Price Navi API](https://apis.io/apis/rakuten/ichiba-product-search/) aggregates product records with price comparisons across multiple shops, along with ratings and reviews.
- The [Rakuten Ichiba Tag Search API](https://apis.io/apis/rakuten/ichiba-tag-search/) returns the tags that belong to a genre, for narrowing results the way a shopper would with filters.

### Books, music, video and games

Beyond the marketplace, Rakuten Books exposes its whole catalog. The [Rakuten Books Total Search API](https://apis.io/apis/rakuten/books-total-search/) searches books, CDs, DVDs, games, software and magazines in one go. If you need something narrower, there are dedicated searches: the [Book Search API](https://apis.io/apis/rakuten/books-book-search/) by title, author, ISBN or publisher, the [Foreign Book Search API](https://apis.io/apis/rakuten/books-foreign-search/) for mostly English-language titles, the [CD Search API](https://apis.io/apis/rakuten/books-cd-search/), the [DVD / Blu-ray Search API](https://apis.io/apis/rakuten/books-dvd-search/), the [Magazine Search API](https://apis.io/apis/rakuten/books-magazine-search/) and the [Game Search API](https://apis.io/apis/rakuten/books-game-search/). For a bookstore, a media review site or a library tool, this is a ready-made Japanese catalog.

### Hotels, recipes and golf

Rakuten describes its Web Services as also covering Rakuten Travel hotel search, Rakuten Recipe and Rakuten GORA golf courses. I could not find those mapped to capabilities on APIs.io yet, so check Rakuten's own documentation for the current details before you plan around them.

## Getting started

Rakuten's search APIs are free, with self-serve signup: you register for an application ID and call Rakuten's hosted endpoints directly. Cost details as we have them live in the [Rakuten pricing section on APIs.io](https://apis.io/providers/rakuten/#pricing). Rakuten's own documentation lives on its Rakuten Web Services developer site, with a page for each search API. Everything we have catalogued is on the [Rakuten profile on APIs.io](https://apis.io/providers/rakuten/).

If what you need is a reliable view of what is for sale in Japan and what it costs, start by getting an application ID and running a single item search for one of your own products.
