---
published: true
layout: post
title: 'Track Solar Production, Battery Storage And Power Flow With SolarEdge'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/track-solar-production-battery-storage-and-power-flow-with-solaredge.png
date: 2026-12-08 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - SolarEdge
  - Home Energy
  - Energy Monitoring
  - Battery Storage
  - Solar
  - Energy
---

If you run solar panels on a building, or you install and maintain them for customers, you probably want to know how much energy each system produced today, whether the battery is charging, and where the power is going right now, without logging into a monitoring portal one site at a time. If those systems use SolarEdge inverters, you can get that information through an API, which is a way for software, a spreadsheet tool, a home automation system or an AI assistant to ask SolarEdge for the numbers and get them back automatically. I have [SolarEdge profiled on APIs.io](https://apis.io/providers/solar-edge/), and this is a walk through what you can get done with it.

## What SolarEdge does

[SolarEdge](https://www.solaredge.com) makes the inverters, batteries and monitoring behind residential, commercial and utility-scale solar installations. Each connected system reports into the SolarEdge monitoring server, and the Monitoring API opens that data up to other applications: energy measurements, power flow, inverter telemetry, battery status, the equipment installed on a site, and environmental benefit figures. You can ask about a single site, or about every site under an account, and bulk options let you pull several sites in one request. That makes it a natural fit for energy management tools, home automation platforms and anyone monitoring a fleet of installations.

## What you can get done

### [Home Energy](https://apis.io/capabilities/home-energy/)

This is the heart of it: knowing what a solar system is producing, what the building is using, and what the battery is doing. A business owner can put daily production on a dashboard, an installer can spot a site that has gone quiet, and a homeowner can see whether today's sun actually covered today's usage. The capability spans 20 operations across the energy, power, storage and sites parts of the API. A few that do the most work:

- `GET /sites/list` returns the list of sites your account can see, which is where everything else starts.
- `GET /site/{siteId}/energy` returns how much energy a site produced over a period you choose.
- `GET /site/{siteId}/timeFrameEnergy` returns the total energy for a time frame, handy for monthly or yearly reporting.
- `GET /site/{siteId}/energyDetails` breaks energy out into its parts, such as production and consumption, over time.
- `GET /site/{siteId}/power` returns power readings across a day, so you can see the production curve.
- `GET /site/{siteId}/powerDetails` gives a more detailed view of those power measurements.
- `GET /site/{siteId}/currentPowerFlow` shows, right now, how power is moving between the panels, the grid, the building and the battery.
- `GET /site/{siteId}/storageData` returns battery storage data, so you can follow charging and discharging.

Beyond these, the APIs on the profile also cover the [equipment installed on a site](https://apis.io/apis/solar-edge/solar-edge-equipment-api/), [environmental benefits](https://apis.io/apis/solar-edge/solar-edge-environmental-api/) such as the emissions a system has avoided, and [account and sub-account management](https://apis.io/apis/solar-edge/solar-edge-accounts-api/) for companies that look after many customers.

## Getting started

Access is free and self-serve. You generate an API key in the SolarEdge monitoring portal, and every request is made over HTTPS with answers coming back as JSON. It is a hosted service, so you call SolarEdge's endpoint rather than running anything yourself. Their [Monitoring API documentation](https://knowledge-center.solaredge.com/sites/kc/files/se_monitoring_api.pdf) lays out every call, and you can check the [pricing section on the APIs.io profile](https://apis.io/providers/solar-edge/#pricing) for what is known about cost.

On APIs.io you will find the [SolarEdge provider profile](https://apis.io/providers/solar-edge/) along with the individual APIs, including the [Energy API](https://apis.io/apis/solar-edge/solar-edge-energy-api/), the [Power API](https://apis.io/apis/solar-edge/solar-edge-power-api/), the [Storage API](https://apis.io/apis/solar-edge/solar-edge-storage-api/) and the [Sites API](https://apis.io/apis/solar-edge/solar-edge-sites-api/).

If you have SolarEdge systems in the field, generate a key in the monitoring portal, call the site list, and pull yesterday's energy for one site; that single number is usually enough to see what else you can automate.
