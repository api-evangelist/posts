---
published: true
layout: post
title: 'What The Best API Providers Put On GitHub'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-the-best-api-providers-put-on-github.png
date: 2026-12-12 16:00:00 +0000
author: Kin Lane
tags:
  - Open Source
  - SDKs
  - Agents
  - MCP
  - Supply Chain
---
Over the last two weeks I looked at the open source published by API gateways and then by the vendors who make the tools we use to operate APIs. This week I turned it around and looked at the API providers themselves. Specifically, the providers in the top band of the Kin Score on [APIs.io](https://apis.io), the exemplars, the ones doing the best job of publishing what a developer or an agent needs to put their APIs to work. I wanted to know what they put on GitHub alongside their APIs, and what the rest of us can learn from it.

I did it in two passes. First I mapped 447 exemplar providers to their GitHub organizations and pulled the metadata for every repository: 72,717 of them across 404 organizations. A third are archived. Taking out archives and forks and anything not pushed in the last year leaves 27,050 current repositories. Then I took 29 providers across payments, communications, commerce, developer platforms, identity, AI, healthcare, data and the big SaaS platforms, and assessed every one of their 1,425 current repositories by hand against the same rubric I used for the gateways and tooling vendors.

One thing jumps out before anything else. 43 organizations with more than 300 repositories each hold 72% of the current repos. These are the hyperscalers and the big platform companies, and they would drown out everyone else, so I report them separately. Everything below is about the other 361 organizations unless I say so.

## What They Ship

| What they ship | Share of exemplar organizations |
|---|---|
| SDKs and client libraries | 67% |
| Plugins and integrations | 52% |
| Samples and demos | 38% |
| MCP servers | 34% |
| Command line tools | 30% |
| Agent skills and editor plugins | 27% |
| GitHub Actions | 19% |
| Terraform providers | 12% |

These roles come from repository names, topics and descriptions, so treat them as close rather than exact. The order is what matters. SDKs are still the thing almost everyone ships. Plugins and integrations into the platforms their customers already use come second. And then there is what has changed in the last year. A third of the exemplars now publish an MCP server repository, and more than a quarter ship agent skills packs or plugins for Claude, Cursor, Codex and Kiro. Two years ago the second of those rows did not exist.

## The SDK Is Increasingly Generated

In the deep sample, 9% of all current repositories are SDKs produced by a generator: Stainless, Speakeasy, Fern or the provider's own pipeline. DocuSign has 26 of them. HubSpot, Clerk, Moov, Xero and Telnyx have moved their client libraries to generated code. This is good news for consistency across languages, but it changes what an SDK repo is. It is the output of an OpenAPI pipeline, not a hand-built product, and the version that matters is the one in the package registry, not the GitHub release. Those two disagreed more often than I expected, in both directions.

## Hosted MCP Is Winning, Quietly

The providers furthest along with agents are not shipping MCP servers so much as hosting them. Clerk, DocuSign, LaunchDarkly, Square and Xero all point their plugins and skills at an MCP server running on their own domain. That is the right call for most providers. But the hosted server is often only findable through the provider's own docs or plugin. Only a handful of the 29 list their server in the official MCP Registry. In the meantime the registry holds entries published by other people under the names of ElevenLabs, Xero, Snyk, Browser Use, Vonage and X. When an agent searches the registry for one of those names, it may find someone else's server first.

## Agent Ready Is Still Rare

Across the 1,425 repos, 98 reach the top of my agent-readiness scale: a clear install string, documented configuration, and a machine interface like an MCP server, a CLI with JSON output, or an agent skill. Anthropic has 13 of them, Browser Use 7, LaunchDarkly and Snyk 6 each. ElevenLabs is the most consistent: 20 of its 25 current repos have at least an install string and documented configuration. Most organizations are somewhere in between. They have the install strings, they have the docs, they just have not given an agent anything to call.

## A Third Have No Usable License

476 of the 1,425 repos, a third, have no license GitHub can read, or one it cannot classify. That includes SDKs, CLIs and MCP servers that people install every day. A developer will usually shrug and use it anyway. An agent, or the governance process behind it, should not. If you want your tooling used, tell people they are allowed to use it.

## The Install String Is Still The Interface

I checked every install string in the sample against the registry it claims to live in: npm, PyPI, Maven Central, NuGet, RubyGems, Packagist, crates.io, pub.dev, Docker Hub, the Terraform Registry, Homebrew and the marketplaces. Almost all of them resolve. A few package names that a provider's own README tells you to install have never been registered. As with the tooling vendors, I am reaching out to those providers privately rather than listing them here.

## What We Can Learn From The Exemplars

If I had to boil it down to what an API provider should put on GitHub in 2027, the exemplars are already doing most of it:

- **An SDK per major language, generated from your OpenAPI, and published to each language's registry** with the same version everywhere.
- **Plugins for the platforms your customers live in**, from Zapier and n8n to Salesforce, Shopify and the IDEs.
- **One MCP server, hosted, and registered under your own name** in the MCP Registry, before someone else registers it for you.
- **An agent skills pack** that teaches coding agents how to use your API and points them at that server.
- **A CLI that speaks JSON**, because that is often the easiest thing for an agent to call.
- **A license on everything you want people to install**, and archives for everything you do not.

The full list of what the 447 exemplar providers publish, 14,000 tooling repositories sorted by role, language and licence, is something I am turning into a first-class Tools section on [APIs.io](https://apis.io), next to the APIs themselves. The 29 providers I assessed in depth already have an Open Source section on their provider pages. I am running the same inventory across the next band down, the strong providers, now.

If you are an API provider and want the full assessment of your own GitHub organization, including the findings I only share privately, get in touch at [info@apievangelist.com](mailto:info@apievangelist.com).
