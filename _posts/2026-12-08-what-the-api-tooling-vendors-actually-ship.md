---
published: true
layout: post
title: 'What The API Tooling Vendors Actually Ship'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/what-the-api-tooling-vendors-actually-ship.png
date: 2026-12-08 16:00:00 +0000
author: Kin Lane
tags:
  - Open Source
  - API Lifecycle
  - Agents
  - Supply Chain
  - MCP
---
Last week I looked at the open source that 14 API gateway providers publish on GitHub. This week I went wider, across the whole of API operations: the companies whose tools we use to document, call, test, mock, generate SDKs for, design, govern, secure and monitor our APIs. These are the tools API providers put into their own pipelines, and increasingly the tools agents reach for when they are asked to do API work. So I wanted to know what they actually ship, and whether an agent could find it and install it.

I assessed every active repository in the GitHub organizations of 27 vendors across eight areas. That was 1,033 active repositories, 848 of them meant for customers to use. For each one I recorded what it does, how modular it is, whether it needs a commercial license, whether it is still maintained, and how ready it is for an agent to pick up. Then I checked every install string against the registry it claims to live in.

| Area | Vendors | Repos for users | Still current | Usable on their own | Need a paid license | Agent-ready |
|---|---|---|---|---|---|---|
| Docs | Redocly, ReadMe, Mintlify, Scalar | 106 | 88% | 47 | 9% | 52% |
| Clients | Postman, Bruno, Hoppscotch, HTTPie | 131 | 73% | 87 | 1% | 31% |
| Testing | SmartBear, Schemathesis, Pact, Speedscale | 128 | 80% | 68 | 37% | 41% |
| Mocking | WireMock, Mockoon, Microcks | 83 | 75% | 25 | 2% | 51% |
| SDK generation | Speakeasy, Fern, OpenAPI Generator | 134 | 75% | 69 | 5% | 30% |
| Design and governance | Apicurio, Apidog, Bump.sh, 42Crunch | 28 | 75% | 13 | 14% | 46% |
| Security | Wallarm, Traceable | 64 | 38% | 23 | 62% | 22% |
| Monitoring | Moesif, Treblle, Checkly | 174 | 63% | 4 | 35% | 42% |

Agent-ready means a clear install string plus documented configuration, or better. I started with others in a couple of areas. Stoplight and Optic have been acquired and are no longer going concerns. Every repository in Stainless's two public GitHub organizations is archived, so there was nothing current to assess.

## Docs Is Where The Agents Already Are

The documentation vendors are the furthest along. 88% of their repos are current and over half are agent-ready. Redocly ships an MCP server that is listed in the official MCP Registry. Mintlify ships plugins for Claude, Cursor, Codex and Kiro. Scalar has ten repos at the top of the agent-readiness scale. That makes sense when you think about it. The docs vendors were the first to feel agents arriving, because agents read documentation before they do anything else.

## Security And Monitoring Lean Closed

At the other end, the two security vendors have only 38% of their repos current and 62% need a paid license to do anything. The monitoring vendors publish SDKs in a remarkable number of ecosystems (Moesif alone covers eleven package registries), but out of 174 repos for users, four are useful without a monitoring account. That is the business model, and it is fine. But it means the open source is a set of on-ramps to a paid service, and agents should be told that clearly.

## Clients, Testing And SDK Generation Are The Most Open

Postman has 58 repos you can use without Postman. Bruno has the widest install surface in the cohort, from npm and Docker to Homebrew, Chocolatey, Snap, Flathub, winget and the VS Code Marketplace. Pact publishes to more package registries than any other vendor I have looked at, with not one install string that failed to verify. OpenAPI Generator's documented installs all verify. These are the organizations where open source is the product, not the funnel.

## Shipped Is Not The Same As Registered

MCP servers are showing up everywhere. Sixteen of the 27 vendors have at least one MCP repo or hosted server. But shipping one and registering it are different things. Several vendors publish an MCP server to npm, or host one, that is not in the MCP Registry. One has a different version number in its repo, the registry and npm. And in at least two cases the registry already holds an entry under the vendor's name that the vendor did not publish. When an agent goes looking for a vendor's MCP server, what it finds is not always what the vendor shipped.

## The Install String Is Still The Interface

Across the cohort I verified 627 install strings against their registries, and 45 did not resolve. Some are the drift you would expect: release pages a major version behind npm, Homebrew casks pointing at old releases, a README pinning a version that has moved on. One vendor's Android SDK lived only on JCenter, which no longer exists. The ones that worry me most are the package names a vendor's own README tells you to install that nobody has ever registered. An agent will take that string literally. So will whoever registers the name first. I am reaching out to those vendors directly rather than listing them here.

## What This Adds Up To

The tools we use to operate APIs are mostly open, mostly current, and increasingly agent-ready, with real differences by area. Docs is leading. Security and monitoring are on-ramps to paid services. Clients, testing and SDK generation are where the open source is the product. Across all of them, what an agent needs is the same: which repos are current, what each one does in a sentence, the one install string that works, and whether it needs a license. Every one of these 27 vendors will have an Open Source section on its [APIs.io](https://apis.io) provider page with exactly that.

If you are one of these vendors, or any API provider, and want the full assessment of your own GitHub organization, including the findings I only share privately, get in touch at [info@apievangelist.com](mailto:info@apievangelist.com).
