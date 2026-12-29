---
published: true
layout: post
title: 'Transcribe Calls And Turn Text Into Speech Automatically With Deepgram'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/transcribe-calls-and-turn-text-into-speech-automatically-with-deepgram.png
date: 2026-12-29 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Deepgram
  - Speech & Voice
  - Language & Document Understanding
  - API Consumption Governance
  - Artificial Intelligence
  - Voice AI
---

If your business records sales calls, support conversations, meetings or podcasts, you probably have hours of audio that nobody has time to listen to again. You want it written down, searchable, split by who was speaking, and ideally summarized. Or you want the reverse: a script read aloud in a natural voice for a phone menu, a training video or an assistant. [Deepgram](https://apis.io/providers/deepgram/) does both through an API, which is a way for software, or an AI assistant working on your behalf, to send it audio or text and get the result back without anyone clicking through a screen.

## What Deepgram does

Deepgram describes itself as an enterprise voice AI platform offering speech-to-text, text-to-speech and voice agent APIs. Its Nova model family handles real-time and batch transcription, its Aura model family produces speech, and its Voice Agent API combines listening, a language model and speaking into one real-time interface. You can find out more on the [Deepgram website](https://deepgram.com/).

## What you can get done

### [Speech & Voice](https://apis.io/capabilities/speech-voice/)

This is the heart of it. You hand Deepgram a recording and get back a transcript, with options like telling speakers apart (called diarization) and redacting sensitive words. Or you hand it text and get back spoken audio.

- `POST /v1/listen` transcribes a pre-recorded audio or video file, with speaker detection and analysis.
- `POST /v1/speak` turns a script into natural-sounding audio, with a choice of voice model and sample rate.
- `POST /v2/speak` pre-renders a longer narration as a single audio file in batch.

### [Language & Document Understanding](https://apis.io/capabilities/language-document-understanding/)

Once you have a transcript, you usually want to know what was said, not just the words. This capability reads text and pulls out sentiment, topics and intents, so you can see which calls went badly or what customers keep asking about.

- `POST /v1/read` analyzes text for sentiment, topics and intents.

### [API Consumption Governance](https://apis.io/capabilities/api-consumption-governance/)

If transcription becomes part of how your business runs, someone will want to know how much it is being used and what went wrong when something fails. Deepgram keeps a log of every request a project makes.

- `GET /v1/projects/{project_id}/requests` lists the requests your project made, filterable by endpoint or status.
- `GET /v1/projects/{project_id}/requests/{request_id}` shows what happened in one request.

### [Developer Identity & Credential Management](https://apis.io/capabilities/developer-identity-credential-management/)

Keys are how software proves it is allowed to use your Deepgram account. Being able to create and revoke them through the API means you can hand out access per project and shut it off cleanly.

- `GET /v1/projects/{project_id}/keys` lists the API keys for a project.
- `POST /v1/projects/{project_id}/keys` creates a new key.
- `DELETE /v1/projects/{project_id}/keys/{key_id}` revokes a key you no longer use.

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

For teams, you can control what each member of a project is allowed to do.

- `GET /v1/projects/{project_id}/members/{member_id}/scopes` shows a member's permissions.
- `PUT /v1/projects/{project_id}/members/{member_id}/scopes` changes them.

## Workflows that put it together

A workflow is a recipe: several API calls made in a set order to finish a bigger job. These are written in a format called Arazzo, so software can follow them step by step.

- [Diarized Transcript Intelligence](https://apis.io/arazzos/deepgram/deepgram-diarized-transcript-intelligence-workflow/) transcribes a multi-speaker recording, then analyzes what was said.
- [Transcribe, Analyze, and Synthesize](https://apis.io/arazzos/deepgram/deepgram-transcribe-analyze-synthesize-workflow/) turns audio into text, analyzes it, then speaks a response back.
- [Balance-Gated Transcription](https://apis.io/arazzos/deepgram/deepgram-balance-gated-transcription-workflow/) checks your billing balance and only transcribes when credit remains.
- [Select a Model and Transcribe](https://apis.io/arazzos/deepgram/deepgram-select-model-and-transcribe-workflow/) browses the available models and transcribes with the one you choose.
- [Rotate a Project API Key](https://apis.io/arazzos/deepgram/deepgram-rotate-project-key-workflow/) mints a replacement key, verifies it, then deletes the old one.
- [Audit Project Usage and Billing](https://apis.io/arazzos/deepgram/deepgram-audit-project-usage-workflow/) pulls usage, requests and balances into one snapshot.

## Ask for it in plain language

We publish a conversational overlay for Deepgram that maps everyday questions to the operations that answer them, so an AI assistant knows which call to make. These are the kinds of questions it covers:

- "How do I transcribe a long audio file with speaker diarization?"
- "Can I redact sensitive words from a transcript?"
- "How do I turn a script into spoken audio with Deepgram?"
- "Can I get sentiment and topic detection on a transcript?"
- "Which requests did my project make to Deepgram?"

You can see one of them in the [Deepgram Audio API phrasing overlay](https://apis.io/overlays/deepgram/deepgram-audio-api-phrasing-overlay/).

## Getting started

Deepgram is a paid, hosted service: you call their endpoint and they do the work. Their [pricing](https://apis.io/providers/deepgram/#pricing) lists a Pay As You Go plan described as "$200 Credit then pay-as-you-go". Start with the [speech-to-text getting started guide](https://developers.deepgram.com/docs/stt/getting-started) or the [text-to-speech reference](https://developers.deepgram.com/reference/text-to-speech-api/speak). On APIs.io you can browse the [Deepgram profile](https://apis.io/providers/deepgram/), the [Voice Agent API](https://apis.io/apis/deepgram/voice-agent-api/), the [Audio API](https://apis.io/apis/deepgram/deepgram-audio-api/) and the [Usage API](https://apis.io/apis/deepgram/deepgram-usage-api/).

If you have a folder of recordings nobody has listened to, send one through the transcription endpoint and see what is in it.
