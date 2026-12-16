---
published: true
layout: post
title: 'Manage Users, Roles And Single Sign-On For Your Apps With Keycloak'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/manage-users-roles-and-single-sign-on-for-your-apps-with-keycloak.png
date: 2026-12-16 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Keycloak
  - Identity & Access Management
  - Authorization for Apps
  - Customer Sign-In
  - Security
---

If your business runs more than a couple of applications, you eventually hit the same wall: every app has its own login, every new hire needs an account in each one, and when someone leaves you are never quite sure you turned everything off. What you want is one place to sign people in, one place to decide what they can see, and a way to switch it all off in one move. [Keycloak](https://apis.io/providers/keycloak/) does that, and it exposes the whole thing through an API, which means your own software, a script, or an AI assistant can make those changes for you instead of someone clicking through an admin console.

## What Keycloak does

[Keycloak](https://www.keycloak.org/) is an open source identity and access management platform. In plain terms, it is the front door and the key ring for your applications. It handles single sign-on (log in once, get into everything), identity brokering (let people sign in with an account they already have somewhere else), user federation across LDAP and Active Directory (the directories most companies already keep their staff in), and fine-grained authorization using standards like OAuth 2.0, OpenID Connect, SAML and Kerberos. It is organized into realms, which are separate security domains, each with its own users, applications and rules.

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

This is the everyday work of deciding who exists and what they are allowed to do. You can connect an outside identity provider, so people sign in with an account they already have, and you can create roles and attach them to people. APIs.io counts 312 operations behind this capability for Keycloak.

- `GET /{realm}/identity-provider/instances` lists the outside sign-in providers connected to a realm.
- `POST /{realm}/identity-provider/instances` connects a new one.
- `POST /admin/realms/{realm}/identity-provider/import-config` loads a provider's settings from a JSON file instead of typing them in.
- `GET /{realm}/users/{userId}/role-mappings/realm` shows the roles a person holds.
- `POST /{realm}/users/{userId}/role-mappings/realm` gives a person new roles.

### [Authorization for Apps](https://apis.io/capabilities/authorization-for-apps/)

Sign-in answers "who are you". Authorization answers "what can you touch inside this app". Keycloak lets you define permissions and policies per application, then test what a given person would actually be allowed to do before you find out the hard way.

- `GET /admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission` lists the permissions defined for an app.
- `POST /admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission` creates a new one.
- `POST /admin/realms/{realm}/clients/{client-uuid}/authz/resource-server/permission/evaluate` tests what a person would be granted.
- `POST /admin/realms/{realm}/groups/{group-id}/role-mappings/clients/{client-id}` gives a whole group roles in an app at once.

### [Customer Sign-In](https://apis.io/capabilities/customer-sign-in/)

This is how the login itself works: which methods people can use, and in what order. Keycloak calls these authentication flows, and the API lets you see and change them.

- `GET /admin/realms/{realm}/authentication/authenticator-providers` lists the sign-in methods available.
- `POST /admin/realms/{realm}/authentication/config` sets up a sign-in method.
- `GET /admin/realms/{realm}/authentication/config-description/{providerId}` shows which settings a method expects.
- `PUT /admin/realms/{realm}/authentication/config/{id}` changes an existing setup.

### [Cybersecurity Management](https://apis.io/capabilities/cybersecurity-management/)

At the top level you manage the realms themselves, including policies like whether anyone can self-register.

- `GET /` lists every realm in your deployment.
- `GET /{realm}` reads one realm's settings.
- `PUT /{realm}` updates them, such as turning off registration or tightening the password policy.
- `DELETE /{realm}` removes a realm and everything in it, so handle with care.

## Workflows that put it together

A workflow is a recipe: several API calls made in the right order to finish one job. Keycloak has 13 of them on APIs.io, written in the Arazzo format. A few that map to real business chores:

- [Offboard a User](https://apis.io/arazzos/keycloak/keycloak-offboard-user-workflow/) disables a person, strips their roles and group memberships, and optionally deletes the account.
- [Assign a User to a Group](https://apis.io/arazzos/keycloak/keycloak-assign-user-to-group-workflow/) finds both by name, adds the membership, and checks it landed.
- [Audit a User's Effective Access](https://apis.io/arazzos/keycloak/keycloak-audit-user-access-workflow/) pulls together a person's profile, roles and groups in one view.
- [Audit Group Membership](https://apis.io/arazzos/keycloak/keycloak-audit-group-membership-workflow/) reads a group's roles and roster and spot-checks a member.
- [Federate an Identity Provider](https://apis.io/arazzos/keycloak/keycloak-federate-identity-provider-workflow/) connects an outside sign-in provider and verifies the saved settings.
- [Apply a Realm Security Baseline](https://apis.io/arazzos/keycloak/keycloak-harden-realm-workflow/) turns on brute force protection and session hardening, then confirms the result.
- [Inventory a Realm](https://apis.io/arazzos/keycloak/keycloak-inventory-realm-workflow/) builds a read-only picture of one realm's apps, roles, groups and identity providers.
- [Decommission a Client](https://apis.io/arazzos/keycloak/keycloak-decommission-client-workflow/) snapshots an app's registration, disables it, and optionally deletes it later.

## Ask for it in plain language

We publish 23 conversational overlays for Keycloak on APIs.io. They map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of things you can ask:

- "Which Keycloak realms exist in my deployment?"
- "How do I disable registration on a realm?"
- "Can I test what permissions a user would get on a client?"
- "How do I give a group roles on a client?"
- "Which authenticator providers can I attach to a flow?"

See the [Keycloak Admin API phrasing overlay](https://apis.io/overlays/keycloak/keycloak-admin-api-phrasing-overlay/) for how that mapping looks.

## Getting started

Keycloak is open source software you run yourself, distributed through package registries rather than as a hosted service you call. You can start without paying, and the [pricing section on APIs.io](https://apis.io/providers/keycloak/#pricing) collects what we know about costs. The [Keycloak REST API documentation](https://www.keycloak.org/docs-api/latest/rest-api/) is the reference. On APIs.io, start with the [Keycloak profile](https://apis.io/providers/keycloak/), then the [Users API](https://apis.io/apis/keycloak/keycloak-users-api/), [Roles API](https://apis.io/apis/keycloak/keycloak-roles-api/) and [Identity Providers API](https://apis.io/apis/keycloak/keycloak-identity-providers-api/).

If offboarding is the chore that keeps slipping, start with the offboarding workflow and have it run every time someone leaves.
