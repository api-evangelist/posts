---
published: true
layout: post
title: 'Monitor Sensors And Update Connected Devices Remotely With Arduino Cloud'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/monitor-sensors-and-update-connected-devices-remotely-with-arduino-cloud.png
date: 2026-12-08 18:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Arduino
  - Device Telemetry & Connectivity Management
  - Over-the-Air Update Management
  - Device Management & Provisioning
  - IoT
  - Electronics
---

If you have sensors sitting in a greenhouse, a cold-storage room, a workshop, or out in a field, the job is usually simple to say and tedious to do: know what those devices are reporting, keep track of which ones are out there, and push a fix to them without driving out to plug in a laptop. [Arduino](https://apis.io/providers/arduino/) can do that work through an API, which is a way for software, or an AI assistant acting for you, to ask the Arduino Cloud to do something and get an answer back, instead of you clicking through a dashboard.

## What Arduino does

Arduino is an open-source electronics platform providing hardware, software and cloud services for building connected devices. The Arduino IoT Cloud REST API lets you manage devices, "Things" (the cloud-side model of a device and the values it reports), dashboards, properties and time-series data, which just means readings stamped with the time they were taken. Arduino describes OAuth2 client credentials for authentication and SDKs in JavaScript, Python and Go. You can learn more on the [Arduino website](https://www.arduino.cc/).

## What you can get done

### [Collect and read device telemetry](https://apis.io/capabilities/device-telemetry-connectivity-management/)

This is the part most businesses care about first: getting the temperature, humidity, power or motion readings off a device and into something you can look at, alert on, or feed into a report.

- `GET /iot/v2/things/{id}/properties` lists the values a device reports.
- `GET /iot/v2/things/{id}/properties/{pid}` shows one reading and its current value.
- `POST /iot/v2/things/{id}/properties/{pid}` updates a value, for example switching a relay on.
- `PUT /iot/v2/things/publish/raw_cbor` publishes raw values from a device in one batch.

### [Keep an inventory of your devices](https://apis.io/capabilities/device-management-provisioning/)

When you go from three boards to three hundred, you need a list you can trust: what is registered, where it is, and what it is labelled as.

- `GET /iot/v2/compact_devices` lists every registered device in a lightweight form.
- `GET /iot/v2/devices/{id}/metadata` reads the notes and labels attached to a device.
- `PUT /iot/v2/devices/{id}/metadata` sets those labels, such as a site or customer name.
- `GET /iot/v2/compact_things` lists the Things modelled in your account.

### [Manage connected products over their lifecycle](https://apis.io/capabilities/connected-product-firmware-management/)

Adding, claiming, updating and retiring devices is the everyday administration of a connected product.

- `PUT /iot/v2/devices` registers a new device.
- `PUT /iot/v2/devices/claim` claims a device into your account.
- `POST /iot/v2/devices/{id}` updates a device's details.
- `DELETE /iot/v2/devices/{id}` removes a device you have retired.

### [Update firmware over the air](https://apis.io/capabilities/over-the-air-update-management/)

Over-the-air, or OTA, means sending new software to a device across the network. It is how you fix a bug or add a feature on devices already installed in the field.

- `POST /iot/v2/devices/{id}/ota` uploads a firmware file for a device.
- `PUT /iot/v2/devices/{id}/ota` sends the update to the device.
- `POST /iot/v2/devices/{id}/ota/url` points the device at a firmware file by URL.

### [Secure each device's identity](https://apis.io/capabilities/device-identity-provisioning-management/)

Every device proves who it is with a certificate or key. Managing those keeps strangers off your network.

- `GET /iot/v2/devices/{id}/certs` lists a device's certificates.
- `PUT /iot/v2/devices/{id}/certs` adds a certificate.
- `POST /iot/v2/devices/{id}/cert_check` checks a certificate.
- `DELETE /iot/v2/devices/{id}/certs/{cid}` revokes one.

If you need devices to tell another system when something happens, [webhooks](https://apis.io/capabilities/webhook-event-subscription-management/) can be registered per device with `PUT /iot/v2/devices/{id}/webhooks`, and long-range LoRa gateways have their own [gateway operations](https://apis.io/capabilities/edge-gateway-operations-management/) such as `POST /iot/v1/lora-gw/{id}/claim`.

## Getting started

Arduino offers a free tier with paid plans; the Maker plan is listed at $72/ year, and the full picture is in the [Arduino pricing section on APIs.io](https://apis.io/providers/arduino/#pricing). It is a hosted service, so you call their endpoint rather than running anything yourself. Start with the [Arduino IoT API documentation](https://docs.arduino.cc/arduino-cloud/api/arduino-iot-api/), where you create a client and get a token with `POST /iot/v1/clients/token`. The [Arduino profile on APIs.io](https://apis.io/providers/arduino/) gathers it all, including the [Devices V2 API](https://apis.io/apis/arduino/arduino-devices-v2-api/), the [Dashboards V2 API](https://apis.io/apis/arduino/arduino-dashboards-v2-api/) and the [Clients V1 API](https://apis.io/apis/arduino/arduino-clients-v1-api/).

If you already have Arduino boards reporting into the cloud, pick the one reading you check most often and have your software or assistant pull it through the properties call, so you can stop checking it by hand.
