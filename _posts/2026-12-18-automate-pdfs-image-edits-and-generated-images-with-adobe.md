---
published: true
layout: post
title: 'Automate PDFs, Image Edits And Generated Images With Adobe'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/automate-pdfs-image-edits-and-generated-images-with-adobe.png
date: 2026-12-18 14:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Adobe
  - Generative Media
  - Photo & Image Libraries
  - Content Management
  - Analytics & BI Management
  - Document Services
  - Marketing
---

If your business spends hours every week merging PDFs, compressing files so they will attach to an email, cropping product photos for three different storefronts, or asking a designer for "one more version of that banner," you are doing work that Adobe will do for you. Most people know Adobe as the company behind Acrobat and Photoshop. Fewer know that much of what those applications do is also available as an API, a way for software, or an AI assistant working on your behalf, to ask Adobe to do the job directly without anyone opening an application. I profile Adobe on [APIs.io](https://apis.io/providers/adobe/), and this is a plain-language tour of what you can get done with it.

## What Adobe does

[Adobe](https://www.adobe.com/) provides APIs and developer resources for its creative, document, and experience cloud platforms. That covers PDF services, Creative Cloud, generative AI through Firefly, analytics, e-commerce, e-signatures, and a long list of other Adobe products. On APIs.io I track 68 Adobe APIs, mapped to 16 business capabilities, so the useful question is not "what does Adobe have" but "which part of it answers my problem."

## What you can get done

### [Generative Media](https://apis.io/capabilities/generative-media/)

When you need imagery and do not have a photographer or a stock budget for every campaign, Firefly lets you describe what you want and get images back. It can also take an image you already have and stretch it to a new shape or fill in a missing area, which is exactly what you need when a square product shot has to become a wide web banner.

- `POST /v3/images/generate-async` generates an image from a text prompt.
- `POST /v3/images/generate-similar-async` creates new images that look like a reference image you upload.
- `POST /v3/images/expand-async` makes an image wider or taller.
- `POST /v3/images/fill-async` fills a masked area of an image.
- `POST /v3/videos/generate` generates a five-second video from a prompt.

### [Photo & Image Libraries](https://apis.io/capabilities/photo-image-libraries/)

This is Photoshop and Lightroom without the desktop. If you have a folder of product photos that all need the same treatment, the same crop, the same exposure fix, or the same Photoshop action your designer already recorded, software can run it across every image.

- `POST /v1/auto-crop` suggests smart crops and subject bounding boxes for an image.
- `POST /v2/edit` applies edits and adjustments to an image.
- `POST /v2/execute-actions` runs Photoshop actions, scripts or transformations.
- `POST /lrService/autoTone` fixes exposure and contrast automatically.
- `POST /lrService/autoStraighten` straightens a crooked photo.

### [Content Management](https://apis.io/capabilities/content-management/)

If your website or app runs on Adobe Experience Manager, your copy lives in "content fragments", reusable chunks of structured content like a headline, a product description or an FAQ answer. These operations let another system read and update them, so a price change or a new headline does not wait on someone logging in.

- `GET /cf/fragments` lists the content fragments you have access to.
- `POST /cf/fragments` creates a new content fragment from its model.
- `GET /cf/fragments/{fragmentId}` gets one content fragment.
- `PATCH /cf/fragments/{fragmentId}` edits part of a content fragment without resending the whole thing.

### [Analytics & BI Management](https://apis.io/capabilities/analytics-bi-management/)

For teams on Adobe Analytics, annotations are the notes you pin to a date range ("campaign launched", "site outage") so anyone reading a report later understands the spike or dip. Automating them means your marketing calendar and your reports stay in sync.

- `GET /{globalCompanyId}/annotations` lists all annotations.
- `POST /{globalCompanyId}/annotations` creates a new annotation.
- `PUT /{globalCompanyId}/annotations/{id}` updates an existing annotation.
- `DELETE /{globalCompanyId}/annotations/{id}` removes one.

## Workflows that put it together

A workflow is a recipe: several API calls made in order to finish one job. Adobe's PDF work is a good example, because each job means uploading a file, starting the task, checking until it finishes, and fetching the result. These workflows spell that out:

- [Adobe Combine Two PDFs Into One](https://apis.io/arazzos/adobe/adobe-combine-pdfs-workflow/) merges two PDFs into a single document.
- [Adobe Compress a PDF](https://apis.io/arazzos/adobe/adobe-compress-pdf-workflow/) shrinks a PDF's file size.
- [Adobe Create PDF From Source File](https://apis.io/arazzos/adobe/adobe-create-pdf-workflow/) converts a source document to PDF.
- [Adobe Export PDF To Another Format](https://apis.io/arazzos/adobe/adobe-export-pdf-workflow/) turns a PDF into DOCX, PPTX, XLSX, RTF or an image.
- [Adobe Extract Content From a PDF](https://apis.io/arazzos/adobe/adobe-extract-pdf-workflow/) pulls the content out of a PDF.
- [Adobe Auto-tag a PDF For Accessibility](https://apis.io/arazzos/adobe/adobe-auto-tag-pdf-workflow/) tags a PDF so screen readers can use it.

## Ask for it in plain language

I also publish conversational overlays for Adobe, which map everyday questions to the operation that answers them, so an AI assistant knows which call to make. These are the kinds of questions they map:

- "How do I generate an image from a text prompt with Firefly?"
- "How do I make an image wider or taller?"
- "Can I run a Photoshop action or script on an image through the API?"
- "How do I fix a crooked photo with auto upright?"
- "Can I change the headline on a content fragment without resending its whole body?"
- "How do I annotate a date range on my Analytics company?"

You can see one in full in the [Adobe Acrobat Sign V6 Phrasing Overlay](https://apis.io/overlays/adobe/adobe-acrobat-sign-v6-phrasing-overlay/).

## Getting started

Access is free with self-serve signup, and Adobe runs it as a hosted service, so you call their endpoints rather than install anything. For what it costs beyond that, see the [pricing section on the Adobe profile](https://apis.io/providers/adobe/#pricing). Adobe's own documentation is the place to start: the [PDF Extract API docs](https://developer.adobe.com/document-services/docs/overview/pdf-extract-api/), the [Acrobat Sign developer guide](https://developer.adobe.com/acrobat-sign/docs/overview/developer_guide/), and the [Analytics API docs](https://developer.adobe.com/analytics-apis/docs/2.0/), with [authentication covered here](https://developer.adobe.com/analytics-apis/docs/2.0/guides/oauth). On APIs.io you will find the full [Adobe profile](https://apis.io/providers/adobe/) along with individual pages for the [Adobe Firefly API](https://apis.io/apis/adobe/adobe-firefly-api/), the [Adobe PDF Extract API](https://apis.io/apis/adobe/adobe-pdf-extract-api/) and the [Adobe Acrobat Sign API](https://apis.io/apis/adobe/adobe-acrobat-sign-api/).

Pick the one chore from this list that eats the most of your week, and hand it to whoever builds your software, or your AI assistant, along with the link to the workflow that does it.
