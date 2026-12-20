---
published: true
layout: post
title: 'Identify Songs And Pull Artist, Album And Chart Data With Shazam'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/identify-songs-and-pull-artist-album-and-chart-data-with-shazam.png
date: 2026-12-20 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Shazam
  - Audio & Music
  - Song Identification
  - Charts
  - Music
---

If you run a bar, a radio show, a fitness studio, a music blog, or an app where people talk about what they are listening to, you have probably wanted to answer the question "what song is this?" automatically, and then show the artist, the album and whether the track is climbing the charts. Shazam is the name most people already know for that, and its catalog is available to software through APIs, which let your app, or an AI assistant working on your behalf, ask Shazam for the answer directly. I keep a profile of it on [APIs.io](https://apis.io/providers/shazam/).

## What Shazam does

Shazam, owned by Apple, is a music recognition service: capture a short snippet of audio and it tells you the song. Around that it offers track details, artist information, lyrics and music charts, and it ties into Apple Music so people can save what they find. There are two routes for developers. The official one is Apple's ShazamKit framework, for building recognition into apps on Apple's platforms and Android. The other is a third-party REST API available through RapidAPI for song detection, chart data and artist lookups. You can learn more on the [Shazam website](https://www.shazam.com).

## What you can get done

I map what a provider offers into business capabilities, which are the outcomes you are after, and then to the operations, the individual API calls, that deliver them.

### [Audio & Music](https://apis.io/capabilities/audio-music/)

Once you know which song is playing, the value is in everything around it: who made it, what else they have made, what sounds similar, and how popular it is right now. That is what turns a song name into a playlist suggestion, a "now playing" card, or a weekly chart roundup for your audience.

- `GET /discovery/v5/{language}/{endpoint_country}/web/-/track/{track_id}` gets the details for one track.
- `GET /shazam/v3/{language}/{endpoint_country}/web/-/tracks/track-similarities-id-{track_id}` finds tracks related to one you already know, good for "you might also like".
- `GET /services/count/v2/web/track/{track_id}` reads how many times a track has been Shazamed, a rough signal of popularity.
- `GET /services/amapi/v1/catalog/{endpoint_country}/artists/{artist_id}` gets an artist's profile, and `GET /services/amapi/v1/catalog/{endpoint_country}/artists/{artist_id}/albums` lists their albums.
- `GET /services/amapi/v1/catalog/{endpoint_country}/playlists/{playlist_id}/tracks` pulls the tracks on a chart playlist, so you can show what is popular in a country or city.

The profile splits these into separate APIs on APIs.io: the [Shazam Recognition API](https://apis.io/apis/shazam/shazam-recognition-api/) for matching audio against the catalog, the [Shazam Search API](https://apis.io/apis/shazam/shazam-search-api/) for finding tracks and artists by name, the [Shazam Tracks API](https://apis.io/apis/shazam/shazam-tracks-api/), the [Shazam Artists API](https://apis.io/apis/shazam/shazam-artists-api/), the [Shazam Albums API](https://apis.io/apis/shazam/shazam-albums-api/), and the [Shazam Charts API](https://apis.io/apis/shazam/shazam-charts-api/) for charts by country, city and genre.

## Putting it to work

A simple flow covers most business uses. Recognize the song, look up the track, then pull the artist and their albums to fill out the page. Add the related tracks to suggest what to play next, and the chart playlists to keep a "what's hot" section fresh without anyone curating it by hand.

## Getting started

Decide first which route fits. If you are building an app on Apple's platforms, [ShazamKit](https://developer.apple.com/shazamkit/) is the official path, and Apple explains how to [create the media identifier and private key](https://developer.apple.com/help/account/capabilities/create-a-media-identifier-and-private-key/) you need to authenticate. If you want plain web calls, the Shazam API on RapidAPI is run by a third party and offers a free trial, with plans on its [pricing page](https://rapidapi.com/apidojo/api/shazam/pricing). I keep a summary in the [pricing section of the profile](https://apis.io/providers/shazam/#pricing). On APIs.io, start with the [Shazam profile](https://apis.io/providers/shazam/) and the [ShazamKit API](https://apis.io/apis/shazam/shazamkit/). Pick the one screen in your product where "what is this song" comes up, and build that first.
