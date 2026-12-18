---
published: true
layout: post
title: "The Workflow Is the Credential Now"
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-workflow-is-the-credential-now.png
date: 2026-12-27 16:00:00 +0000
author: Kin Lane
tags:
  - Authentication
  - API Keys
  - Security
  - GitHub
  - CI/CD
  - Agents
---

GitHub published a changelog entry on December 18th saying [GitHub Apps now trust Actions workflows as credentials](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/). It is in public preview, and the short version is "a trusted workflow can use its OpenID Connect (OIDC) token as a federated credential to authenticate as an app." Instead of storing a GitHub App's private key as an Actions secret and remembering to rotate it, you write a policy on the app that says which workflow it trusts, and the workflow trades its OIDC token for a short-lived installation token at runtime.

This is one of those small changelog entries that I think says a lot about where API access is heading. I've been writing about [key and token rotation needing an API](https://apievangelist.com/2026/11/28/key-and-token-rotation-needs-an-api-in-an-agentic-age/), and about how the number of credentials we are all juggling keeps going up as automation and agents multiply. The best rotation story is the one where there is no long-lived secret to rotate in the first place. GitHub is moving one of the most common secrets in software delivery, the app private key sitting in a CI secret store, toward exactly that.

## Trust the thing, not the string

What I like here is the shape of the policy. You don't hand out a string and hope it stays where you put it. You describe the thing you trust: a repository, a workflow file, a branch, and the event types that can trigger it. GitHub is explicit that "each policy trusts just one workflow file in one repository, running on one branch." The token that comes back is short-lived and limited to the permissions and repositories the app installation already has.

That is a different model of identity than the API key most of the API economy still runs on. An API key says "whoever holds this is me." A federated credential says "this specific, verifiable process is allowed to act as me, right now, for a little while." The first one leaks into logs, chat messages, and laptops. The second one is bound to something the issuer can check every time.

This is the same pattern cloud providers have been pushing for CI deployments for a few years now, workload identity federation between a CI's OIDC issuer and a cloud account. What is notable is seeing it applied to API access inside the platform itself. GitHub Actions is the first supported issuer, and GitHub says more flexible policies and trusted issuers are planned.

## Why this matters for API providers

Most API providers I look at through [APIs.io](https://apis.io) still lead with a dashboard where you click to generate a key, copy it, and paste it somewhere. That onboarding flow assumes a human, a browser, and a secret that lives a long time. It is the opposite of what automated pipelines and agents need. I wrote about this from the onboarding side as part of the [Programmable Access](https://programmable-access.apievangelist.com/) work, where the front door is still a dashboard click for most providers.

Workload federation is a better answer to a question I keep coming back to, which is [who the agent was acting for](https://apievangelist.com/2026/12/19/who-was-the-agent-acting-for/). A workflow run has an identity you can verify: which repository, which file, which branch, which event. That is a lot more context than a bearer string. If an API provider can accept a signed assertion from a trusted issuer and exchange it for a narrow, short-lived token, they get to make the access decision on facts instead of possession.

There are standards for this already. OAuth token exchange, OIDC, and the protected resource and authorization server metadata documents that let a client figure out where to go are all on the [standards site](https://standards.apievangelist.com/). What has been missing is providers actually offering the exchange as a first-class way in, alongside or instead of the static key.

## The limits are worth reading

This is a preview, and GitHub is upfront about its scope. It supports only private GitHub Apps installable on their owning organization, and only workflows in that same organization. You can define up to 10 policies per app. You use `actions/create-github-app-token` v3.5.0 or later, pass the client ID, leave out the private key, and grant the job `id-token: write`. Once every workflow that used the key is migrated, you delete the private key secret.

That last step is the one I'd underline. A migration to federated credentials only shrinks your exposure when the old secret is gone. Otherwise you have added a new door without closing the old one.

## What I'd like to see next

I'd like to see this pattern spread well beyond GitHub. Every API provider that has customers calling it from CI, from cloud functions, or from agents running on someone's infrastructure should be asking whether they can trust an identity issuer instead of issuing yet another long-lived key. I'd also like to see the trust policies themselves be machine-readable and reviewable, so a security team can see which workflows are allowed to act as which apps without clicking through settings pages.

The credential is becoming a description of who is acting and where, verified at the moment of the call, rather than a secret someone has to protect forever. That is the direction I want API access to move in, and it is good to see one of the most widely used platforms in software delivery take a concrete step there.
