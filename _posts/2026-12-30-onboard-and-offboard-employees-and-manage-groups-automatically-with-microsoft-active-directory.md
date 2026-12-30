---
published: true
layout: post
title: 'Onboard And Offboard Employees And Manage Groups Automatically With Microsoft Active Directory'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/onboard-and-offboard-employees-and-manage-groups-automatically-with-microsoft-active-directory.png
date: 2026-12-30 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Microsoft Active Directory
  - Identity & Access Management
  - Directory Services
  - Zero Trust
---

Every time someone joins your company, someone has to create their account, put them in the right groups and give them access to the right apps. Every time someone leaves, all of that has to be undone, quickly and completely, or you have a security problem. If your company runs on Microsoft, that work lives in [Microsoft Active Directory](https://apis.io/providers/active-directory/) and its cloud successor, Microsoft Entra ID. All of it can be automated through an API, which is how your HR system, your IT scripts or an AI assistant can make the changes directly instead of an admin clicking through screens.

## What Microsoft Active Directory does

Microsoft Active Directory and Microsoft Entra ID handle identity and access management for organizations of every size. On the cloud side, Microsoft Graph is the single REST API for managing Entra ID (formerly Azure Active Directory): users, groups, applications, devices, conditional access policies, identity governance and directory administration. The older on-premises Active Directory is managed through LDAP, Kerberos and PowerShell instead. More on the [Microsoft website](https://www.microsoft.com/).

## What you can get done

### Manage groups, members and admin roles

[Identity and access management](https://apis.io/capabilities/identity-access-management/) is the whole story here. In practice most of the day-to-day work is groups: you give access to a group, then add and remove people from it. Admin rights work the same way through directory roles.

- `POST /groups` creates a new security group or Microsoft 365 group.
- `GET /groups` lists the security groups, Microsoft 365 groups and distribution lists in your tenant.
- `GET /groups/{groupId}/members` lists who is directly in a group.
- `PATCH /groups/{groupId}` changes a group's name, description or visibility.
- `DELETE /groups/{groupId}` removes a group.

### Audit who holds admin power

A tenant is your organization's own space in Entra ID. Knowing exactly who has administrator rights in it is one of the first things an auditor or security review will ask for.

- `GET /directoryRoles` lists the administrator roles activated in your tenant.
- `GET /directoryRoles/{id}/members` lists who holds a specific admin role.

The Microsoft Graph APIs listed on APIs.io go further, into [conditional access](https://apis.io/apis/active-directory/microsoft-graph-conditional-access-api/), [identity governance](https://apis.io/apis/active-directory/microsoft-graph-identity-governance-api/) and [sign-in and audit reports](https://apis.io/apis/active-directory/microsoft-graph-identity-and-access-reports-api/).

## Workflows that put it together

A workflow is a recipe of several API calls run in order. These are written in Arazzo, an open format for describing them, and they map neatly onto the HR lifecycle:

- [Onboard User To Existing Group](https://apis.io/arazzos/active-directory/active-directory-onboard-user-to-existing-group-workflow/) finds a group by name, creates the new user, and adds them to it.
- [Offboard User From Group](https://apis.io/arazzos/active-directory/active-directory-offboard-user-from-group-workflow/) finds a user, removes them from a named group, then disables the account.
- [Find User And Update Profile](https://apis.io/arazzos/active-directory/active-directory-find-user-and-update-profile-workflow/) looks up a user and updates their job title and department after a promotion or move.
- [Audit User Group Memberships](https://apis.io/arazzos/active-directory/active-directory-audit-user-group-memberships-workflow/) reads a user's profile, their group memberships and their manager.
- [Create Microsoft 365 Group With Owner](https://apis.io/arazzos/active-directory/active-directory-create-m365-group-with-owner-workflow/) creates a user, a Microsoft 365 group owned by them, and adds them as a member.
- [Decommission Application](https://apis.io/arazzos/active-directory/active-directory-decommission-application-workflow/) finds an app registration by name and soft-deletes it.

The offboarding recipe is the one I would automate first. A disabled account the same hour someone leaves is worth a lot more than a ticket that sits for a week.

## Ask for it in plain language

These are the kinds of questions our conversational overlay maps to these operations, so an assistant knows which call answers which question:

- Which administrator roles are activated in my tenant?
- Who are the members of a specific admin role?
- How do I create a new security group for a team?
- Who are the direct members of a group?
- How do I change a group's display name or description?

You can see the mapping in the [Directory Roles API phrasing overlay](https://apis.io/overlays/active-directory/active-directory-directory-roles-api-phrasing-overlay/).

## Getting started

Access is freemium with self-serve signup, delivered as a hosted service you call. Some features need a paid Entra license; the [pricing section of the profile](https://apis.io/providers/active-directory/#pricing) has the details, and Microsoft Entra ID P1 is listed at $7.00 user/month, paid yearly (annual commitment). Microsoft's own [Microsoft Graph authentication guide](https://docs.microsoft.com/en-us/graph/auth/), the [directory role reference](https://learn.microsoft.com/en-us/graph/api/resources/directoryrole) and the [conditional access policy reference](https://learn.microsoft.com/en-us/graph/api/resources/conditionalaccesspolicy) are the places to read next, along with [Entra ID Governance licensing](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals). On APIs.io, start at the [Microsoft Active Directory profile](https://apis.io/providers/active-directory/), then the [Members API](https://apis.io/apis/active-directory/active-directory-members-api/) and the [Directory Roles and Administrative Units API](https://apis.io/apis/active-directory/microsoft-graph-directory-roles-and-administrative-units-api/). Write down the steps your team takes when someone leaves, then match each one to a call above.
