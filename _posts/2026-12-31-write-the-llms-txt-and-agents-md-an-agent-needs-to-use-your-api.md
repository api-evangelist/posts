---
published: true
layout: post
title: 'Write The llms.txt And AGENTS.md An Agent Needs To Use Your API'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/write-the-llms-txt-and-agents-md-an-agent-needs-to-use-your-api.png
date: 2026-12-31
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Agents
  - llms.txt
  - Discovery
---

An agent that lands on your API needs to know a handful of things before it makes its first call. Where the base URL is. How it authenticates. Which operations exist, and which ones are deprecated and should be left alone. What the rules of the road are. Most APIs have all of that somewhere, spread across an OpenAPI, a docs portal and a changelog, but very few hand it to an agent in one place. That is the job of `generate_agent_descriptor` on the API Evangelist MCP server, and the REST operation behind it, `POST /discovery/agent-descriptor`. It produces two files: an `llms.txt` (the well-known link summary) and an `AGENTS.md` consumption contract with the base URL, auth, the operation table, the deprecated operations to avoid, and usage rules. If you hand it an apis.json, it reads your links from there too.

## What I gave it

I used the most public OpenAPI there is, the Swagger Petstore from the OpenAPI Initiative's [learn examples](https://raw.githubusercontent.com/OAI/learn.openapis.org/main/examples/v3.0/petstore.yaml). It's 119 lines, three operations (`listPets`, `createPets`, `showPetById`), one server, and an MIT license. I called `generate_agent_descriptor` with that spec.

## What came back

I'm going to be straight about this one. `generate_agent_descriptor` is a Pro tool, and the live call came back with this:

```
The generate_agent_descriptor tool requires the API Evangelist Pro tier.
See https://developer.apievangelist.com/plans/
```

So I'm not going to show you an `AGENTS.md` I didn't get. What I can show you is the free call that sets it up, because a descriptor is only as good as the contract it is generated from. I ran the same Petstore through `validate_api` (free) with the default catalog ruleset:

```
"format": "openapi",
"ruleset": "catalog",
"ruleCount": 469,
"passed": true,
"summary": { "error": 0, "warning": 8, "info": 234, "total": 242 }

info-contact                 warning  Info object must have "contact" object.
info-description             warning  Info "description" must be present ...
operation-tag-defined        warning  Operation tags must be defined in global tags.
security-require-root        info     The API contract MUST include a 'security' section ...
server-must-use-https        info     Servers MUST be https ...
server-on-approved-domain    info     APIs SHOULD be accessible under api.spscommerce.com.
```

It passes. No errors. But read those findings with an agent in mind and you can see exactly what the `AGENTS.md` would be missing.

There is no `security` section at all, so the auth part of the contract has nothing to say. An agent would have to guess, or fail on its first call and find out. There is no `info.description`, so the one paragraph an `llms.txt` leads with is empty. There is no contact, so the agent (or the human behind it) has nobody to tell when something breaks. The server is plain `http://`, which any careful agent runtime should refuse. None of these stop a spec from being valid. All of them make the descriptor thinner.

Then there's the honest one. `server-on-approved-domain` is telling a public example spec that APIs "SHOULD be accessible under api.spscommerce.com." That's a rule from a single company's style guide that lives in our catalog ruleset, and it fires on everyone's API at info level. It is noise for anyone who isn't SPS Commerce, and it's a good reminder that 469 rules gathered from across the industry need a profile picked for your situation, not taken wholesale.

## What that makes possible

- **Fix the contract first, then generate.** Run `validate_api` free, close the gaps that an agent would feel (security, description, contact, https), and the `AGENTS.md` that `generate_agent_descriptor` writes has something real in its auth section and its opening paragraph.
- **Publish the pair at the well-known locations.** An `llms.txt` at your root and an `AGENTS.md` next to your spec give a coding agent or an MCP client one place to read before it touches your API, instead of crawling your portal.
- **Tell agents what not to call.** The deprecated-operations list is the part I care about most. Agents learn from whatever they find, including the endpoints you are trying to retire. A contract that names them stops that.
- **Regenerate on every release.** Because it reads from the OpenAPI and apis.json you already maintain, the descriptor can be rebuilt in your pipeline so it never drifts from the contract.

## Try it

`generate_agent_descriptor` is **Pro**. `validate_api` is free.

- MCP server: `https://mcp.apievangelist.com/mcp`, tool `generate_agent_descriptor` (it's also in the governance toolset at `https://mcp.apievangelist.com/mcp/governance`)
- REST:

```sh
curl -X POST https://api.apievangelist.com/v1/discovery/agent-descriptor \
  -H "Authorization: Bearer $AE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document": "<your OpenAPI as a string>"}'
```

- Reference: [developer.apievangelist.com/governance-api](https://developer.apievangelist.com/governance-api)
- MCP docs: [developer.apievangelist.com/mcp-server](https://developer.apievangelist.com/mcp-server)
- Plans: [developer.apievangelist.com/plans](https://developer.apievangelist.com/plans/)

If you want to see what an agent will make of your API before you pay for anything, start with the free validation and read the findings as if you were the agent. Then let the descriptor write it down.
