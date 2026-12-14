---
published: true
layout: post
title: 'Accept Pix And Boleto Payments In Brazil With Efí Pay'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/accept-pix-and-boleto-payments-in-brazil-with-efi-pay.png
date: 2026-12-14 22:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Efí Pay (Gerencianet)
  - Real-Time Payment Management
  - Accounts Receivable Management
  - Subscription Lifecycle Management
  - Payment Initiation Management
  - Payments
  - Brazil
---

If you sell to customers in Brazil, you will be asked to take Pix, Brazil's instant payment system, and the boleto, the bank slip many people still pay at a bank or in their banking app. Doing that by hand, one charge at a time, does not scale. [Efí Pay (formerly Gerencianet)](https://apis.io/providers/gerencianet/) does this work through an API, which is a way for your software, or an AI assistant acting for you, to issue charges, send Pix, run subscriptions and check what got paid without anyone logging into a dashboard.

## What Efí Pay does

Efí Pay describes itself as a Brazilian fintech and Banco Central-licensed payment institution headquartered in Belo Horizonte. Its stack covers Pix, boleto and carnê (a booklet of bank slips for installments), credit-card processing, recurring billing, marketplace splits, programmatic account opening, Open Finance payment initiation and bill-payment automation. The company rebranded from Gerencianet to Efí Pay in 2022. You can find it at [sejaefi.com.br](https://sejaefi.com.br).

## What you can get done

### [Real-Time Payment Management](https://apis.io/capabilities/real-time-payment-management/)

This is moving money over Pix, in and out, and knowing where each transfer stands. You can pay suppliers instantly and see every Pix your customers sent you.

- `PUT /v3/gn/pix/{idEnvio}` sends a Pix from your account to a key.
- `PUT /v2/gn/pix/{idEnvio}/qrcode` pays a Pix QR code from your account.
- `GET /v2/gn/pix/enviados` lists the Pix you have sent.
- `GET /v2/pix` lists the Pix you have received.
- `GET /v2/pix/{e2eId}` looks up one incoming Pix by its end-to-end id.

### [Accounts Receivable Management](https://apis.io/capabilities/accounts-receivable-management/)

This is billing your customers and getting paid: create a charge, choose boleto or card, and watch it until it settles.

- `POST /charge` creates a charge before you pick how the customer pays.
- `POST /charge/one-step` creates the charge and sets its boleto or card payment in one call.
- `POST /charge/{id}/pay` sets the payment method on an existing charge.
- `GET /charges` lists the charges you have issued.
- `PUT /charge/{id}/cancel` cancels a charge the customer has not paid.

### [Subscription Lifecycle Management](https://apis.io/capabilities/subscription-lifecycle-management/)

If you sell memberships or monthly services, this is signing customers up to a plan and keeping that subscription current.

- `POST /plan/{id}/subscription` subscribes a customer to one of your plans.
- `POST /plan/{id}/subscription/one-step/link` creates a link so customers subscribe themselves.
- `GET /subscription/{id}` shows a subscription and its status.
- `PUT /subscription/{id}` changes a subscription after it started.

### [Payment Initiation Management](https://apis.io/capabilities/payment-initiation-management/)

Through Open Finance, you can start a payment from the payer's own bank, including future-dated Pix and Pix Automático, the recurring Pix the payer authorizes once.

- `POST /pagamentos-agendados/pix` schedules a Pix payment for a later date.
- `PATCH /pagamentos-agendados/pix/{identificadorPagamento}/cancelar` cancels a scheduled Pix before its date.
- `POST /pagamentos-automaticos/adesao` asks a payer to enroll in Pix Automático.
- `POST /pagamentos-automaticos/pix` collects a payment under an existing enrollment.

### [Customer Onboarding Management](https://apis.io/capabilities/customer-onboarding-management/)

If you are a platform with your own customers, you can open Efí accounts for them in software.

- `POST /conta-simplificada` opens a simplified account.
- `POST /conta-simplificada/{identificador}/certificado` issues the certificate that account needs for the API.
- `GET /conta-simplificada/{identificador}/credenciais` retrieves that account's credentials.

## Workflows that put it together

A workflow is a recipe: several API calls in a set order to finish one job. Efí Pay has these published as Arazzo workflows on APIs.io:

- [Efí Pix Immediate Charge to QR Code](https://apis.io/arazzos/gerencianet/gerencianet-pix-charge-qrcode-workflow/) creates an immediate Pix charge, confirms it, and renders the QR code your customer scans.
- [Efí Boleto Charge Issue](https://apis.io/arazzos/gerencianet/gerencianet-boleto-charge-issue-workflow/) creates a charge, sets the boleto payment method, and reads its status.
- [Efí Pix Charge Status and Refund](https://apis.io/arazzos/gerencianet/gerencianet-pix-charge-status-refund-workflow/) checks a Pix charge and refunds it when paid.
- [Efí Card Charge Refund](https://apis.io/arazzos/gerencianet/gerencianet-card-charge-refund-workflow/) checks a card charge and refunds it when paid.
- [Efí Bill Payment by Bar Code](https://apis.io/arazzos/gerencianet/gerencianet-bill-payment-workflow/) decodes a boleto bar code, pays it from your account, and reconciles the status.
- [Efí Account Onboarding](https://apis.io/arazzos/gerencianet/gerencianet-account-onboarding-workflow/) opens a simplified account, issues its certificate, and fetches its credentials.

## Ask for it in plain language

We publish a conversational overlay that maps plain questions onto these operations, so an assistant knows which call answers which question. These are the kinds of things you can ask:

- "How do I send money by Pix from my account to a key?"
- "Which Pix payments have I received?"
- "Can I create a charge and set its boleto or card payment in a single call?"
- "How do I subscribe a customer to one of my plans?"
- "How do I refund a credit card charge?"
- "How many installments can a customer split a card payment into?"

You can see one of them in the [Gerencianet Account Api Phrasing Overlay](https://apis.io/overlays/gerencianet/gerencianet-account-api-phrasing-overlay/).

## Getting started

Efí Pay is a hosted service you call over the web, with self-serve signup. On cost, the [pricing section of the Efí Pay profile](https://apis.io/providers/gerencianet/#pricing) lists a paid boleto, Bolix or carnê slip at R$3,45. The credentials guides are the place to start: [Cobranças credentials](https://dev.efipay.com.br/docs/api-cobrancas/credenciais), [Pix credentials](https://dev.efipay.com.br/docs/api-pix/credenciais) and [Open Finance](https://dev.efipay.com.br/docs/open-finance). From the [APIs.io profile](https://apis.io/providers/gerencianet/) you can open the individual APIs, such as the [Charges API](https://apis.io/apis/gerencianet/gerencianet-charges-api/), the [Carnets API](https://apis.io/apis/gerencianet/gerencianet-carnets-api/) and the [Bill Payments API](https://apis.io/apis/gerencianet/gerencianet-bill-payments-api/).

If your first need is getting paid by Pix, start with the immediate charge to QR code workflow and build out from there.
