---
published: true
layout: post
title: 'Name Your API Resources With The Words The API Landscape Already Uses'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/name-your-api-resources-with-the-words-the-api-landscape-already-uses.png
date: 2026-12-23
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - API Design
  - Vocabulary
  - Naming
---

Naming is where most API design reviews get stuck. Is it an `invoice` or a `bill`? Do you `refund` a payment or `reverse` it? Who are you actually building this for? Teams argue about it in a room with no reference beyond the APIs they happen to remember. I've spent years pulling resources, actions, personas, domains and schemas out of the API landscape so there is a reference, and the `find_vocabulary` tool on the API Evangelist MCP server is how you, or your agent, search it. Behind it is a single REST operation, `GET /vocabulary`.

## What I gave it

I called it live, the same way an agent would, and asked it the questions a design review asks. I searched resources for `invoice`, actions for `refund`, personas for `developer`, and domains for `payments`. Then I asked each of the six categories for one record so I could read the totals in the response metadata. The arguments are small:

```json
{"category": "actions", "q": "refund", "limit": 5}
```

The vocabulary itself is browsable at [vocabularies.apievangelist.com](https://vocabularies.apievangelist.com/).

## What came back

First, the size of it. Right now the vocabulary holds 2,242 resources, 471 actions, 617 personas, 786 domains, 1,352 schemas and 1,520 tags. That is real coverage. You can ask "what do people call this thing" across thousands of APIs and get an answer in one call.

The action search is the cleanest example of why that matters:

```json
{
  "meta": {"total": 1, "query": {"q": "refund"}},
  "data": [{
    "slug": "actions-refund",
    "title": "refund",
    "summary": "Return captured funds to the customer.",
    "category": "actions"
  }]
}
```

One word, one definition, and the definition carries the meaning that matters: you refund *captured* funds. That one word separates a refund from a void, and design reviews go round in circles on it. The domain search for `payments` returned seven domains, and they show how differently providers slice the same space. 123FormBuilder has "Payments" as collection through form fields. Affirm has "Payment Processing" as authorization, capture, void and refund. Merge folds payments into "Finance", and Agave puts invoices under "Accounts Payable". If you're deciding where your payment endpoints live, that spread is the real argument laid out in one response.

The persona search for `developer` returned 98 matches, and it's the most useful thing I saw today. Developer isn't one persona. There's the Media Developer for Amazon MediaConvert, the Store Developer for BigCommerce, the Quant Developer for Binance and the Automation Developer for Advanced Excel. If your docs say "for developers," the landscape says you haven't decided who you're writing for yet.

Now the honest part, because the calls showed me three things about my own tool I don't love.

First, the `invoice` search returned only two resources: an EDI 810 invoice attributed to Ace Hardware and an `invoices` resource attributed to 3M. Invoices are everywhere in the API landscape. The vocabulary keeps one record per slug, so `resources-invoice` belongs to whichever provider it was first extracted from. That works as a dictionary, but it doesn't count usage. It tells you the word exists. It doesn't tell you how many providers use it.

Second, the very first resource alphabetically is `?Action=AllocateAddress`. That's a query-string action from an AWS-style API that got extracted as if it were a resource. It's noise, and it tells me the extraction needs a filter for query-parameter-style operations.

Third, every record's `url` points at the root of vocabularies.apievangelist.com rather than at the entry itself. An agent can't follow a result to a page about that one word. I'm noting all three as fixes to make, not features.

## What that makes possible

- **Settle a naming argument with evidence.** Before a design review, search the resource and action you're debating and bring the definitions the landscape already uses. `refund` meaning "return captured funds" is a precise answer to a vague debate.
- **Pick a real persona.** Swap "developers" in your docs and portal for the specific persona that matches your API. Ninety-eight variations is a menu, not a mess.
- **Give your design agent a vocabulary to check against.** An agent drafting an OpenAPI can call `find_vocabulary` for each new resource and action name. It can flag the ones nobody else uses before they ship and become permanent.
- **Find the domain your API belongs in.** Use the domain category to see how others group the same capabilities, then decide whether you're "Payments", "Payment Processing" or "Finance" on purpose.

## Try it

`find_vocabulary` is free. It's a read-only tool on the API Evangelist MCP server at `https://mcp.apievangelist.com/mcp`, and also on the lighter research toolset at `https://mcp.apievangelist.com/mcp/research`. The REST call behind it:

```sh
curl "https://api.apievangelist.com/v1/vocabulary?category=actions&q=refund&limit=5"
```

The operation is documented in the [API reference](https://developer.apievangelist.com/api). Setup for agents is in the [MCP server docs](https://developer.apievangelist.com/mcp-server), and the [getting started guide](https://developer.apievangelist.com/getting-started) walks through keys. If the vocabulary says something wrong about a word you care about, tell me. That's how it gets better.
