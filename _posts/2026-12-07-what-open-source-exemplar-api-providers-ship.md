---
published: true
layout: post
title: 'What Open Source Exemplar API Providers Ship'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/api-evangelist-open-source-walkthrough-2026-12-07.png
date: 2026-12-07
author: Kin Lane
tags:
  - Open Source
  - SDKs
  - MCP
  - Agent Skills
  - Kin Score
  - Walkthroughs
---
I've been digging deeper into the open source part of the [Kin Score](https://apis.io/rating/) to try to understand the open source being offered by different API providers. I ran a scan against the [exemplar providers](https://apis.io/providers/) and was able to map 447 of them to their GitHub organizations, which came up with 27,050 repos. I wanted to see what they were offering and what they were doing, and I recorded a quick walkthrough of what I found.

<iframe width="100%" height="400" src="https://www.youtube.com/embed/SYXCU9m0HAM" title="Open Source Tooling From Exemplar API Providers Walkthrough" frameborder="0" allowfullscreen></iframe>

Number one, obviously, these are API providers, so SDKs are by far the top thing they're doing in their repos, with 1,746 SDK repos. After that come plugins and integrations (908), samples and demos (598), and MCP servers (392), which beat out CLIs (174). That is interesting. Then come specs and schemas, agent skills, GitHub Actions, IDE extensions and Terraform providers. I would say I'm mostly interested in the MCP, CLI and agent skill aspect, but this shows SDKs are still top dog when it comes to API integration. Some of the others, like GitHub Actions, IDE extensions and Terraform, are pretty interesting too.

I'm running it against the rest of the providers right now. I've got a little tool for filtering by language, type and license, and sorting by stars, so I can make more sense of it. I'm going to work my way through the exemplar and the strong providers, maybe get into the developing ones, and see where it goes. It paints an interesting picture of what API providers do, or should be or could be doing, and provides an interesting blueprint.
