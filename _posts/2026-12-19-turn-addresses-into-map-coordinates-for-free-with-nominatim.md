---
published: true
layout: post
title: 'Turn Addresses Into Map Coordinates For Free With Nominatim'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/turn-addresses-into-map-coordinates-for-free-with-nominatim.png
date: 2026-12-19 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Nominatim
  - Geocoding
  - Maps
  - Open Source
---

You have a list of customer addresses and you want them on a map. Or you have GPS coordinates from a delivery driver's phone and you want to know what street they are on. This is called geocoding, and you do not always need a paid service to do it. Nominatim is the open source search engine behind OpenStreetMap, and it does geocoding through an API, which means your software, or an AI assistant, can send it an address and get back a point on the map, or the reverse. I keep a profile of it on [APIs.io](https://apis.io/providers/nominatim/).

## What Nominatim does

Nominatim is an open source search engine for OpenStreetMap data, the community-built map of the world. It supports forward geocoding (address to coordinates), reverse geocoding (coordinates to address), and address lookup by OpenStreetMap ID. The OpenStreetMap Foundation runs a free public instance under a published usage policy, and the project is widely self-hosted and resold by commercial providers such as MapTiler, LocationIQ and Geocode Earth. That last part matters for a business: you can start on the free public instance, and move to your own server or a paid host when your volume grows. You can read more on the [Nominatim website](https://nominatim.org/).

## What you can get done

I map what a provider offers into business capabilities, the outcomes you are after, and then to the operations, the individual API calls, that deliver them.

### [Geocoding](https://apis.io/capabilities/geocoding/)

Geocoding is the bridge between how people describe places (a street address, a business name) and how software stores them (a latitude and longitude). Once your addresses are coordinates, you can plot customers on a map, measure distances between them, group them into delivery areas, or find which store is closest to each one. Going the other way turns a raw location from a phone or a vehicle into an address a person can read.

- `GET /search` searches OpenStreetMap by name or address and returns coordinates, so you can turn an address into a point on the map.
- `GET /reverse` finds the address for a latitude and longitude.
- `GET /lookup` looks up the address details for a specific OpenStreetMap object by its ID.

The profile also lists smaller APIs for [service status](https://apis.io/apis/nominatim/nominatim-status-api/) and [place details](https://apis.io/apis/nominatim/nominatim-details-api/), the latter intended for debugging.

## Ask for it in plain language

We publish conversational overlays for the Nominatim APIs, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- How do I turn an address into a latitude and longitude?
- Can I search for a place by its name and get its coordinates?
- What is the address of a latitude and longitude?
- How do I get the address details for a node, way or relation in OpenStreetMap?

You can see how it works on the [Nominatim Lookup phrasing overlay](https://apis.io/overlays/nominatim/nominatim-lookup-api-phrasing-overlay/).

## Getting started

Nominatim is free and open source. The public instance is shared, so read its usage policy before sending it a big batch; heavier use is what self-hosting and the commercial hosts are for. I keep what I know about cost in the [pricing section of the profile](https://apis.io/providers/nominatim/#pricing). The [API overview documentation](https://nominatim.org/release-docs/develop/api/Overview/) explains every endpoint. On APIs.io, start with the [Nominatim profile](https://apis.io/providers/nominatim/), the [Search API](https://apis.io/apis/nominatim/nominatim-search-api/), the [Reverse API](https://apis.io/apis/nominatim/nominatim-reverse-api/) and the [Lookup API](https://apis.io/apis/nominatim/nominatim-lookup-api/). Try geocoding a handful of your own customer addresses before you pay anyone to do it.
