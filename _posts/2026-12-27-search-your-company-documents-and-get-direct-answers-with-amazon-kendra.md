---
published: true
layout: post
title: 'Search Your Company Documents And Get Direct Answers With Amazon Kendra'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/search-your-company-documents-and-get-direct-answers-with-amazon-kendra.png
date: 2026-12-27 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Amazon Kendra
  - Retrieval & Embeddings
  - Enterprise Search
  - Knowledge Management
---
Most businesses have the answer to almost every internal question written down somewhere. It is in a policy PDF, a wiki page, a shared drive, a support FAQ. The problem is finding it. If you have ever wished your team could just ask "what is our refund policy for enterprise customers?" and get the paragraph back instead of a list of forty files, that is the job [Amazon Kendra](https://apis.io/providers/amazon-kendra/) does. And it does it through an API, which means your own software, your intranet, or an AI assistant can ask the questions for you.

An API is simply a way for one piece of software to ask another piece of software to do something. You do not need to know how to build one to understand what it makes possible, and that is what I want to walk through here.

## What Amazon Kendra does

Amazon Kendra is an enterprise search service from Amazon Web Services. In Amazon's words, it is an intelligent search service powered by machine learning that lets organizations index and search across multiple data sources and answer natural language queries. Put plainly: you point it at the places your documents live, it builds an index (a searchable catalog of everything it read), and then people or software can ask it questions in ordinary sentences. You can read more on the [Amazon Kendra website](https://aws.amazon.com/kendra/).

## What you can get done

### [Retrieval & Embeddings](https://apis.io/capabilities/retrieval-embeddings/)

The heart of Kendra is retrieval: taking a question and pulling back the most relevant answers and passages from your own content. This is the piece that makes a company chatbot answer from your documents instead of making things up, which is what people mean when they talk about "grounding" an AI on organizational data. It also lets you learn from what people click so results get better over time.

- `POST /#Query` searches your index with a plain text question and can filter and sort by document attributes.
- `POST /#Retrieve` pulls back longer passages for a question, which is useful when you feed the answer to an AI assistant.
- `POST /#SubmitFeedback` tells Kendra which results people clicked on or marked relevant, so ranking improves.
- `POST /#Rescore` re-ranks a list of results from another search service using Kendra's intelligent ranking.
- `POST /#ClearQuerySuggestions` resets the type-ahead suggestions on an index when they have gone stale.

Behind that one capability sit a family of APIs for running the whole search operation: the [Indexes API](https://apis.io/apis/amazon-kendra/amazon-kendra-indexes-api/) to create indexes, the [Data Sources API](https://apis.io/apis/amazon-kendra/amazon-kendra-data-sources-api/) to connect where your content lives, the [FAQs API](https://apis.io/apis/amazon-kendra/amazon-kendra-faqs-api/) for question-and-answer pairs, and the [Thesaurus API](https://apis.io/apis/amazon-kendra/amazon-kendra-thesaurus-api/) so your internal jargon and synonyms match.

## Workflows that put it together

A workflow is a recipe: several API calls made in order to finish a whole job. We have described these as Arazzo workflows, an open format for writing those recipes down so software can follow them.

- [Provision Index and Start First Sync](https://apis.io/arazzos/amazon-kendra/amazon-kendra-provision-index-and-sync-workflow/) creates an index, attaches a data source, and kicks off the first sync.
- [Ingest Documents and Query](https://apis.io/arazzos/amazon-kendra/amazon-kendra-ingest-documents-and-query-workflow/) uploads documents directly, waits for indexing, then runs a search.
- [Create FAQ and Query](https://apis.io/arazzos/amazon-kendra/amazon-kendra-create-faq-and-query-workflow/) loads an FAQ file and queries for FAQ-backed answers.
- [Create Thesaurus and Query](https://apis.io/arazzos/amazon-kendra/amazon-kendra-create-thesaurus-and-query-workflow/) loads your custom synonyms and runs a synonym-aware search.
- [Query Suggestions then Search](https://apis.io/arazzos/amazon-kendra/amazon-kendra-query-suggestions-then-search-workflow/) offers type-ahead suggestions, then searches with the top one.
- [Refresh Documents](https://apis.io/arazzos/amazon-kendra/amazon-kendra-refresh-documents-workflow/) removes stale documents and uploads fresh versions.
- [Create Search Experience](https://apis.io/arazzos/amazon-kendra/amazon-kendra-create-search-experience-workflow/) stands up a hosted search page on top of an index.

## Ask for it in plain language

We also publish conversational phrasing overlays for Kendra, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions the overlay connects to the API:

- "How do I search an index with a plain text query?"
- "How do I get longer semantically relevant passages for a query?"
- "How do I tell Kendra which search results a user clicked on?"
- "How do I give users or groups access to my search application?"
- "Can I rescore a list of documents against a search query?"

You can see one of them in the [Data Sources phrasing overlay](https://apis.io/overlays/amazon-kendra/amazon-kendra-data-sources-api-phrasing-overlay/).

## Getting started

Kendra is self-serve with a free trial, and it is a hosted service, so you call Amazon's endpoint rather than run anything yourself. Amazon's [developer guide](https://docs.aws.amazon.com/kendra/latest/dg/what-is-kendra.html) is the place to begin. On cost, the [pricing section of the APIs.io profile](https://apis.io/providers/amazon-kendra/#pricing) lists what we found; as one example, the GenAI Enterprise Edition base index is listed at $0.32 per hour, and Amazon keeps its own [pricing page](https://aws.amazon.com/kendra/pricing/). Browse the full [Amazon Kendra profile on APIs.io](https://apis.io/providers/amazon-kendra/), starting with the [Queries API](https://apis.io/apis/amazon-kendra/amazon-kendra-queries-api/) and the [Documents API](https://apis.io/apis/amazon-kendra/amazon-kendra-documents-api/).

If your team keeps asking the same questions, gather the documents that hold the answers and run the first workflow above against them.
