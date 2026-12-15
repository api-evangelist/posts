---
published: true
layout: post
title: 'Governance Is Seventy-Five Percent People Work'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/governance-is-seventy-five-percent-people-work.png
date: 2026-12-21 15:30:00 +0000
author: Kin Lane
tags:
  - Governance
  - API Lifecycle
  - MCP
  - Agent Skills
  - OpenLint
---

The [API, MCP and Agent Skills Governance](https://governance.apievangelist.com/) program didn't come from a whiteboard. It comes out of standing up API lifecycle and governance for a large financial-data API platform: 58 policies and more than 120 rules, kept in Git and published as guidance, across HTTP, GraphQL and event-driven APIs.

The biggest lesson from that work is the one people least want to hear when they come looking for a ruleset: rules are not the hard part.

## Governance is 75% people work

Rules only stick when teams have been taught the why and given tools that help. A failing check with no guidance attached teaches nobody anything. It just teaches people to resent the pipeline. Every rule in that program links back to a policy, and every policy links to guidance that explains what good looks like and why it matters to the consumer.

That matters even more now. MCP servers and Agent Skills are being built by teams that have never been through an API design review, often the AI teams, who were not in the room when the style guide was written. Rolling out MCP rules without the why will fail the same way rolling out API rules without the why failed ten years ago.

## Almost nothing should be an error

Hundreds of rules, and only title, description and version blocked a build. Severity is a policy decision, not a technical one. New rules start as hints and get promoted as teams catch up, by domain or by team maturity if you need to. A program that fails every build on day one gets switched off by day thirty.

## Provenance over compliance

The record of what was reviewed, what was waived, by whom and until when is worth more than a pass rate. Exceptions should be sanctioned, owned and expiring, and reconciled against findings. A 97% pass rate with nobody able to say why the other 3% exist tells you less than an honest list of known, owned exceptions.

## Carrying it forward

Those three lessons are the backbone of the [seven-step program](https://governance.apievangelist.com/program/). It starts by finding out what is already there, your specs, MCP servers, skills, style guide, rulesets and the reviewers' heads they live in, and derives rules from the patterns that dominate your estate rather than from a blank page. Then each existing policy gets a rule per surface, as laid out in the [API to MCP to Skills translation](https://governance.apievangelist.com/translate/).

If you are the person who just inherited MCP and skills governance, the free [governance skill](https://governance.apievangelist.com/skill/) is a good first step, and the [resources](https://governance.apievangelist.com/resources/) page has the rest. The rules will come. Start with the people.
