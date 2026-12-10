---
published: true
layout: post
title: 'Managing API Keys Is A Full-Time Job'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/managing-api-keys-is-a-full-time-job.png
date: 2026-12-16 16:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - API Keys
  - Security
  - Onboarding
  - Agents
---
I use somewhere between 20 and 30 APIs in a programmatic, automated way to run API Evangelist and [APIs.io](https://apis.io). Crawling, enrichment, search, email, payments, image generation, hosting. Every one of them has a key, and managing those keys has quietly become a full-time job. Not building against the APIs. Not even paying for them. Just keeping the credentials alive, current, scoped and out of the wrong places.

## Where automation actually stops

Everyone wants their agents to onboard with every API. I get asked about it all the time: can't you just sign the agent up? Usually the answer is no, because every provider onboards differently. In the APIs.io catalog, 5,856 providers have self-serve onboarding, meaning a person can sign up and get a key without talking to sales. Only 49 publish a machine-readable onboarding descriptor that an agent could follow. The rest is a signup form, an email confirmation, a dashboard and a button that says "create key." [An agent can't fill in your signup form](https://apievangelist.com/2026/12/15/the-agent-cannot-fill-in-your-signup-form/), and that is where most of my automation work ends.

Then it gets worse, because getting the key is the easy part. Once you have it:

- **It doesn't rotate.** Most APIs have no programmatic way to issue a new key and retire the old one. Rotation means logging into a dashboard, clicking, copying, pasting into a secrets store, redeploying, and hoping nothing still has the old value. So nobody rotates.
- **It isn't scoped.** One key often does everything the account can do. The key I use to read data can also delete it.
- **It doesn't say who it is.** A key identifies an account, not the agent, workflow or person using it. [An API key in a config file is not an identity](https://apievangelist.com/2026/12/14/an-api-key-in-a-config-file-is-not-an-identity/).
- **It fails late.** I find out a key expired or was revoked when a workflow breaks, usually overnight, usually with a [401 that the code doesn't know what to do with](https://apievangelist.com/2026/12/14/what-an-agent-does-after-a-401/).
- **Every provider is different.** Header names, prefixes, expiry rules, how many keys you can have at once, whether you can have more than one at all.

Multiply that by 20 or 30 providers and it's a job. Multiply it by an enterprise portfolio and it's a crisis nobody has staffed.

## The enterprise version

When I was doing API governance in the enterprise, the third-party API portfolio was a big part of the job. I built a way to map it from the outside: public GitHub repositories, the company's own sites, and job postings, which name the SaaS platforms a team works with because they're hiring people who know them. It isn't perfect until the company validates it, but it gets close. The average enterprise is integrated with somewhere between two and four hundred SaaS providers, and almost none of them have any idea how many API keys they hold across that portfolio, who holds them, or when any of them was last changed.

That's a security problem, a cost problem and a staffing problem at once. And it gets bigger with agents. We went from five APIs to ten to twenty. Agents working across workflows will touch hundreds, and every one of them needs a credential that somebody has to manage.

## What I want to see

I don't want another middleware product that sits in the middle and manages everyone's keys for them until it gets acquired. I want providers to make the change themselves:

- **An API for keys.** Create, list, rotate and revoke keys programmatically, with the new key working before the old one is retired.
- **More than one active key** per account, so rotation doesn't mean downtime.
- **Scopes on keys,** even simple ones like read and write.
- **Expiry you can see,** in the response headers or a metadata endpoint, rather than discovering it from a failure.
- **A path off keys entirely.** Let a key bootstrap something better: a public key, OAuth client credentials, a workload identity.

None of this is hard for a provider to build. It's hard because no single customer can make every provider do it. That's a collective problem, and collective problems are what standards are for. I'll be digging through the APIs.io catalog for evidence of who already does this well and who doesn't, and I'll share what I find. If you're a provider with a key-management API, I want to hear about it, so I can point to you as the example.
