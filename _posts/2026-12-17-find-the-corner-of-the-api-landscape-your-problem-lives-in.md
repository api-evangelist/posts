---
published: true
layout: post
title: 'Find The Corner Of The API Landscape Your Problem Lives In'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/find-the-corner-of-the-api-landscape-your-problem-lives-in.png
date: 2026-12-17
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Discovery
  - Agents
  - Governance
---

Most people who show up with an API question don't know what the space they are standing in is called. They know they need to stop breaking consumers when they ship a change, or they need to give an agent something it can actually use. They don't know whether that's "versioning," "deprecation," "change log" or "governance," and every one of those words leads somewhere different. I've spent sixteen years sorting the API landscape into focused topic areas so there is somewhere to start, and today's tool is the front door to that sorting: `find_areas`, which is the `GET /areas` operation on the API Evangelist API.

It searches or browses the 77 topic areas of the network. Each area is its own subsite, with its own catalog of services, tools and solutions, from agents and gateways to webhooks and workflow automation.

## What I gave it

I ran it six ways against the live API, all free, no key required for reading:

- `{"q": "agents", "limit": 5}`, plus page two of the same query, to see what an agent builder would land on.
- `{"q": "governance", "limit": 5}`, plus page two, because governance is the word I hear most and I wanted to see where it goes.
- `{"sort": "title", "limit": 100, "fields": ["slug","title","url"]}` to pull the entire map in one call.
- `{"limit": 100, "fields": ["slug","conforming"]}` to check how many of the areas meet the network's own shape.

## What came back

The agents query returned seven areas. Here is the first one, trimmed:

```json
{
  "meta": {"total": 7, "page": 1, "limit": 5, "pages": 2,
           "query": {"q": "agents", "tags": null}},
  "data": [{
    "slug": "agents",
    "title": "Agents",
    "url": "https://agents.apievangelist.com",
    "tags": ["AI Agents", "Agent Frameworks", "Agent Orchestration",
             "Agent Runtimes", "LLM Orchestration"],
    "related": ["agents-skills", "ai-automation", "containers",
                "ipaas", "aiops", "orchestration"],
    "conforming": true,
    "type": "areas"
  }, ...]
}
```

The seven, in relevance order: [Agents](https://agents.apievangelist.com), [Agent Skills](https://agents-skills.apievangelist.com), [AI Automation](https://ai-automation.apievangelist.com), [Bots](https://bots.apievangelist.com), [AIOps](https://aiops.apievangelist.com), then Road Map and Visualization on page two. The first five are exactly right. The last two are matching on the word "agents" somewhere in their body text, and they would be noise to anyone who clicked through. That's the honest limit of free-text search over a body field, and it is why the `tags` filter exists. If you know what you want, filter on a tag, don't rely on `q`.

The `related` array is the part I like most. It's the next move. From Agents it points to Agent Skills, AI Automation, Containers, iPaaS, AIOps and Orchestration, which is pretty much the route I'd walk someone through in a conversation.

The governance query is the more interesting result, because there is no Governance area. It returned eight: Design, Management, Analysis, Regulation, Deprecation, Versioning, Security and Discovery. That isn't a bug, it is what I actually believe about governance. It isn't a place, it's a thread that runs through design (linting, style guides), management (the gateway and portal), regulation, and the lifecycle work of versioning and deprecation. The tool says that better than I usually do, because it just shows you where the word shows up.

The full browse returned all 77 in one page, from Agent Skills to Workflow Automation. And the conformance check turned up something about our own house: 73 of the 77 areas conform to the network's area shape, and four don't. Those four are Discovery, Partners, Search and Network, which are the areas about API Evangelist itself rather than a slice of the landscape. They're the ones I've treated as special pages rather than catalogs, and the flag is telling me that. It's a fair finding, and it's the kind of thing I'd rather you see in the response than find out by clicking.

## What that makes possible

- **Route a question before you answer it.** An agent can take a vague request ("we keep breaking our consumers"), call `find_areas`, and land the person in Versioning, Deprecation and Change Log instead of guessing at a vendor.
- **Walk the neighborhood.** The `related` slugs turn one area into a short path. Start in Gateway and you can follow the links into the adjacent problems without a second search.
- **Pull the whole map cheaply.** One call with `fields` set to `slug`, `title` and `url` gives a tool, a prompt or a sidebar the complete list of 77 areas without dragging summaries and tags along.
- **Keep a landscape honest.** The `conforming` flag makes the network's own gaps queryable, which is how I'd want to check any catalog, including yours.

From an area, the next step is usually `find_services` or `find_tools` scoped to it, to see who actually ships something in that corner.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp`, call `find_areas`. Or over REST:

```sh
curl "https://api.apievangelist.com/v1/areas?q=governance&limit=5"
```

The operation is documented in the [API reference](https://developer.apievangelist.com/api), the MCP server in the [MCP docs](https://developer.apievangelist.com/mcp-server), and if you want to start from zero there's the [getting started guide](https://developer.apievangelist.com/getting-started).
