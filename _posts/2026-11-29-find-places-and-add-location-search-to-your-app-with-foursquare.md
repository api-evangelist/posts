---
published: true
layout: post
title: 'Find Places And Add Location Search To Your App With Foursquare'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-places-and-add-location-search-to-your-app-with-foursquare.png
date: 2026-11-29 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Foursquare
  - Places & Points of Interest
  - Location
  - Geospatial
---

If you run a delivery service, a travel site, a real estate listing, or a store locator, sooner or later a customer types "coffee near me" or starts entering an address, and your website needs to know what is actually out there. You need the names of real places, where they are, whether they are open, and what people think of them, and you need that without building and maintaining a map of the world yourself. Foursquare does that work, and it offers it through an API. An API is a way for your own software, or an AI assistant acting for you, to ask Foursquare a question directly and get an answer back, without anyone clicking through a website. I keep a profile of Foursquare on [APIs.io](https://apis.io/providers/foursquare/), and this is what it lets you get done.

## What Foursquare does

Foursquare describes itself as a location intelligence platform. It maintains what it calls a global graph of points of interest, which Foursquare says covers more than 100 million of them. A "point of interest," or POI, is simply a place someone might want to find: a restaurant, a gas station, a park, a pharmacy. Alongside that place data, Foursquare offers developer tools for place search, geotagging, autocomplete, audience measurement and visit detection, across websites and mobile apps. You can read more on the [Foursquare website](https://foursquare.com/).

## What you can get done

### [Places and points of interest](https://apis.io/capabilities/places-points-of-interest/)

This is the core of what Foursquare offers: ask about places and get back useful, structured answers. Each piece below is a separate job a business commonly needs done.

**Search for places.** When a customer wants to find something nearby, your app asks Foursquare and shows the results. `GET /places/search` finds places, for example everything matching "pizza" near a given location. This is the call behind a store finder or a "what's around me" screen.

**Fill in the box as people type.** Autocomplete is the list of suggestions that appears while someone is still typing, so they do not have to spell out a full address or business name. `GET /autocomplete` returns suggestions for places, addresses and geographies from a partial query, which cuts down on typos and abandoned forms at checkout or signup.

**Get the details on one place.** Once someone picks a place, you usually want more about it. `GET /places/{fsq_place_id}` returns the attributes Foursquare holds for that place, where the `fsq_place_id` is Foursquare's own identifier for it. Two related calls add color: `GET /places/{fsq_place_id}/photos` returns photos associated with the place, and `GET /places/{fsq_place_id}/tips` returns tips, the short notes people have left about it.

**Turn a coordinate into a place.** A phone knows its latitude and longitude, but a person thinks in terms of "the bakery on Main Street." Geotagging is the job of working out which place a coordinate most likely belongs to. `GET /geotagging/candidates` returns the likely places for a location, so a photo, a check-in or a delivery drop-off can be labeled with a real name instead of a pair of numbers.

**Clean up your own list of places.** Many businesses already have a spreadsheet of locations, such as their franchise stores, their suppliers, or their customers' addresses, and the records are messy. `GET /places/match` takes one of your records and matches it to a Foursquare place, which helps you deduplicate a list and enrich it with Foursquare's details.

## Beyond place search

The place calls above are the part I have mapped to a capability, but the Foursquare profile lists more. The [Movement SDK](https://apis.io/apis/foursquare/movement-sdk/) is a toolkit for iOS, Android and React Native apps that turns a phone's background location signals into visits to places. The [Movement Geofence API](https://apis.io/apis/foursquare/movement-geofence-api/) manages geofences, which are invisible boundaries around a place that trigger an event when a device with the SDK enters or leaves. The [Measurement API](https://apis.io/apis/foursquare/measurement-api/) supports attribution and audience measurement using Foursquare visit panels, the kind of thing a marketer uses to learn whether an ad led to store visits. The [Studio Data API](https://apis.io/apis/foursquare/studio-data-api/) manages datasets, maps and visualizations in Foursquare Studio for geospatial analysis. And the [Ask API](https://apis.io/apis/foursquare/foursquare-ask-api/) offers natural-language place search with justifications, so a question phrased the way a person talks can come back with places and the reasons they were picked.

## Getting started

Foursquare is freemium with self-serve signup, so you can create an account and start without talking to sales, and it is a hosted service, meaning you call their endpoints rather than running anything yourself. For what things cost, see the [Pricing section of the Foursquare profile](https://apis.io/providers/foursquare/#pricing), which lists FSQ Spatial Desktop – Basic at $0/month through 2026. Foursquare's developer documentation includes a [Movement SDK overview](https://docs.foursquare.com/developer/docs/movement-sdk-overview) that explains how visit detection works in a mobile app.

On APIs.io you can browse the [Foursquare profile](https://apis.io/providers/foursquare/) along with individual APIs such as the [Search API](https://apis.io/apis/foursquare/foursquare-search-api/), the [Autocomplete API](https://apis.io/apis/foursquare/foursquare-autocomplete-api/), the [Details API](https://apis.io/apis/foursquare/foursquare-details-api/) and the [Geotagging API](https://apis.io/apis/foursquare/foursquare-geotagging-api/).

If your customers are typing addresses or hunting for places on your site today, start by wiring the Autocomplete API into that one form and see how much friction it removes.
