---
published: true
layout: post
title: 'Sign Customers In And Take Payments Inside WeChat With The WeChat APIs'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/sign-customers-in-and-take-payments-inside-wechat-with-the-wechat-apis.png
date: 2026-12-18 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - WeChat
  - Customer Sign-In
  - Payments
  - Mini Programs
  - Messaging
  - China
---

If your business sells to customers in China, or to Chinese travelers and students anywhere else, you have probably been told you need to "be on WeChat." What that usually means in practice is three jobs: letting customers sign in with the WeChat identity they already have, taking payment from them without sending them somewhere else, and staying in touch with them afterwards. [WeChat](https://apis.io/providers/wechat/) does all three through APIs, which are simply doorways that your software, or an AI assistant working on your behalf, can call to get the work done without anyone clicking through a dashboard.

## What WeChat does

WeChat, known in China as Weixin, is Tencent's super-app. In one place it combines messaging, social feeds, payments, mini-apps, official-account publishing, short video, enterprise collaboration and cloud hosting, all under a single user identity. That single identity is what makes it interesting for a business: the person who reads your Official Account post, opens your Mini Program and pays you through WeChat Pay is the same person, and the APIs let you treat them that way. You can read more on the [WeChat website](https://www.wechat.com/).

The developer surface is wide. Cataloged on APIs.io you will find the [WeChat Mini Programs Server API](https://apis.io/apis/wechat/wechat-mini-programs-server-api/), the [WeChat Mini Programs Client API](https://apis.io/apis/wechat/wechat-mini-programs-client-api/), three flavors of payments (the [WeChat Pay APIv3 for direct-connect merchants](https://apis.io/apis/wechat/wechat-pay-apiv3-direct-merchant/), the [WeChat Pay APIv3 for service providers](https://apis.io/apis/wechat/wechat-pay-apiv3-service-provider/) and the cross-border [WeChat Pay Global v3 API](https://apis.io/apis/wechat/wechat-pay-global-v3/)), two login options ([mobile app login](https://apis.io/apis/wechat/wechat-open-platform-mobile-login/) and [website QR-code login](https://apis.io/apis/wechat/wechat-open-platform-website-login/)), the [Third-Party Platform API](https://apis.io/apis/wechat/wechat-open-platform-third-party/) for agencies, the [Official Accounts API](https://apis.io/apis/wechat/wechat-official-accounts-api/), the [WeChat Work (WeCom) API](https://apis.io/apis/wechat/wechat-work-api/) for internal teams, the [WeChat Cloud Hosting API](https://apis.io/apis/wechat/wechat-cloud-hosting-api/), and the [WeChat Channels developer surface](https://apis.io/apis/wechat/wechat-channels-api/) for short video and livestreaming.

## What you can get done

Here is the plain-English version of what those pieces add up to for a business.

**Take payments.** If you are a merchant in mainland China, the direct-connect WeChat Pay API is how your checkout asks WeChat to charge a customer. If you are a payments platform or software vendor signing up many small shops, the service-provider version lets you onboard and run those shops as sub-merchants. If you are outside mainland China and want to accept money from WeChat users, the Global version is the one built for you.

**Publish and stay in touch.** The Official Accounts API is the publishing side of WeChat, the channel brands and media use to reach followers. Channels adds short video and livestream rooms, and WeChat Shop sits alongside it.

**Run your team.** WeCom, the enterprise edition, exposes contacts, departments and messaging so your internal systems can keep staff directories and notifications in sync.

**Hand it to an agency.** The Third-Party Platform API lets an authorized agency operate Official Accounts and Mini Programs on behalf of the businesses that hire it.

The part of this that is mapped into a business capability on APIs.io today is the front door: signing a customer in.

### [Customer Sign-In](https://apis.io/capabilities/customer-sign-in/)

A Mini Program is a small app that runs inside WeChat, with no app store install. When a customer opens yours, WeChat hands your Mini Program a short-lived login code. Your server then trades that code with WeChat for two things: an `openid`, which is a stable identifier for that customer in your Mini Program, and a session key, which lets you unlock user details WeChat passes along in encrypted form. That exchange is what turns an anonymous visitor into a known customer you can attach orders, loyalty points and support history to, without asking them to create a password.

- `GET /sns/jscode2session` exchanges a login code for the customer's openid and session key (WeChat calls this `auth.code2Session`).

That one call sounds small, but everything else depends on it. Payments need to know who is paying, messages need to know who to send to, and the openid is the thread that ties them together.

## Ask for it in plain language

API Evangelist builds conversational phrasing overlays for APIs, which map plain questions onto the operations that answer them, so an AI assistant knows which call to make when you ask it something. For WeChat sign-in, these are the kinds of questions the overlay maps to `code2Session`:

- "How do I turn a temporary login code from a WeChat Mini Program into an openid and session key?"
- "Can I decrypt user data with the session key returned from a login code exchange?"

There are separate overlays for access tokens and user information too. You can see how the questions line up with the calls on the [WeChat Login API phrasing overlay](https://apis.io/overlays/wechat/wechat-login-api-phrasing-overlay/), alongside the [access token overlay](https://apis.io/overlays/wechat/wechat-access-token-api-phrasing-overlay/) and the [user information overlay](https://apis.io/overlays/wechat/wechat-user-information-api-phrasing-overlay/).

## Getting started

WeChat is a hosted service: you call their endpoints, you do not run anything yourself. I could not find a clear statement of the access model to summarize here, so expect to register as a developer or merchant before you get credentials. The places to start:

- The [Mini Programs framework documentation](https://developers.weixin.qq.com/miniprogram/en/dev/framework/) for building the app customers open.
- The [WeChat Pay APIv3 documentation](https://pay.weixin.qq.com/wiki/doc/apiv3/en/index.shtml) for merchants, and the [partner documentation](https://pay.weixin.qq.com/wiki/doc/apiv3_partner/en/index.shtml) for service providers.
- The [WeChat Pay portal](https://pay.weixin.qq.com/index.php/public/wechatpay_en) and the [WeChat Open Platform](https://open.weixin.qq.com/) for registering.

The full picture lives on the [WeChat profile on APIs.io](https://apis.io/providers/wechat/), with the [Mini Programs Server API](https://apis.io/apis/wechat/wechat-mini-programs-server-api/) and [WeChat Pay Global v3 API](https://apis.io/apis/wechat/wechat-pay-global-v3/) pages as good next stops. If you are deciding whether WeChat belongs in your plans, start with sign-in: get a customer's openid working in a Mini Program, and payments and messaging have something to hang on.
