---
published: true
layout: post
title: 'OpenEDI Writes The EDI Implementation Guide As An OpenAPI Document'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/openedi-writes-the-edi-implementation-guide-as-an-openapi-document.png
date: 2026-12-10 16:00:00 +0000
author: Kin Lane
tags:
  - EDI
  - OpenAPI
  - Standards
  - Healthcare
  - Supply Chain
---
Yesterday I wrote about [how much of the business web runs on protocols other than HTTP](https://apievangelist.com/2026/12/09/the-whole-alphabet-soup-what-curl-knows-about-apis-that-we-forget/). The same day, a specification was updated that sits right on that line. [OpenEDI](https://github.com/EdiNation/OpenEDI-Specification), from ediFabric (EdiNation), describes EDI transactions as OpenAPI documents. Version 3.0.0 was published on December 9, the first update to the specification since December 2022.

## The problem it takes on

EDI still moves an enormous share of the world's business: purchase orders, invoices, shipping notices, healthcare claims, pharmacy prescriptions, airline messages. Every one of those transactions comes with an implementation guide, usually a PDF. It lists the loops and segments in the transaction, the data elements in each segment, how long each value can be, which codes are allowed, and the notes on when something is required.

Those guides are written for people. As the OpenEDI guide puts it, "A program can't read them, so every EDI tool has had its own private way of storing what a guide says." That is the same problem we had with HTTP APIs before OpenAPI: the contract lived in documentation, and every tool had to re-learn it.

## What OpenEDI does

OpenEDI writes the guide as an [OpenAPI 3](https://standards.apievangelist.com/store/openapi/) document. Each part of the guide becomes a Schema Object, marked with an `x-openedi-` extension:

| Part of the EDI guide | In OpenEDI |
|---|---|
| The transaction, such as an X12 850 purchase order | a schema with `x-openedi-message-id` |
| A loop, segment or composite | a schema with `x-openedi-loop-id`, `x-openedi-segment-id` or `x-openedi-composite-id` |
| A data element | a property with `x-openedi-element-id` |
| A code list | an `enum` schema |
| Order, usage and repeats | property order, `required`, and arrays with `maxItems` |
| Lengths and data types | `minLength`, `maxLength` and `format` |
| Syntax notes, situational notes, balancing rules | `x-openedi-syntax`, `x-openedi-situational`, `x-openedi-rules` |

Here is the BEG segment of a purchase order, from the specification's own example, cut down to two fields:

```json
"BEG": {
  "type": "object",
  "required": [ "TransactionSetPurposeCode_01", "PurchaseOrderNumber_03" ],
  "properties": {
    "TransactionSetPurposeCode_01": {
      "type": "string",
      "allOf": [ { "$ref": "#/components/schemas/X12_ID_353" } ],
      "x-openedi-element-id": "353"
    },
    "PurchaseOrderNumber_03": {
      "type": "string", "format": "X12_AN", "minLength": 1, "maxLength": 22,
      "x-openedi-element-id": "324"
    }
  },
  "x-openedi-segment-id": "BEG"
}
```

If you have read an OpenAPI document, you can read that. In the specification's examples the `paths` object is empty: these documents describe messages, not HTTP operations. It covers ASC X12 and [HIPAA](https://standards.apievangelist.com/store/hipaa/) X12, [UN/EDIFACT](https://standards.apievangelist.com/store/edifact/), GS1 EANCOM, [HL7 v2](https://standards.apievangelist.com/store/hl7-v2/), NCPDP TELCO and SCRIPT, [IATA PADIS](https://standards.apievangelist.com/store/iata-padis/) and VDA.

Version 3.0.0 adds the parts of a guide that are hardest to capture. `x-openedi-rules` carries balancing, situational, code and value rules with paths and expressions, including built-in HIPAA balancing rules. There are also extensions for numbered loops, code lists left to the trading partners, and identifying which code lists tell one segment apart from another. Supported standards grew to include HL7, NCPDP SCRIPT and TELCO, and VDA, and the whole document was rewritten as a guide that builds a file from the ground up.

## Why it matters for APIs

The interesting part to me is not that EDI can be converted to JSON. Lots of tools do that. It's that the contract itself lands in the same format we already use for HTTP APIs. An X12 837 claim or an EDIFACT message described this way can be:

- **Catalogued** next to the APIs that wrap it, with the same discovery and search.
- **Governed** with the same linters and rulesets organizations already run on their OpenAPI.
- **Used to generate code** with the OpenAPI generators teams already have.
- **Handed to an agent** as a machine-readable contract, rather than a PDF it has to interpret.

That last one matters. If we want agents to work with supply chains and healthcare, they are going to meet X12 and EDIFACT, not just REST. A contract an agent can actually read is the difference between an integration and a guess.

## What to keep in mind

OpenEDI is a vendor specification. It is MIT licensed and published in the open, but it is ediFabric's format. One OpenEDI file drives every ediFabric product, from parsing and validation to the EDI Spec Library and generated C# templates. The repository has no releases and no outside contributors I could find, and no standards body maintains it. Whether it becomes a shared format or stays one company's format depends on whether other EDI tools pick it up.

It also leans on OpenAPI in ways worth testing. Values like `"format": "X12_AN"` are custom formats. JSON Schema treats an unknown format as an annotation, so standard tools should accept them without validating them, and the EDI-specific checking lives in ediFabric's own tools. I'd like to see how the OpenAPI validators in our [OpenAPI Conformance](https://openapi-conformance.apievangelist.com/) suite handle a real OpenEDI file. That is a good next test.

I've added [OpenEDI to the API Evangelist standards catalog](https://standards.apievangelist.com/store/openedi/), linked from the [X12 EDI](https://standards.apievangelist.com/store/x12-edi/) and [EDIFACT](https://standards.apievangelist.com/store/edifact/) entries, and [EdiNation is in the APIs.io catalog](https://apis.io/providers/edination/). EDI is one of the oldest API economies there is. Seeing its contracts written in the same language as the newest ones is the kind of bridge I want to see more of.
