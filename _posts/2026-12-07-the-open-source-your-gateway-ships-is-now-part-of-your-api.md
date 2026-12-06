---
published: true
layout: post
title: 'The Open Source Your Gateway Ships Is Now Part Of Your API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-open-source-your-gateway-ships-is-now-part-of-your-api.png
date: 2026-12-07 16:00:00 +0000
author: Kin Lane
tags:
  - Open Source
  - API Gateways
  - Agents
  - Kong
  - Tyk
  - Gravitee
  - Traefik
  - KrakenD
---
I came back from APIDays with a question I could not shake. When a developer, or more likely now an agent working for a developer, lands on an API provider, how does it know what that provider has published on GitHub? Not the marketing page about being open source, but the actual repositories, what each one does, and the exact string you type to install it. So I went and looked, starting with the API gateways, because they are the providers where open source has always been part of the pitch.

I assessed every active repository in the GitHub organizations of 14 gateway providers. For each repo I recorded what it is, who it is for, how modular it is on a scale of 1 to 5, whether it is useful without running the provider's own products, whether it needs a commercial license, and how ready it is for an agent to pick up and use. Then I checked every install string against the registry it claims to live in: Docker Hub, npm, PyPI, Maven Central, Helm, Go, the Terraform Registry, GitHub releases and the rest. This is what came back.

| Provider | Active repos | Current, for users | Usable on their own | Modularity | Agent-ready |
|---|---|---|---|---|---|
| WSO2 / Choreo Labs | 364 | 131 | 66 | 3.2 | 27 |
| Kong | 279 | 109 | 81 | 3.8 | 47 |
| Gravitee | 179 | 115 | 11 | 3.6 | 92 |
| Tyk | 97 | 48 | 12 | 3.6 | 27 |
| AWS API Gateway | 61 | 35 | 1 | 3.6 | 1 |
| KrakenD | 59 | 14 | 7 | 3.5 | 8 |
| Traefik | 47 | 29 | 12 | 4.0 | 22 |
| Azure API Management | 26 | 25 | 1 | 3.2 | 3 |
| Apigee | 22 | 19 | 4 | 3.6 | 11 |
| Zuplo | 16 | 13 | 7 | 4.1 | 5 |
| F5 / NGINX | 9 | 8 | 3 | 3.0 | 3 |
| Cloudflare | 3 | 3 | 1 | 3.7 | 3 |
| Google Cloud API Gateway | 2 | 2 | 0 | 3.0 | 1 |

Active repos are the unarchived, non-fork repositories in the organization. Current, for users, are the ones a customer would put to work that are not stale. Agent-ready means a repo has a clear install string plus documented configuration, or better. Modularity of 1 means you adopt a whole platform; 5 means a single-purpose unit you can use anywhere. For the hyperscalers I scoped the assessment to the gateway product, not the whole cloud. I also ran Jitterbit, which ranks in our API Gateway tag, but it is an integration platform with a bundled API manager, and it does not belong in this comparison.

## The Market Splits In Two

The first thing the numbers say is that there are two kinds of gateway. The ones you can run yourself, Kong, WSO2, Gravitee, Tyk, Traefik, KrakenD, have real open source portfolios. The managed cloud gateways have almost nothing. Google Cloud API Gateway has two repos. AWS has 61, nearly all samples, with exactly one thing you can install and use without AWS. Azure API Management has 26, and 24 of them need a paid instance to do anything. For the hyperscalers, the open source is a map of samples and tooling, not a portfolio, and that is fine, as long as the provider page says so honestly.

## Size Is Not The Same As Usefulness

WSO2 has the biggest organization, 364 active repositories, but only 131 of them are current repos a customer would use. Kong has the most repos you can use without running Kong, 81, thanks to a long tail of libraries going back to the Mashape days, but nearly half of its consumer-facing repos are stale. Apigee's organization is 86% archived. Zuplo's is 58% archived. An organization full of abandoned repositories is not neutral. A human learns to skim past it. An agent does not. It will happily recommend the stale thing.

Traefik has the most modular portfolio of the cohort, 4.0 on average across 30 consumer repos. Its Go interpreter, its configuration parser and its little whoami test servers are useful with no Traefik in sight. KrakenD is the tidiest, with 2 of 63 repos archived and nearly everything a current, granular component of the Lura engine.

## Agent Readiness Is Where Things Are Moving

Gravitee is the most agent-ready gateway of the 14 by a wide margin, with 92 consumer repos that have a clear install string and documented configuration. It ships an MCP server on npm, a Kubernetes operator, two Terraform providers, a command line tool you install with Homebrew, and dozens of policy and resource plugins published to Maven Central. Kong and Tyk each have seven repositories at the top of the agent-readiness scale. KrakenD ships an MCP server and a Claude Code plugin. Zuplo's tools repository, with agent skills and two MCP servers, is the single most agent-ready repo I found across all of them.

Kong also showed me something I did not expect. Its organization holds Volcano, a hosting product with functions, Postgres and auth, a public OpenAPI with around 400 operations, a hosted MCP server with 34 tools, SDKs, a CLI and 18 agent skills. We did not have it in the catalog. Now we do, and it lands on APIs.io with this weekend's build. The open source pass saw it before the catalog did. Same with WSO2, which is now Choreo Labs. The repositories told me before the website did.

## The Install String Is The Interface

The finding I keep coming back to is how often the install string is wrong. A README names an npm package that was never published. A Go install path still points at `/v2` when the module moved to `/v3`. A Helm chart has "TODO" in its installation section and deploys a version two majors behind. Maven Central and GitHub releases disagree about what the latest version is, in both directions. A Python package name in one README now belongs to an entirely different company. Several providers publish Docker images and npm packages that have no public source repository at all, including MCP servers.

A human reads past a broken install line, opens an issue, asks in Slack, finds the right one. An agent takes the string literally. It installs the wrong package, the stale module, or the one someone else now owns. In an agentic age the install string is the interface, and it needs the same care as an OpenAPI. This is the part of open source that used to be documentation hygiene and is now supply chain.

## Why This Matters

Open source has always been how API providers earned trust with developers. You can read the code, run it yourself, see how the thing works under the hood. What changes now is who is reading. Agents are increasingly the ones deciding which SDK to install, which plugin to pull into a gateway, which MCP server to wire up. They do that from what is machine-readable and verifiable, and they cannot tell the difference between your current portfolio and the eight-year-old experiment sitting beside it unless you tell them.

So the open source a provider ships, and how clearly it is described, is now part of the API surface. Which repos are current. What each one does in a sentence. The one install string that works, checked against the registry. Whether it needs a commercial license. Whether it stands on its own or needs the whole platform. None of that is hard to publish. Most providers just have not thought of it as their job.

With this coming weekend's build, every provider page on [APIs.io](https://apis.io) that we have assessed carries an Open Source section with exactly that, in a form agents can read. The 14 gateway providers are first. If you are an API provider and want the full assessment of your own GitHub organization, with the registry audit, the current versus heritage breakdown, and the findings we only share privately, get in touch at [info@apievangelist.com](mailto:info@apievangelist.com). I am curious what the other gateway providers make of their own numbers.
