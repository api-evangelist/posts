---
published: true
layout: post
title: 'Control Who Signs In To Your Business Apps With Microsoft Entra ID'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/control-who-signs-in-to-your-business-apps-with-microsoft-entra-id.png
date: 2026-12-05 16:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Microsoft Entra ID
  - Identity & Access Management
  - Threat Detection & Response Management
  - Cybersecurity Management
  - Identity
  - SSO
---

If your team signs in to email, file storage, a CRM and a dozen other tools, someone has to decide who gets in, from where, and with what proof that they are who they say they are. When a password leaks or an account starts behaving oddly, someone has to notice. Microsoft Entra ID, the service that used to be called Azure AD, handles that work, and it does it through an API, which means your own software, or an AI assistant working for you, can set the rules and check on them directly instead of someone clicking through an admin console. I keep a profile of what Microsoft Entra ID offers on [APIs.io](https://apis.io/providers/azure-ad/), and this is the version for the business reader.

## What Microsoft Entra ID does

Microsoft describes Entra ID as its cloud-based identity and access management service, the thing that helps employees sign in and reach the resources they need. Identity and access management just means keeping track of who your people are and what each of them is allowed to open. It speaks the standard sign-in protocols, OAuth, OpenID Connect and SAML, which is what makes single sign-on possible: one login that carries an employee into many applications. You can find it on [Microsoft's website](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id).

## What you can get done

### [Identity & Access Management](https://apis.io/capabilities/identity-access-management/)

This is the core of it: the rules for who can sign in to what, and under which conditions. Microsoft calls those rules Conditional Access policies, so you can say "require a second factor for the finance team" or "block sign-ins from unmanaged devices" and have it enforced everywhere. This capability alone covers 3632 operations on APIs.io, spanning users, groups, applications, roles and policies. A few that matter most:

- `GET /policies/conditionalAccessPolicies` lists the access policies set up in your organization.
- `POST /policies/conditionalAccessPolicies` creates a new policy, such as requiring multi-factor authentication for a group of users.
- `GET /identity/conditionalAccess/authenticationContextClassReferences` lists the authentication contexts, labels for sensitive actions that need a stronger sign-in.
- `POST /identity/conditionalAccess/authenticationContextClassReferences` adds a new one, so a step-up check can protect a specific action.
- `DELETE /identity/conditionalAccess/authenticationContextClassReferences/{authenticationContextClassReference-id}` removes one that no policy uses anymore.

### [Threat Detection & Response Management](https://apis.io/capabilities/threat-detection-response-management/)

Rules only go so far, so you also want to know when something looks wrong. Entra ID's Identity Protection flags risky sign-ins and risky accounts, including the non-human accounts software uses to talk to other software, which Microsoft calls service principals. This capability covers 55 operations.

- `GET /identityProtection/riskDetections` lists the risky sign-ins and user risk events that have been flagged.
- `GET /identityProtection/riskDetections/{riskDetection-id}` shows the location, IP address and risk type behind one detection.
- `GET /identityProtection/riskDetections/$count` tells you how many detections there are, without pulling the whole list.
- `GET /identityProtection/riskyServicePrincipals` lists the software accounts flagged as risky.

### [Cybersecurity Management](https://apis.io/capabilities/cybersecurity-management/)

The remaining 27 operations are broader security controls. Some configure the fraud protection services attached to your customer sign-up flows, and others reach the BitLocker recovery keys, the backup keys that unlock an encrypted laptop when its owner is locked out.

- `GET /identity/riskPrevention` shows your fraud and risk prevention settings.
- `GET /identity/riskPrevention/fraudProtectionProviders` lists the fraud protection services you have connected.
- `POST /identity/riskPrevention/fraudProtectionProviders` connects a new one.
- `GET /informationProtection/bitlocker/recoveryKeys` lists the BitLocker recovery keys stored for your devices.

## Ask for it in plain language

Microsoft Entra ID is one of the providers where we have published conversational phrasing overlays, 185 of them. An overlay maps plain-language questions to the API operations that answer them, so an AI assistant knows which call to make when you ask it something. These are the kinds of questions the overlays connect to the operations above:

- "Which conditional access policies are configured in our Microsoft Entra tenant?"
- "How do I require MFA for a set of users with a new conditional access policy?"
- "What risky sign-in and user risk detections has Identity Protection flagged?"
- "Which service principals has Identity Protection flagged as risky in my tenant?"
- "Which fraud protection providers are connected to my External ID tenant?"
- "Which BitLocker recovery keys are stored in my tenant, and for which devices?"

You can see what one looks like in the [Agreements overlay](https://apis.io/overlays/azure-ad/azure-ad-agreements-agreement-api-phrasing-overlay/), which covers the terms-of-use agreements employees accept.

## Getting started

Microsoft Entra ID is a hosted service: you call Microsoft's endpoints, and there is a free tier with self-serve signup. Paid plans are listed in the [pricing section](https://apis.io/providers/azure-ad/#pricing) of the profile; as one example, Microsoft 365 E7 is $99.00 user/month, paid yearly. Most of these operations live in Microsoft Graph, so start with the [Graph API overview](https://learn.microsoft.com/en-us/graph/api/overview) and the [authentication guide](https://learn.microsoft.com/en-us/graph/auth/). If you need sign-in for your customers rather than your employees, read the [Azure AD B2C overview](https://learn.microsoft.com/en-us/azure/active-directory-b2c/overview), and if you want to be told when something changes, see [change notifications](https://learn.microsoft.com/en-us/graph/change-notifications-overview).

On APIs.io you can browse the full [Microsoft Entra ID profile](https://apis.io/providers/azure-ad/), along with the [Azure AD B2C API](https://apis.io/apis/azure-ad/azure-ad-b2c-api/), the [Applications API](https://apis.io/apis/azure-ad/azure-ad-applications-application-api/) and the [Token Lifetime Policy API](https://apis.io/apis/azure-ad/azure-ad-applications-tokenlifetimepolicy-api/). If you are the one who gets asked "who has access to what," pick one conditional access question above and see whether an assistant pointed at these operations can answer it for you.
