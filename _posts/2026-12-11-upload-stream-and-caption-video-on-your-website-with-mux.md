---
published: true
layout: post
title: 'Upload, Stream And Caption Video On Your Website With Mux'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/upload-stream-and-caption-video-on-your-website-with-mux.png
date: 2026-12-11 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Mux
  - Media Asset Management
  - OTT & Streaming Delivery
  - Content Protection & DRM Management
  - Speech & Voice
  - Video Streaming
  - Video Infrastructure
---

If your business needs video on its website or in its app, whether that is course lessons, product demos, customer uploads or a live event, the hard part is not pressing record. It is getting the file uploaded, converted so it plays well on every phone and laptop, captioned, protected from being copied, and streamed live when you need it. Mux does that work, and it does it through an API, which means your software, or an AI assistant you point at it, can handle each step instead of someone wrestling with video files. My profile of Mux is on [APIs.io](https://apis.io/providers/mux-com/).

## What Mux does

Mux is a video infrastructure platform. It handles ingesting, encoding, storing, delivering and analyzing video. Its products include Mux Video for on-demand and live streaming, Mux Data for measuring the quality viewers actually experience, Mux Robots for AI jobs like captions, chapters, summaries and moderation, and Mux Player for dropping a player into your pages. You can read more on [Mux's website](https://www.mux.com/).

## What you can get done

### Keep a library of your videos

The [Media Asset Management](https://apis.io/capabilities/media-asset-management/) capability is your video library. Each video you add becomes an asset, and you can check when it is ready to play, change its settings or remove it.

- `POST /video/v1/assets` creates a new video asset from a file.
- `GET /video/v1/assets` lists the videos in your account.
- `GET /video/v1/assets/{ASSET_ID}` tells you whether a video is ready to play.
- `PATCH /video/v1/assets/{ASSET_ID}` changes a video's settings after it is created.
- `DELETE /video/v1/assets/{ASSET_ID}` permanently deletes a video.

Related to this, the [Asset Ingest & Quality Control](https://apis.io/capabilities/asset-ingest-quality-control/) capability lets your customers upload video straight from their browser: `POST /video/v1/uploads` creates an upload address, and `GET /video/v1/uploads/{UPLOAD_ID}` checks whether it finished and became a video.

### Stream live

The [OTT & Streaming Delivery](https://apis.io/capabilities/ott-streaming-delivery/) capability is about broadcasting live, to an audience watching on the web, phones or TV apps.

- `POST /video/v1/live-streams` sets up a new live stream your broadcasting software can send to.
- `GET /video/v1/live-streams` lists your live streams and shows which are active.
- `GET /video/v1/live_streams/{LIVE_STREAM_ID}` returns the details of one stream.

### Protect your content

The [Content Protection & DRM Management](https://apis.io/capabilities/content-protection-drm-management/) capability keeps your videos from being played where you do not want them. DRM, or digital rights management, is the encryption that stops paid video from being copied.

- `POST /video/v1/playback-restrictions` stops other websites from embedding your videos.
- `GET /video/v1/playback-restrictions` lists the restrictions you have set up.
- `DELETE /video/v1/playback-restrictions/{PLAYBACK_RESTRICTION_ID}` removes one you no longer need.
- `GET /video/v1/drm-configurations` lists the DRM configurations available in your account.

### Caption, transcribe and translate

The [Speech & Voice](https://apis.io/capabilities/speech-voice/) and [Localisation & Versioning Management](https://apis.io/capabilities/localisation-versioning-management/) capabilities make your video readable and reachable in other languages.

- `POST /video/v1/transcription-vocabularies` teaches automatic captions your brand names and jargon.
- `GET /{PLAYBACK_ID}/text/{TRACK_ID}.vtt` downloads a video's captions as a caption file.
- `GET /{PLAYBACK_ID}/text/{TRACK_ID}.txt` downloads a plain-text transcript of what is said.
- `POST /robots/v0/jobs/translate-captions` translates a video's captions into another language.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to finish one bigger job. Mux has 26 described on APIs.io, including:

- [Add Caption Track to Asset](https://apis.io/arazzos/mux-com/mux-com-asset-add-caption-track-workflow/) creates a video, waits for it, attaches captions and confirms they are ready.
- [AI Summarize Asset](https://apis.io/arazzos/mux-com/mux-com-ai-summarize-asset-workflow/) creates a video and runs an AI job that summarizes it.
- [Generate Downloadable Static Rendition](https://apis.io/arazzos/mux-com/mux-com-asset-mp4-rendition-workflow/) produces an MP4 file people can download.
- [Account Delivery Usage Audit](https://apis.io/arazzos/mux-com/mux-com-account-delivery-usage-workflow/) lists delivery usage per video for a period, so you can check what you are billed for.
- [Asset Library Drilldown](https://apis.io/arazzos/mux-com/mux-com-asset-library-drilldown-workflow/) lists your videos and reads one in full detail.

## Ask for it in plain language

We publish 36 conversational overlays for Mux. Each maps plain questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions they map:

- "How do I let users upload a video straight from their browser?"
- "Is my video asset ready to play yet?"
- "How do I set up a new live stream my encoder can broadcast to?"
- "How do I stop other websites from embedding my videos?"
- "Can I translate my English captions into Spanish automatically?"
- "How do I turn a segment of my Mux video into an animated GIF?"

See how one works in the [Animated Images API phrasing overlay](https://apis.io/overlays/mux-com/mux-com-animated-images-api-phrasing-overlay/).

## Getting started

Mux is a hosted service with self-serve signup, and it has a Free plan to start on; the details are in the [pricing section on its APIs.io profile](https://apis.io/providers/mux-com/#pricing). Begin with [stream video files](https://www.mux.com/docs/core/stream-video-files), then [start live streaming](https://www.mux.com/docs/guides/start-live-streaming). On APIs.io, look at the [Assets API](https://apis.io/apis/mux-com/mux-com-assets-api/), the [Captions and Transcripts API](https://apis.io/apis/mux-com/mux-com-captions-and-transcripts-api/) and [Mux Webhooks](https://apis.io/apis/mux-com/webhooks/), all from the [Mux profile](https://apis.io/providers/mux-com/).

Sign up for the free plan, upload one video, and add captions to it; that afternoon will tell you whether Mux fits.
