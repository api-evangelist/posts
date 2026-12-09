---
published: true
layout: post
title: 'Who Was the Agent Acting For?'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/who-was-the-agent-acting-for.png
date: '2026-12-19 21:00:00 +0000'
author: Kin Lane
tags:
  - Agent Readiness
  - OAuth
  - Identity
  - Fix Kits
---
An agent books a meeting, files an expense, sends an invoice. Something goes wrong, and someone opens your audit log to find out what happened. The log says the call came from an integration. It doesn't say which person the integration was working for.

That gap matters more every month. Agents mostly work for people. When they call your API with a credential that belongs only to the integration, the person disappears from the record. Your log can say "the agent did this". It can't say "the agent did this on behalf of Jane".

## Two kinds of credential

An agent calling you can hold one of two things. A credential that belongs to the integration itself, or a token that carries the user it is acting for. Only the second lets you scope what the agent may do to what that user may do, and only the second lets your audit trail name a person. The IETF draft on AI agent authentication makes exactly this split.

The Delegated User Identity check on APIs.io asks a simple question: can a caller get a token scoped to the human it is acting for? Full credit goes to a provider that serves an OAuth or OpenID Connect discovery document listing the authorization code grant. Declaring that flow in your OpenAPI, without a served document behind it, earns half.

## Where the market is

This is one of the better-adopted checks in the rubric, because so many providers already run OAuth. Of the 43,745 providers it applies to, 6,577 get full credit and 540 more get partial credit. That still leaves 37,168 who don't get full credit. Many of them run OAuth today and simply haven't published the document that says so.

## What good looks like

[HubSpot](https://apis.io/providers/hubspot/), [Canva](https://apis.io/providers/canva/), [Zoho CRM](https://apis.io/providers/zoho-crm/) and [Cloudinary](https://apis.io/providers/cloudinary/) all earn full credit on APIs.io. Each serves a discovery document an agent can fetch, with the authorization code grant listed. An agent can find where to send a user, get a token that carries them, and act in their name.

## What the kit gives you

The [Delegated User Identity fix kit](https://kits.apievangelist.com/kits/delegated-identity/) covers this one check. It explains the grading in plain language, including the details that trip people up, like which discovery document counts when you serve several. It shows you how to find out what you already serve, gives you starter files, and includes a check script that reads your document the way the scorer does. It also explains how this check overlaps with the Machine-Readable Auth, Protected Resource Metadata and Registration Without a Human kits, so you can do them together.

If you already run OAuth, it's about a day. Buying the kit doesn't move your score. Serving the document does, when the public pipeline reads it.

Let your audit log name the person. [Here's the kit](https://kits.apievangelist.com/kits/delegated-identity/).
