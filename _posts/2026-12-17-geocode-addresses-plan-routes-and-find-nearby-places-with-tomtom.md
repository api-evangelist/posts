---
published: true
layout: post
title: 'Geocode Addresses, Plan Routes And Find Nearby Places With TomTom'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/geocode-addresses-plan-routes-and-find-nearby-places-with-tomtom.png
date: 2026-12-17 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - TomTom
  - Geocoding
  - Routing & Navigation
  - Places & Points of Interest
  - Maps & Tiles
  - Location
  - Transportation
---

If your business moves anything, deliveries, technicians, sales reps, or you simply need to know where your customers are, you keep running into the same questions. Where exactly is this address? How long will it take to get there? What is near this spot? Can I show it on a map on my website? TomTom answers all of those through an API, which is a way for software, or an AI assistant acting for you, to ask directly and get the answer back in a form your systems can use. I keep a profile of what they offer on [APIs.io](https://apis.io/providers/tomtom/).

## What TomTom does

[TomTom](https://www.tomtom.com/) provides location technology: maps, search, routing, traffic, navigation and automotive data. Its developer platform covers real-time traffic, route calculation, geocoding, points of interest search, geofencing, parking availability, fuel prices and electric vehicle routing. TomTom also provides an MCP server, which is a way of handing these location tools to an AI assistant.

## What you can get done

### [Turn addresses into coordinates and back](https://apis.io/capabilities/geocoding/)

Geocoding means converting a street address into latitude and longitude so software can work with it; reverse geocoding goes the other way. It is the first step for almost every location job, from cleaning a customer list to placing pins on a map.

- `GET /search/{versionNumber}/geocode/{query}.{ext}` turns an address or place name into coordinates.
- `GET /search/{versionNumber}/structuredGeocode.{ext}` does the same from separate fields such as street, number and city.
- `GET /search/{versionNumber}/reverseGeocode/{position}.{ext}` tells you the address at a given coordinate.
- `GET /search/{versionNumber}/reverseGeocode/crossStreet/{position}.{ext}` finds the nearest cross streets to a point.

### [Plan routes and drive times](https://apis.io/capabilities/routing-navigation/)

This is how you quote delivery times, plan a day of site visits, or work out which depot should serve a customer.

- `GET /routing/{versionNumber}/calculateRoute/{locations}/{contentType}` calculates a route, its distance and travel time, with options like avoiding toll roads.
- `POST /routing/{versionNumber}/calculateRoute/{locations}/{contentType}` does the same with extra instructions, such as areas to avoid.
- `POST /routing/{versionNumber}/batch/{contentType}` sends many route calculations in one request.
- `GET /routing/{versionNumber}/calculateReachableRange/{origin}/{contentType}` works out how far a vehicle can get from a starting point, including an electric vehicle on its remaining charge.

### [Find places nearby](https://apis.io/capabilities/places-points-of-interest/)

Points of interest are the businesses and landmarks on a map: fuel stations, restaurants, hospitals, shops. Searching them powers store finders and "nearest location" features.

- `GET /search/{versionNumber}/nearbySearch/.{ext}` finds places near a coordinate.
- `GET /search/{versionNumber}/poiSearch/{query}.{ext}` searches points of interest by name.
- `GET /search/{versionNumber}/categorySearch/{query}.{ext}` searches by category, such as "parking."
- `GET /search/{versionNumber}/geometrySearch/{query}.{ext}` searches inside an area you define.

### [Show maps and live traffic](https://apis.io/capabilities/maps-tiles/)

Maps on the web are built from tiles, small square images stitched together as you pan and zoom. These calls supply them, plus traffic layers on top.

- `GET /map/{versionNumber}/staticimage` renders a single map image, handy for emails and receipts.
- `GET /map/{versionNumber}/tile/{layer}/{style}/{zoom}/{X}/{Y}.{format}` fetches a map tile for a web map.
- `GET /traffic/services/{versionNumber}/incidentTile/{style}/{zoom}/{x}/{y}.{format}` shows accidents and jams as a map layer.
- `GET /traffic/map/{versionNumber}/tile/flow/{style}/{zoom}/{x}/{y}.{format}` shows how fast traffic is moving.

## Ask for it in plain language

We publish conversational overlays for these APIs, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of things you can ask:

- "How far and how long will it take to drive from London to Manchester?"
- "Can I get a route that avoids toll roads or motorways?"
- "How do I get a latitude and longitude for a street address or POI?"
- "What address or place name is located at a latitude and longitude?"
- "How do I find places near a coordinate?"
- "How do I show traffic jams and accidents on a map as a raster tile?"

You can read one in the [TomTom Batch Routing phrasing overlay](https://apis.io/overlays/tomtom/tomtom-batch-routing-api-phrasing-overlay/).

## Getting started

TomTom is a hosted service with self-serve signup on a freemium model. Their pricing page says you can start building with free monthly requests per API, no credit card needed; see the [pricing section of their APIs.io profile](https://apis.io/providers/tomtom/#pricing). TomTom's documentation includes guides for the [Fuel Prices API](https://developer.tomtom.com/fuel-prices-api/documentation/tomtom-maps/product-information/introduction), the [Parking Availability API](https://developer.tomtom.com/parking-availability-api/documentation/tomtom-maps/product-information/introduction) and the [Geofencing API](https://developer.tomtom.com/geofencing-api/documentation/product-information/introduction). On APIs.io you can browse the [Geocoding API](https://apis.io/apis/tomtom/tomtom-geocoding-api/), the [Batch Routing API](https://apis.io/apis/tomtom/tomtom-batch-routing-api/), the [Reachable Range API](https://apis.io/apis/tomtom/tomtom-reachable-range-api/) and the [Geofencing API](https://apis.io/apis/tomtom/tomtom-geofencing-api/), all from the [TomTom profile](https://apis.io/providers/tomtom/).

Start by geocoding your own customer list: once every address is a coordinate, routing and maps are one call away.
