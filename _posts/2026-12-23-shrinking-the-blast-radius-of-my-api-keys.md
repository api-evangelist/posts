---
published: true
layout: post
title: 'Shrinking the Blast Radius of My API Keys'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/shrinking-the-blast-radius-of-my-api-keys.png
date: 2026-12-23 16:00:00 +0000
author: Kin Lane
tags:
  - API Keys
  - OAuth
  - Security
  - Scopes
  - Automation
---
After my Google Cloud project was frozen for suspected hacking, and then unfrozen with every key and token deleted, I had to rebuild. I wrote up the [whole story and my call to action for API providers](https://apievangelist.com/2026/12/18/my-google-project-got-frozen-a-call-to-action-for-api-providers/). Here I want to share how I rebuilt, because I did it differently this time, and also where that approach runs out.

## One project was the problem

Before the freeze I had one Google project with multiple API keys and OAuth clients doing a myriad of things. YouTube, Webmaster Tools, Analytics, Gmail, Gemini, all of it. If I could expand an existing token, key, or client to do what I needed, I did that, because the console is so hard to use. Which meant when one thing went bad, everything went down with it.

## Isolated projects, one job each

So I split it apart. Here is what I ended up with:

- **Google login**, one project for APIs.io and one for API Evangelist. Only the base account and email OAuth scopes. No services.
- **YouTube**, one project for APIs.io and one for API Evangelist, with the full YouTube API for posting videos and pulling analytics and reports.
- **API Evangelist SEO**, one project for Ads keywords, Analytics, and Search Console across all my domains.
- **API Evangelist Gmail and Calendar**, in its own project.
- **Gemini**, the key kept completely separate.

Login per domain. YouTube per property. One project for SEO. Mail and calendar on their own. Image generation on its own. If one of these gets flagged, it's that one job that stops, not my whole operation.

## Rebuilding with a password manager and Claude

What made this fast was that I had my keys in 1Password. I had Claude help me parse which tokens, client IDs, secrets, and scopes were doing what, and map them to the new projects. That inventory is the step people skip, and it's the one that matters. You can't shrink a blast radius you can't see.

The whole rebuild took about three or four hours. Not bad for something that touches login on two sites, two YouTube channels, my SEO data, my email, and my daily blog images.

## The limit of doing it by hand

The blast radius is smaller. But if for some reason they all get out, I still have to set them all up again by hand. Every project, every client, every scope, every secret, clicked through a console that loses its navigation and takes minutes to show a new project. I can't automate it.

Isolation is a good practice, but it is not a substitute for what the provider should give me. What I actually want is to:

- Export this whole setup as a machine-readable artifact, so I can recreate it.
- Create projects, clients, and keys, and set scopes, through an API.
- Rotate keys every week automatically, and expire them in 30, 60, or 90 days.
- See usage and when each key was last used.
- Get logs and webhooks when something looks strange.

With that, my four projects would be a file in a repo, and a rebuild would be a script, not an afternoon.

## And this is just one provider

I depend on 50-60 providers, and each one does this differently. Is it a project? Is it an app? Can I set up OAuth clients, or just keys? Across all of them I end up with hundreds of tokens in 1Password and `.env` files, managed by hand. Isolating by job helps me sleep a little better, but it multiplies the number of things I have to manage manually.

So do it. Split your keys by job, inventory your scopes, keep them in a real secrets manager. But know that you're compensating for something providers should fix, and keep asking them to fix it.
