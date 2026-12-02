---
published: true
layout: post
title: 'See Where Companies Are Actually Putting Their Technology Effort'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/see-where-companies-are-actually-putting-their-technology-effort.png
date: 2026-12-02
author: Kin Lane
tags:
  - API Evangelist Tools
  - MCP
  - Insights
  - Market Research
  - API Strategy
---

Everyone has an opinion about what companies are investing in right now. AI, obviously. Platform engineering, maybe. Governance, if you ask me. But opinions are cheap, and when I am trying to decide where to point a paper, a product or a conversation, I want something closer to evidence. That is what the `insights_dimensions` tool on the API Evangelist MCP server does, and the REST operation behind it, `GET /insights/dimensions`. It ranks the investment dimensions we track across companies by how much signal sits behind each one, which is the demand-side view of where organizations are actually putting their effort.

## What I gave it

Almost nothing, which is part of the appeal. The tool takes only paging arguments, so I asked for the whole list in one call:

```json
{ "limit": 40 }
```

The response told me there were two pages, so I made a second call with `{"limit": 40, "page": 2}`. Both calls are free, need no key, and the response stamps the quarter it is reporting on, `q4-2026`.

## What came back

Each row is a dimension, the total signal behind it, and how many companies show any signal for it at all. Here is the top of the list and the bottom:

```text
dimension               total_signal  companies_with_signal
data                          52312   1245
operations                    36753   1249
cloud                         31377   1174
roiBusinessMetrics            30317   1167
automation                    29545   1196
governance                    28973   1196
code                          27732   1269
security                      24426   1203
ai                            23256   1189
observability                 18715   1162
...
api                            7305   1161
mergersAndAcquisitions         4630   1257
specifications                 1764    629
finOps                         1190    592
domainSpecialization            504    488
```

A few things jumped out.

**Data wins, and it isn't close.** At 52,312, data has more signal than operations (36,753) and cloud (31,377), the next two. If you want to talk to companies about what they are wrestling with this quarter, data is it.

**AI is ninth.** For all the noise, `ai` sits at 23,256, behind governance (28,973), code and security. It is broad, with 1,189 companies showing signal, but the depth of effort is lower than the conversation would have you believe. I find that useful, not disappointing. It's a reminder that AI work lands on top of data, operations and governance work that companies are still doing.

**Breadth and depth are different stories.** `code` has the widest reach of anything, 1,269 companies, but ranks seventh on signal. `mergersAndAcquisitions` is the most striking. 1,257 companies show signal for it, nearly the widest of all, yet it carries only 4,630 total signal. Lots of companies mention it a little, while data is something a lot of companies talk about a lot. You need both columns to read this list properly.

**APIs and specifications are quiet.** `api` sits at 7,305, twenty-second, and `specifications` is near the bottom at 1,764 across 629 companies. For someone who has spent sixteen years on APIs, that stings a little. It is also the honest picture. Most companies treat APIs as plumbing for the things they do talk about, which are data, cloud and automation.

Now the parts that are on us. The tool description says it ranks "the 40 tracked investment dimensions," but the response reports `total: 41`. The forty-first, `domainSpecialization`, only turns up on page two with 504 signal, so anyone trusting the description and asking for exactly 40 rows would never see it. One dimension key is also misspelled, `developerExprience`. An agent matching on the correct spelling would miss it entirely. Both are small, both are real, and both are going on the list to fix. I'd rather you hear it from me than find it in your own code.

## What that makes possible

- **Pick a story with evidence behind it.** If you're an evangelist, an analyst or a product marketer, this tells you which topics carry real weight this quarter and which ones are mostly mentions.
- **Check your own positioning.** If your product pitch leads with a dimension in the bottom third, you know you are swimming upstream, or you know to frame it in terms of data, operations or governance, where the effort already is.
- **Give an agent a starting map.** An agent doing market research can call this first, pick the dimensions that matter, then drill into specific companies with `company_dimensions` or `find_company_insights`.
- **Watch it move.** The response is stamped with a quarter, so running the same call next quarter shows which dimensions are gaining effort and which are fading.

## Try it

It's free. On the MCP server at `https://mcp.apievangelist.com/mcp` (or the lighter `https://mcp.apievangelist.com/mcp/insights` toolset), call `insights_dimensions`. Over REST:

```sh
curl "https://api.apievangelist.com/v1/insights/dimensions?limit=50"
```

Ask for a limit above 40 so you get all 41 in one page. The operation is documented in the [API reference](https://developer.apievangelist.com/api), the server in the [MCP docs](https://developer.apievangelist.com/mcp-server), and [getting started](https://developer.apievangelist.com/getting-started) walks through connecting your client.
