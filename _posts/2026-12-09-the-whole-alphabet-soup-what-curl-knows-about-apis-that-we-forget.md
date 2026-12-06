---
published: true
layout: post
title: 'The Whole Alphabet Soup: What curl Knows About APIs That We Forget'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/the-whole-alphabet-soup-what-curl-knows-about-apis-that-we-forget.png
date: 2026-12-09 16:00:00 +0000
author: Kin Lane
tags:
  - Protocols
  - curl
  - Standards
  - HTTP
  - Model Context Protocol
  - AI Agents
---
Daniel Stenberg, the creator and lead maintainer of [curl](https://curl.se/), will be at FOSDEM 2027 with a talk called [All protocols ever implemented in 30y of curl - the whole alphabet soup](https://pretalx.fosdem.org/fosdem-2027/talk/review/F9SZ7XCDWKENJZ779V8THECBNP8XEHYP). It is a fast tour of every protocol curl has implemented in three decades, including how curl hides each one behind a URL, which ones were nearly impossible to get right, and which ones he regrets letting in.

When I saw it, I thought back to a conversation I had with Daniel in 2020. I came into it with my API view of the world, which at the time meant HTTP. Web APIs, REST, OpenAPI, webhooks, and maybe a little gRPC and GraphQL around the edges. Daniel opened my eyes to how small that slice was. curl had been moving data across a long list of protocols for more than twenty years, and almost none of them were HTTP. Businesses used every one of them, every day, to get work done online. They just did not get the conference talks, the developer portals or the hype.

I have been thinking about that again, because we are doing the same thing with MCP. The conversation about agents has collapsed into one protocol, the way the conversation about integration collapsed into HTTP APIs fifteen years ago. MCP and APIs are powerful and I spend most of my time on them. But they are a small slice of how business actually operates online, and if we want agents to do real work, they are going to have to meet the rest of the stack where it lives.

## The protocols curl speaks

The talk lists 27 protocols, and the [curl website](https://curl.se/) lists 25 it supports today. Together that is 28 names. The difference is history: curl took out RTMP in April 2026 and SMB in September 2026, which is why the website no longer lists them, and the website lists MQTTS, which the talk does not. All of the dates below come from curl's own [history document](https://github.com/curl/curl/blob/master/docs/HISTORY.md).

Many of the names are pairs. HTTPS, FTPS, IMAPS, POP3S, SMTPS, LDAPS, GOPHERS, SMBS, MQTTS and WSS are each their base protocol wrapped in [TLS](https://standards.apievangelist.com/store/ssl-tls/). So the alphabet soup comes down to about eighteen distinct protocols, plus the security layer that every one of them came to need.

| Protocol | What it does | In curl | Standards guide |
|---|---|---|---|
| HTTP / HTTPS | The web, and nearly everything we call an API. curl has done HTTP/2 since 2014 and HTTP/3 over [QUIC](https://standards.apievangelist.com/store/quic/) since 2019 (first requests). | 1996 | [HTTP](https://standards.apievangelist.com/store/http/) |
| GOPHER / GOPHERS | Menu-driven document retrieval from 1991, the protocol the web displaced. curl's first job was fetching currency rates over it. | 1997, dropped 2006, re-added 2010 | [Gopher](https://standards.apievangelist.com/store/gopher/) |
| FTP / FTPS | Moving files between client and server, still behind a lot of nightly partner exports. | 1997, FTPS 2001 | [FTP](https://standards.apievangelist.com/store/ftp/) |
| TELNET | Interactive text sessions with a remote machine, still found on network gear and legacy systems. | 1998 | [TELNET](https://standards.apievangelist.com/store/telnet/) |
| DICT | Looking up definitions across dictionary servers. A single-purpose reference data API from 1997. | 1999 | [DICT](https://standards.apievangelist.com/store/dict/) |
| LDAP / LDAPS | Querying directories of people, groups and credentials. The enterprise's identity backbone. | 1999 | [LDAP](https://standards.apievangelist.com/store/ldap/) |
| FILE | Reading a local file through a URL, so the same tool handles local and remote resources. | 1999 | [file URI scheme](https://standards.apievangelist.com/store/file-uri-scheme/) |
| TFTP | Tiny file transfer over UDP, used for network boot and for provisioning routers, switches and phones. | 2005 | [TFTP](https://standards.apievangelist.com/store/tftp/) |
| SCP | Copying files over SSH. Never an RFC, and now run over SFTP by OpenSSH. | 2006 | [SCP](https://standards.apievangelist.com/store/scp/) |
| SFTP | File access and management over [SSH](https://standards.apievangelist.com/store/ssh/), the secure default for B2B file exchange. | 2006 | [SFTP](https://standards.apievangelist.com/store/sftp/) |
| IMAP / IMAPS | Reading and managing a mailbox on a server. | 2009 | [IMAP](https://standards.apievangelist.com/store/imap/) |
| POP3 / POP3S | Downloading mail from a server. | 2009 | [POP3](https://standards.apievangelist.com/store/pop3/) |
| SMTP / SMTPS | Sending mail, still the most universal integration on the internet. | 2009 | [SMTP](https://standards.apievangelist.com/store/smtp/) |
| RTSP | Controlling streaming media sessions, the protocol of IP cameras and video surveillance. | 2010 | [RTSP](https://standards.apievangelist.com/store/rtsp/) |
| RTMP | Pushing live video from an encoder to a streaming platform. | 2010, removed 2026 | [RTMP](https://standards.apievangelist.com/store/rtmp/) |
| SMB / SMBS | Windows file shares and printers, where a large share of business data actually sits. | 2014, removed 2026 | [SMB](https://standards.apievangelist.com/store/smb/) |
| MQTT / MQTTS | Lightweight publish/subscribe messaging for devices and telemetry. | 2020 (experimental) | [MQTT](https://standards.apievangelist.com/store/mqtt/) |
| WS / WSS | WebSockets, a two-way channel upgraded from an HTTP connection. | 2022, official 2024 | [WebSockets](https://standards.apievangelist.com/store/websockets/) |

Eight of these had no entry in the [API Evangelist standards guide](https://standards.apievangelist.com/) until this week. I added SCP, TFTP, DICT, TELNET, the file URI scheme, RTMP, Gopher and SMB, so every protocol on Daniel's list and on curl's now has a page.

## What the list teaches

**The URL is the real interface.** curl's trick, and the part of the talk I am most curious about, is putting every one of these behind a URL. `smtp://`, `ldap://`, `mqtt://` and `https://` all go through the same command, the same options and the same library. That is the same promise we keep making about APIs and now about agents: if you can name a resource, a tool can reach it. curl has been delivering on that promise for thirty years across protocols that look nothing alike.

**Where business actually runs.** Payroll files still land over SFTP. Directory lookups go to LDAP. Every order confirmation goes out over SMTP. Factory sensors publish over MQTT. Cameras answer RTSP. Office files live on SMB shares. Very little of that has an OpenAPI description, a developer portal or an MCP server, and all of it is integration work that someone has to keep running.

**Support is a decision, not a feature.** curl has removed Gopher once, RTMP and SMB this year, and a list of TLS and SSH backends over the years. Every protocol a tool supports is code someone has to secure, test and maintain. That is a lesson for anyone shipping an MCP server for every API they have. Adding is the easy part.

**Old does not mean finished.** Several of these protocols are older than the web, and they are still being extended, secured and depended on. The ones we call legacy are often the ones a business cannot turn off.

## What this means for agents

I want agents to be useful, and right now we are teaching them a very narrow view of the world, which is MCP and a REST API behind it. The work they are being asked to do lives in mailboxes, directories, file drops, message brokers and streams as much as in JSON over HTTP. An agent that can only speak to a tool server is going to need a human, or a lot of glue, every time the real system turns out to be an SFTP folder or an LDAP tree.

That is why I want the standards guide to cover the whole alphabet soup, not just the protocols with marketing budgets. It is also why I keep coming back to curl. It is one of the most widely deployed pieces of integration software in the world, and it got there by taking every protocol seriously rather than picking one.

If you are going to be at FOSDEM in Brussels, go see Daniel's talk. It is a chance to hear the full story from the person who has spent thirty years doing this. I will be watching for the recording, and I will keep filling in the parts of the stack that the API conversation leaves out.
