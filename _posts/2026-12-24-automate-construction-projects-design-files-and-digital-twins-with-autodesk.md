---
published: true
layout: post
title: 'Automate Construction Projects, Design Files And Digital Twins With Autodesk'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-construction-projects-design-files-and-digital-twins-with-autodesk.png
date: 2026-12-24 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Autodesk
  - Project Management
  - Construction Quality Management
  - Document Control Management
  - Digital Twin & Asset Data
  - Construction
  - Architecture
---

If you run construction projects, design buildings, or manage facilities, a lot of your week goes into moving information between systems: setting up projects, chasing the latest version of a drawing, logging quality issues on site, filling in forms, and reconciling it all at the end. [Autodesk](https://apis.io/providers/autodesk/) makes much of that possible through APIs, so your project software, an integration partner, or an AI assistant can do the shuffling for you, reading and writing the same project data your team already keeps in Autodesk Construction Cloud, BIM 360 and the design tools.

## What Autodesk does

Autodesk makes design, engineering and entertainment software, including AutoCAD, Revit, Inventor, Maya, BIM 360 and Autodesk Construction Cloud. Its cloud APIs, called Autodesk Platform Services (APS), let developers get at design data, automate work, display 3D models in a browser, manage construction projects, build digital twins and bring in sustainability data. More at [autodesk.com](https://www.autodesk.com).

## What you can get done

### [Project Management](https://apis.io/capabilities/project-management/)

Set up and keep track of projects without retyping the same details into every system.

- `GET /construction/admin/v1/accounts/{accountId}/projects` lists every project in your account.
- `POST /construction/admin/v1/accounts/{accountId}/projects` creates a new one.
- `PATCH /construction/admin/v1/accounts/{accountId}/projects/{projectId}` changes a project's name or status.
- `PATCH /hq/v1/accounts/{account_id}/projects/{project_id}/image` sets a project's logo or image.

### [Document Control Management](https://apis.io/capabilities/document-control-management/)

Always know which version of a drawing or model is current, and keep the history.

- `GET /data/v1/projects/{project_id}/items/{item_id}/versions` lists every version of a file.
- `POST /data/v1/projects/{project_id}/versions` adds a new version after an upload.
- `GET /data/v1/projects/{project_id}/versions/{version_id}` reads the details of one version.

Folders work the same way, through the [Common Data Environment](https://apis.io/capabilities/common-data-environment/) capability: `GET /data/v1/projects/{project_id}/folders/{folder_id}/search` searches a folder and everything beneath it.

### [Construction Quality Management](https://apis.io/capabilities/construction-quality-management/)

Log problems found on site against the model and follow them to closure.

- `POST /issues/v1/containers/{containerId}/quality-issues` records a quality issue.
- `GET /issues/v1/containers/{containerId}/quality-issues` lists open issues.
- `PATCH /issues/v1/containers/{containerId}/quality-issues/{issueId}` updates one as it progresses.
- `GET /issues/v1/containers/{containerId}/quality-issues/{issueId}/comments` reads the discussion on an issue.

### [Construction & Field Delivery Management](https://apis.io/capabilities/construction-field-delivery-management/)

Turn daily reports, inspections and checklists into data.

- `GET /construction/forms/v2/projects/{projectId}/forms` lists the forms submitted on a project.
- `POST /construction/forms/v1/projects/{projectId}/form-templates/{templateId}/forms` starts a new form from a template.
- `PUT /construction/forms/v2/projects/{projectId}/forms/{formId}/values:batch-update` fills in many fields at once.

### [Digital Twin & Asset Data](https://apis.io/capabilities/digital-twin-asset-data/)

A digital twin is a live model of a finished building, fed by sensors. Autodesk Tandem lets you read and write it.

- `GET /tandem/v1/twins/{twinId}/streams` lists the sensor data streams feeding a twin.
- `GET /tandem/v1/timeseries/{streamId}` pulls readings over a time range.
- `POST /tandem/v1/modeldata/{modelId}/mutate` sets custom property values on building elements.

## Workflows that put it together

A workflow is a recipe of several API calls made in order. Our Arazzo workflows for Autodesk include:

- [Onboard a Project and Its First Member](https://apis.io/arazzos/autodesk/autodesk-acc-project-onboarding-workflow/) creates a project, works out roles and company, adds the person, and confirms the roster.
- [Open, Comment On, and Close a BIM 360 Issue](https://apis.io/arazzos/autodesk/autodesk-bim360-issue-triage-workflow/) takes an issue from opening to answered.
- [Add a New Version to an Existing File](https://apis.io/arazzos/autodesk/autodesk-item-new-version-workflow/) finds a file, adds a version and lists the history.
- [Upload and Translate a Model for the Viewer](https://apis.io/arazzos/autodesk/autodesk-model-translation-workflow/) uploads a design file and converts it so anyone can view it in a browser.
- [Extract Model Properties](https://apis.io/arazzos/autodesk/autodesk-model-properties-extraction-workflow/) pulls filtered properties out of a model, useful for quantities and schedules.

## Ask for it in plain language

Our conversational phrasing overlays pair each operation with the kinds of questions a person might ask, so an AI assistant knows which call answers which question. For Autodesk those include:

- "Which projects exist in an account?"
- "How do I log a quality issue on a BIM model?"
- "How do I see every version of an item in a project?"
- "Which forms have been submitted on a project?"
- "How do I pull sensor readings from a digital twin stream over a time range?"

## Getting started

Access is freemium with self-serve signup; see the [pricing section on APIs.io](https://apis.io/providers/autodesk/#pricing), where Autodesk notes the Free tier provides monthly access to cloud APIs. Autodesk's [Viewer SDK overview](https://aps.autodesk.com/developer/overview/viewer-sdk), [AEC Data Model API overview](https://aps.autodesk.com/developer/overview/aec-data-model-api) and the post on the [Autodesk Build Photos API](https://aps.autodesk.com/blog/autodesk-build-photos-api) are good starting points. The [APIs.io profile](https://apis.io/providers/autodesk/) lists every API, including the [ACC RFIs API](https://apis.io/apis/autodesk/acc-rfis-api/), [ACC Cost Management API](https://apis.io/apis/autodesk/acc-cost-management-api/) and [AEC Data Model API](https://apis.io/apis/autodesk/aec-data-model-api/). If project setup eats your Mondays, the project onboarding workflow is the one to hand your integrator.
