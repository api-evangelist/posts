---
published: true
layout: post
title: 'Scan Builds For Vulnerabilities And Ship Release Bundles With JFrog'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/scan-builds-for-vulnerabilities-and-ship-release-bundles-with-jfrog.png
date: 2026-12-13 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - JFrog
  - Vulnerability Management
  - Release Engineering Management
  - Identity & Access Management
  - DevOps
  - Software Supply Chain
---

Every piece of software your company ships is assembled from parts: your own code, plus open-source packages, container images and libraries pulled from somewhere else. The business question is simple even if the answer is not: do we know what went into this release, is any of it known to be vulnerable, and who is allowed to touch it? JFrog is where a lot of companies keep those parts and answer those questions, and it offers APIs, which means your build system, your security team's tooling or an AI assistant can check, package and control releases for you instead of someone doing it by hand at the end of a sprint. Everything I have catalogued about JFrog is on [their APIs.io profile](https://apis.io/providers/jfrog/).

## What JFrog does

[JFrog](https://jfrog.com/) provides DevOps tooling for software supply chain automation and security: a unified platform for managing binaries, securing the software supply chain and automating the path from build to release. Binaries are the finished, runnable files your builds produce. The software supply chain is everything those files are made from and everything that happens to them on the way to production. JFrog's best-known product is Artifactory, the repository where those binaries live, with Xray scanning them for known problems.

## What you can get done

### Find known vulnerabilities before they ship

[Vulnerability Management](https://apis.io/capabilities/vulnerability-management/) is about knowing whether anything inside your software is on a list of known security problems or carries a license you cannot use. The outcome is a release you can stand behind.

- `POST /v1/component` returns the known vulnerabilities and licenses for a given open-source component.
- `POST /v2/ci/scan` triggers a security scan of a build from your CI system.
- `POST /v1/scanArtifact` scans a single artifact for vulnerabilities.
- `POST /v1/summary/build` returns a summary of the security issues found in one build.
- `POST /v1/summary/artifact` gets a vulnerability and license summary for several artifacts at once.

### Package and track releases

[Release Engineering Management](https://apis.io/capabilities/release-engineering-management/) turns a pile of build output into a named, versioned release bundle you can sign and distribute. The outcome is that everybody, including an auditor, can see exactly what went out.

- `POST /v1/release_bundle` packages a set of artifacts into a release bundle, optionally signing it right away.
- `GET /v1/release_bundle` lists the release bundles that exist.
- `GET /v1/release_bundle/{name}/{version}` shows the artifacts and release notes in one version.
- `PUT /v1/release_bundle/{name}/{version}` updates an unsigned bundle's release notes or contents.
- `DELETE /v1/release_bundle/{name}/{version}` removes a version created by mistake.

### Control who can do what

[Identity & Access Management](https://apis.io/capabilities/identity-access-management/) is about permissions: which people and services can read, deploy or delete which repositories, builds and release bundles.

- `GET /api/v2/permissions` lists the permission targets configured across the platform.
- `POST /api/v2/permissions` creates a permission target covering repositories, builds and release bundles.
- `GET /api/v2/permissions/{permissionName}` shows the full rules of one target.
- `PUT /api/v2/permissions/{permissionName}` replaces the configuration of an existing target.
- `DELETE /api/v2/permissions/{permissionName}` removes a target.

### Run pipelines and manage models

JFrog also covers [Continuous Integration Management](https://apis.io/capabilities/continuous-integration-management/), with `POST /v1/pipelines/{pipelineId}/trigger` to start a pipeline run, `GET /v1/runs` to list runs and `POST /v1/runs/{runId}/cancel` to stop one, and [Artificial Intelligence Management](https://apis.io/capabilities/artificial-intelligence-management/), where `POST /v1/models` registers a machine learning model and `GET /v1/models` lists what is in the registry. Models are treated like any other part your company ships.

## Workflows that put it together

A workflow is a recipe of several calls in order, written down in the Arazzo format so software can follow it step by step. A few of JFrog's:

- [Create User With Group](https://apis.io/arazzos/jfrog/jfrog-access-create-user-with-group-workflow/): create a group, then a user inside it.
- [Provision Project](https://apis.io/arazzos/jfrog/jfrog-access-provision-project-workflow/): create a project, add a user, and confirm it.
- [Attach Build Evidence](https://apis.io/arazzos/jfrog/jfrog-attach-build-evidence-workflow/): create signed evidence for a build, then verify the signature.
- [Cleanup Stale Artifacts](https://apis.io/arazzos/jfrog/jfrog-cleanup-stale-artifacts-workflow/): search for stale artifacts and delete them.
- [Configure Repository Replication](https://apis.io/arazzos/jfrog/jfrog-configure-repository-replication-workflow/): confirm a repository exists, then set up replication for it.

## Ask for it in plain language

We have written conversational overlays for JFrog that map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they cover:

- What known vulnerabilities affect a given open-source component?
- What security issues were found in a specific build?
- Which pipeline runs have failed recently?
- How do I package a set of artifacts into a release bundle for distribution?
- Which ML models are registered in the model registry?

You can see one in full on [the Access Tokens API phrasing overlay](https://apis.io/overlays/jfrog/jfrog-access-tokens-api-phrasing-overlay/).

## Getting started

JFrog is a paid hosted service; the Pro plan I have on file is $50 a month, and the rest is in [the Pricing section of their APIs.io profile](https://apis.io/providers/jfrog/#pricing). Calls are authenticated with [access tokens](https://jfrog.com/help/r/jfrog-platform-administration-documentation/access-tokens). Read [the Artifactory REST API documentation](https://jfrog.com/help/r/jfrog-rest-apis/artifactory-rest-api-v2). On APIs.io, browse [the Artifacts & Storage API](https://apis.io/apis/jfrog/jfrog-artifacts-storage-api/), [the Builds API](https://apis.io/apis/jfrog/jfrog-builds-api/) and [the Access Tokens API](https://apis.io/apis/jfrog/jfrog-access-tokens-api/), or start from [the JFrog profile](https://apis.io/providers/jfrog/).

If you only do one thing, wire the build summary call into your release checklist so nothing ships without a vulnerability report attached.
