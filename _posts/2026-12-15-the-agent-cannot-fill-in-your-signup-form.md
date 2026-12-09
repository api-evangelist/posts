---
published: true
layout: post
title: 'The Agent Cannot Fill In Your Signup Form'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-agent-cannot-fill-in-your-signup-form.png
date: '2026-12-15 13:00:00 +0000'
author: Kin Lane
tags:
  - Fix Kits
  - Agent Readiness
  - OAuth
  - MCP
---
Think about how a client gets a `client_id` for almost any OAuth API today.

A person creates an account. They log in to a developer console. They click "new app", fill in a name and a redirect URL, and copy two strings into a config file. It takes ten minutes, and it works fine for a developer.

Now think about an agent that meets your API for the first time, in the middle of a task. It can't do any of that. It sits and waits for a human. If there isn't one around, the task stops.

## Let the client register itself

RFC 7591, OAuth 2.0 Dynamic Client Registration, lets a client register itself. It posts its metadata to a registration endpoint and gets a `client_id` back. The MCP authorization spec relies on this so an MCP client can connect to a server it has never seen without a person setting it up. There is now a second way too: Client ID Metadata Documents, where the client's ID is a URL and the server fetches the metadata from there.

The Registration Without a Human check on [APIs.io](https://apis.io) gives full credit when your served OAuth or OpenID discovery document advertises a `registration_endpoint`, or says `client_id_metadata_document_supported: true`. Since rubric 0.32.0, an API that lets a caller get a key without already holding one earns half. The rule is public in the [rubric](https://apis.io/rating/dimensions/dynamic-client-registration/).

## Where the market is

Of the 43,745 providers the check applies to, 38,282 don't get credit (scored 2026-11-21, rubric 0.28.1). 5,463 do.

## What good looks like

[Stripe](https://apis.io/providers/stripe/), [Cloudflare](https://apis.io/providers/cloudflare/), [Postman](https://apis.io/providers/postman/), [Visa](https://apis.io/providers/visa/), [Brevo](https://apis.io/providers/brevo/), [HERE](https://apis.io/providers/here/) and [SAP](https://apis.io/providers/sap/) all show this check as met on their APIs.io agent readiness pages, scored 2026-12-05.

None of them threw away the developer console to do it. The human path is still there. They added a machine path next to it.

## Safely

The obvious worry is that open registration invites abuse. It is a fair worry, and it is why the kit spends real time on what to allow, what to limit, and how to tell one registered client from another. Advertising an endpoint that doesn't work is worse than not advertising one, because an agent will call it.

The [Registration Without a Human fix kit](https://kits.apievangelist.com/kits/registration-without-a-human/) gives you the exact scoring rule, a way to see which discovery document the scorer reads for your API, a step-by-step path for both RFC 7591 and client ID metadata documents, guidance on rate limits and policy for self-registered clients, a check script that probes your domain the way the scorer does, and notes for the common identity providers. It is usually a day with an identity provider that supports it, and longer if you are building it.

A kit doesn't move your score. Publishing the change does, once the public pipeline reads it.

Let the agent get its own client. [Get the kit here](https://kits.apievangelist.com/kits/registration-without-a-human/).
