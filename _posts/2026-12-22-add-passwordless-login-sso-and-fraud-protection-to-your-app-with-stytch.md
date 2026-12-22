---
published: true
layout: post
title: 'Add Passwordless Login, SSO And Fraud Protection To Your App With Stytch'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/add-passwordless-login-sso-and-fraud-protection-to-your-app-with-stytch.png
date: 2026-12-22 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Stytch
  - Identity & Access Management
  - Tenant Identity Federation
  - Bot Protection & CAPTCHA
  - Authentication
  - Security
---

If you run an app or a software product, the job sounds simple: let the right people log in, keep the wrong ones out, and stop making customers remember yet another password. Once business customers show up, the list grows. They want to sign in with their company's own login, have new employees added automatically, and know that bots are not hammering the sign-up page. [Stytch](https://apis.io/providers/stytch/) does this work, and it does it through an API, a way for your own software, or an AI assistant acting for you, to send login links, check codes and manage users without anyone clicking through a dashboard.

## What Stytch does

Stytch is an authentication and identity infrastructure provider. Authentication is the step where a system confirms you are who you say you are. Stytch offers two families of APIs, one for consumer apps and one for business (B2B) products, covering passwordless login through magic links (a one-time link sent by email), one-time passcodes, social login, passkeys and authenticator apps. On the business side it handles enterprise single sign-on (SSO, where employees use their company login) and SCIM, a standard for automatically adding and removing users when a company's staff changes. It also covers sessions, machine-to-machine tokens and device fingerprinting for fraud defense. Its Connected Apps feature lets a product secured by Stytch act as an authorization server for third-party integrations, desktop apps, AI agents and MCP servers, a posture Stytch describes as "agent-ready." A separate Management API and a Terraform provider handle workspace configuration as code. See the [Stytch website](https://stytch.com).

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

This is the heart of it: getting people signed up and logged in without passwords, and inviting new users in.

- `POST /v1/magic_links/email/login_or_create` emails a link that signs up a new user or logs in an existing one.
- `POST /v1/magic_links/email/send` sends a login link to someone who already has an account.
- `POST /v1/magic_links/authenticate` checks the link once it is clicked and logs the person in.
- `POST /v1/magic_links/email/invite` invites a new user by email.
- `POST /v1/magic_links/email/revoke_invite` cancels an invite before it is accepted.

### [Tenant Identity Federation](https://apis.io/capabilities/tenant-identity-federation/)

When you sell to companies, each customer wants its own identity provider wired in so its staff come and go automatically. These operations manage those SCIM connections per customer organization.

- `PUT /v1/b2b/scim/{organization_id}/connection/{connection_id}` renames a connection or changes its identity provider.
- `GET /v1/b2b/scim/{organization_id}/connection/{connection_id}` lists the groups a connection syncs.
- `POST /v1/b2b/scim/{organization_id}/connection/{connection_id}/rotate/start` begins rotating the connection's secret token.
- `POST /v1/b2b/scim/{organization_id}/connection/{connection_id}/rotate/complete` finishes the rotation and activates the new token.
- `DELETE /v1/b2b/scim/{organization_id}/connection/{connection_id}` removes a connection no longer in use.

### [Bot Protection & CAPTCHA](https://apis.io/capabilities/bot-protection-captcha/)

Fake sign-ups and credential stuffing cost money. Device fingerprinting gives each visitor a verdict, and you set the rules.

- `POST /v1/fingerprint/lookup` looks up the verdict a device received.
- `POST /v1/rules/set` sets a rule, such as blocking a specific IP address.
- `POST /v1/rules/list` lists the IP ranges and countries you have blocked.
- `POST /v1/verdict_reasons/override` stops challenging a category of users, for example people on virtual machines.
- `POST /v1/email/risk` checks whether an email address is likely to be fraudulent.

### [Observability Management](https://apis.io/capabilities/observability-management/)

Login events are security records. Stytch can stream them to wherever your team already watches logs.

- `POST /pwa/v3/projects/:project_slug/environments/:environment_slug/event_log_streaming` starts streaming an environment's event logs to a destination.
- `PUT /pwa/v3/projects/:project_slug/environments/:environment_slug/event_log_streaming/:destination_type` changes where they go.
- `POST /pwa/v3/projects/:project_slug/environments/:environment_slug/event_log_streaming/:destination_type/disable` pauses streaming.

## Workflows that put it together

A workflow is a recipe of several calls in order that completes a whole task. A few of the Stytch ones:

- [Create Organization and Invite Member](https://apis.io/arazzos/stytch/stytch-b2b-create-org-invite-member-workflow/) sets up a new customer organization and emails its first member a magic link invite.
- [Organization Magic Link Login](https://apis.io/arazzos/stytch/stytch-b2b-magic-link-org-login-workflow/) sends an organization-scoped login link and authenticates it when clicked.
- [Email OTP Login](https://apis.io/arazzos/stytch/stytch-b2b-email-otp-login-workflow/) emails a one-time code to a member and checks it.
- [Email Magic Link Discovery and Organization Create](https://apis.io/arazzos/stytch/stytch-b2b-email-magic-link-discovery-workflow/) lets someone sign in first and then create their company's organization.
- [Password Authenticate and Session](https://apis.io/arazzos/stytch/stytch-b2b-password-auth-session-workflow/) checks a member's password and validates the resulting session.

## Ask for it in plain language

Our conversational overlays map everyday questions to the right operation, so an assistant knows which call answers which question. These are the kinds of questions the [Stytch B2B IDP phrasing overlay](https://apis.io/overlays/stytch/stytch-b2b-idp-api-phrasing-overlay/) and its siblings cover:

- How do I send a magic link that signs up a new user or logs in an existing one?
- How do I invite a new user to my app by email?
- How do I block a specific IP address from logging in?
- Is a particular email address likely to be fraudulent?
- How do I rotate the token on a SCIM connection?

## Getting started

Stytch is a hosted service you call over the web, with a freemium, self-serve signup. Cost details are in the [Stytch pricing section on APIs.io](https://apis.io/providers/stytch/#pricing), where the pay-as-you-go plan is listed as starting at $0 a month. Read the [Stytch API reference](https://stytch.com/docs/api), the [B2B documentation](https://stytch.com/docs/b2b) and the [Workspace Management API docs](https://stytch.com/docs/workspace-management-api). The [Stytch profile on APIs.io](https://apis.io/providers/stytch/) links every API, including the [B2B Magic Links API](https://apis.io/apis/stytch/stytch-b2b-magic-links-api/), the [B2B SCIM API](https://apis.io/apis/stytch/stytch-b2b-scim-api/) and the [B2B Passwords API](https://apis.io/apis/stytch/stytch-b2b-passwords-api/).

Pick the one login step your customers complain about most, and replace it with a magic link first.
